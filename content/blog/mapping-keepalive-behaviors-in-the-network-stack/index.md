+++
title = 'Mapping KEEPALIVE behaviors in the network stack'
date = 2026-12-08T00:00:00Z
draft = false
description = 'SO_KEEPALIVE?'
summary = 'SO_KEEPALIVE?'
tags = ['networks']
+++

Normal operation assumes that for big web services, some connection will eventually break from middleware affecting traffic or serverside failures. These failures can be completely silent which is where keepalives come in to test the connection, allowing detection. Of course, it was eventually my turn to debug network issues as an introduction to keepalives.

# Recap of keepalive

The way it works is that after an idle period with no traffic received back, probe(s) are sent to see if the server is reachable. If no response was received, the connection is declared dead and closed.

![Keepalives Example](images/keepalives-example.svg)

Though each specific protocol has modifications, this is the core pattern for all keepalives.

The first reason you'd want keepalive is to detect the case where the connection has silently broken and the client received no notification. Any request sent over this connection will stall until the keepalive sequence has closed the connection. One reason this can happen is a proxy is dropping packets because it's overloaded and nothing can returned back.

The second reason is that this can help reduce connection churn. For applications that where data is sent less frequently or experience burst traffic, it can avoid unnecessarily reopening connections to avoid the extra computation and RTT.

Despite the name, this means that keepalives are dual purposed:
1. Keep alive unbroken connections
2. Clean up broken connections

# TCP keepalives

On Linux, as the main OS for webservers, has this as the default settings for TCP keepalives:

| Socket Option | Description | Default |
|-----------------|-----------------------------------|---------|
| `SO_KEEPALIVE` | enable keepalive | false |
| `TCP_KEEPIDLE` | time until first probe (s)  | 7200 |
| `TCP_KEEPINTVL` | interval between probes (s) | 75 |
| `TCP_KEEPCNT` | number of failed probes threshold | 9 |

This means the default keepalive settings take 2h11m to complete the sequence. Most web services have generally regarded this as way too long because that means a 2h11m period where new requests will stumble onto the broken connection and end up timing out. So companies often override these, assuming the language hasn't already.

It's worth highlighting how the keepalive sequence is not part of typical connection termination:
* For graceful termination, a `FIN` is sent back to the client to start the closing sequence.
* For ungraceful termination, a `RST` may be sent back in certain cases. For example, if the client sends another packet and the changed routing sent it to another server, it will not recognize the sender and send a `RST` back, which causes the client to close the connection immediately.

The biggest limitation with TCP keepalives is that if there's a proxy reterminating the connection, then it can't check liveness past the proxy. For that you'll need application level keepalives.

**What about packets being sent out?**

Keepalive times are reset on receiving any inbound ACK, whether from a probe or normal traffic. But **outbound packets also reset the timer** at all parts of the keepalive process.

1. If idling, `send()` resets the timer
2. If pending on previous `send()`, keepalive actions are skipped and will reset the timer
3. If pending on previous keepalive probe, `send()` will stop any further probes from being sent and resets the timer

Continuing on scenario 3. to reach a conclusion, what if the network _was_ down and the app's `send()` failed? What happens instead is that TCP retransmission takes over and disables keepalive's ability to shut down the connection, or interpret returning probes even if the network does recover.

![TCP Keepalive with Retransmissions](images/tcp-keepalive-retransmission.svg)

Once any retransmission occurs, the connection lifespan is controlled by the retransmission clock. The default process usually takes >15m, and if this happens near the end of the keepalive process then it can extend the lifespan of the broken connection until the retransmission fails. Options like `TCP_USER_TIMEOUT`would need to be used to modify this instead.

# Application keepalives

Given the proxy limitation and how outbound sends affect the timer, this is often the more authoritative E2E result if it's available and enabled.

**H2/gRPC** is an example of implementing application keepalives, and it is very similar to how TCP keepalives work mechanically. Once a period of inactivity is reached, a PING frame is sent to confirm liveness with the connection being terminated on timeout. Though in this case, since multiple H2 requests/streams can share a connection, all of them are terminated at once along with the connection itself.

| Connection Option | Description                       | Client Default |
|---------------------------|-----------------------------------------------|----------------------|
| `KEEPALIVE_TIME`  | interval between probes (ms)                  | infinite (disabled)  |
| `KEEPALIVE_TIMEOUT`  | timeout for failed probe (ms)| 20000    |
| `KEEPALIVE_WITHOUT_CALLS` | allow pings without open requests | false |

Absent is the probe count, replaced by a configurable timeout on how long the single PING's timeout for connection termination. Another difference is that pings will run while there are requests pending. The default for `KEEPALIVE_WITHOUT_CALLS` being false even suggests this as preferred behavior.

Still, middleware can also block keepalives at this level as well. AWS ALBs are documented as blocking H2 PING frames and the reasons why are not explained.[^2]

**Websockets** implement keepalives by having PING/PONG heartbeats, where if a PONG is not received in a certain interval after the PING is sent, the websocket is closed.

But there are some notable differences between Websockets and the others:
1. The spec deliberately leaves default values unspecified, letting each implementation decide what they should be.
2. The pending PING is **only** resolved by its corresponding PONG instead of any inbound traffic.

Point 2.'s correlation ensures freshness of the response back. Otherwise if you let any message reset the timer, the message could have been stale which won't accurately represent current liveness. It also implies that the application itself is functional enough E2E to calculate a new payload back.

For the most part, the Websocket ecosystem seems to rely on TCP keepalives rather than having application level keepalives.

# The mapping of keepalives

Despite how common overriding the settings are, libraries mostly have the defaults kept as keepalives disabled. The best settings to use can also differ depending on the app so there is no universally agreed on best values to use.

Across the major backend languages the default TCP settings look like this:

| Language | Implementation | Keepalive Enabled? | Keepalive Idle/Interval/Count | Effective detection time |
|---|---|---|---|---|
| Node.js (v19+) | `node:http` agent  | [Yes](https://nodejs.org/en/blog/release/v19.0.0#https11-keepalive-by-default) | [1/1/10](https://github.com/nodejs/node/blob/v19.0.0/deps/uv/src/unix/tcp.c#L383-L410) | 11s (in-flight), 5s (inactive) |
| Python | `socket` / `asyncio` | No | 7200/75/9 | 2h11m |
| Go (v1.13+) | `net`, `http`| [Yes](https://go.dev/doc/go1.13#netpkgnet)| [15/15/9](https://github.com/golang/go/blob/go1.13/src/net/dial.go#L15-L19) | 2.5m|
| Java | `java.net.Socket` | No | 7200/75/9 | 2h11m |
| Rust | `socket2` / Tokio | No | 7200/75/9 | 2h11m |
| C# / .NET | `System.Net.Sockets` | No | 7200/75/9 | 2h11m |

Go was the first to change the default after it was recognized by Go users (and probably internal Google statistics) that the lack of timeouts [can cause subtle connectivity issues](https://github.com/golang/go/issues/23459). All connections managed by the Go runtime would inherit the 15/15/9 configuration and be propagated through the stack. The interface initially did not allow overriding `TCP_KEEPCNT` but support was added in v1.23.

Node.js is also an interesting case. It manages a connection pool as part of its runtime and decided to implement keepalive both at the app and socket level:
1. HTTP/1.1 connection pool implements a garbage collector that culls sockets after 5s of idling on no requests.
2. TCP sockets are additionally configured with the 1/1/10 options.

For application level keepalives, Websockets can also vary across implementations. The RFC only specifies the PONG response as mandatory, libraries are not required to run an automatic PING heartbeat call.

| Language | Implementation | Automatic Keepalive? | PING interval | PONG timeout | Timeout behavior |
|---|---|---|---|---|---|
| Browser | `WebSocket` API | No | - | - | - |
| Node.js | `ws` | No | - | - | - |
| Python | `websockets` | [Yes](https://websockets.readthedocs.io/en/stable/topics/keepalive.html#keepalive-in-websockets) | [20s](https://github.com/python-websockets/websockets/blob/17.4/src/websockets/asyncio/connection.py#L50) | [20s](https://github.com/python-websockets/websockets/blob/17.4/src/websockets/asyncio/connection.py#L51) | [Code 1011](https://websockets.readthedocs.io/en/12.0/faq/common.html#what-does-connectionclosederror-sent-1011-internal-error-keepalive-ping-timeout-no-close-frame-received-mean) |
| Go | `coder/websocket` | No | - | - | - |
| Java | Netty / `java.net.http.WebSocket` | No | - | - | - |
| Rust | `tungstenite` | No | - | - | - |
| C# / .NET | `System.Net.WebSockets` / `ClientWebSocket` | Mixed | [30s](https://github.com/dotnet/runtime/blob/v10.0.15/src/libraries/Common/src/System/Net/WebSockets/WebSocketDefaults.cs#L15) | [infinite](https://github.com/dotnet/runtime/blob/v10.0.15/src/libraries/Common/src/System/Net/WebSockets/WebSocketDefaults.cs#L17) | Abort |

The odd one out is .NET that has an infinite PONG timeout. The best explanation I've been able to find is that .NET historically used one-way PINGs as one-way heartbeats. With the later introduction of PING/PONG to close connections, it was decided to have it default-off to prevent long running workloads from having issues. That leaves the default as the infinite timeout to emulate the previous one-way PINGs behavior.[^1]

Finally, we compare the keepalives behaviorally:

| Stack | Send affects behavior? | Any receive resets timers? | Any receive resolves pending probes? | Pending probes resolved by |
| --- | --- | --- | --- | --- |
| Linux TCP | [Yes](https://github.com/torvalds/linux/blob/v7.3/net/ipv4/tcp_timer.c#L822-L824) | Yes | Yes | [Any inbound ACK packet](https://github.com/torvalds/linux/blob/v7.3/net/ipv4/tcp_input.c#L4394-L4395) [(2)](https://github.com/torvalds/linux/blob/v7.3/net/ipv4/tcp_timer.c#L826-L828) |
| grpc-go | No | Yes | Yes | [Any inbound H2 frame](https://github.com/grpc/grpc-go/blob/v1.85.0/internal/transport/http2_client.go#L1833-L1841)|
| Python `websockets` | No | No | No | [PONG with echo of a pending ping payload](https://github.com/python-websockets/websockets/blob/17.4/src/websockets/asyncio/connection.py#L758-L759) |
| .NET (v9+, opt-in) | No | Yes | No | [PONG with echo of a pending ping payload](https://github.com/dotnet/runtime/blob/v10.0.15/src/libraries/System.Net.WebSockets/src/System/Net/WebSockets/ManagedWebSocket.KeepAlive.cs#L174-L180) |

Generally the OS prioritizes the "keeping alive" part. It doesn't take effect when there are pending requests which is the opposite of how application keepalives act. It's also the only one that does multiple probes which stretches out the process. High availability webservices are typically more concerned with detecting silently broken connections faster which is reflected in how application keepalives are designed: only one probe, corresponding PONG only, shorter defaults, etc.

The common advice is that if you need it, try to not rely on defaults and set parameters to what works best for the app. Anything from the 10-180s range to complete a full keepalive cycle is probably effective.

# The stacking of keepalives?

There's major caveats, but it's possible to use both at the same time if you have the option.

Mechanically, if the TCP keepalive closes the connection then it will be propagated up to the gRPC/Websockets runtime. In either case the reconnection/retry loops should be able to restore connectivity. The main question is instead what responsibility each one should have:

**1. Use application pings for open requests, and TCP probes for idling**

You can also let TCP probes handle when the connection is completely idle, and the application handle pending requests. Services may prefer this if there are long running queries and wants to check if progress is still being made. The OS is also blind to what data is part of the long query, whereas the application does know and can use options like `KEEPALIVE_WITHOUT_CALLS` to tune it.

**2. Use application pings primarily, with TCP probes as a backup**

Because of the aforementioned send behavior, the application pings will disable TCP probes. This means that the application keepalive is the one in effect most of the time, with TCP probes as a backup if the application itself has issues. Else the best way to separate the keepalives would be to make the TCP probes much faster than the application's to prevent interference.

**3. Use application/TCP keepalives exclusively**

It's worth pointing out that only picking one can be enough. Practically the decision will also be informed by what part of the stack you're interfacing with, and what keepalive options are exposed in the framework you're using.

[^1]: [Add WebSocketOptions.Timeout to ClientWebSocket #48729](https://github.com/dotnet/runtime/issues/48729#issuecomment-867774788)
[^2]: [AWS ALB: HTTP client keepalive duration](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/edit-load-balancer-attributes.html#http-client-keep-alive-duration)
