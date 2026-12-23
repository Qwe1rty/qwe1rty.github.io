+++
title = 'Milvus and an overview of vector search'
date = 2026-12-18T00:00:00Z
draft = false
description = 'The "everything" column'
summary = 'The "everything" column'
tags = ['ai', 'databases']
+++

I remember when I first looked up what a vector database was and saw a comparison table against SQL, I was very confused.

![Vector vs. SQL Store](images/vector-vs-sql.png)

To scratch the curiosity itch around it, and considering how prominent vector searching is in AI workflows, it was time for a technical look using Milvus as the category's representative.

## What is vector search?

The data model starts with vectors of numbers. Embedding models are trained specifically to translate text into these numerical vectors, and scored by how similar they're able to get the vectors if the text originally shared concepts.

For example, these three sentences would go through this conversion:
```text
[0] = "What's different between HDD and SSD storage?" = [-0.0352555223, -0.0728594052, -0.0128741894, ...]
[1] = "How do hard drives and solid states compare?"  = [-0.0134334917, -0.0562659823, -0.0087718384, ...]
[2] = "The Eiffel Tower was completed in 1889."       = [+0.0309962262, +0.1254326583, +0.0020447010, ...]
```

Calculating the closeness of these vectors can then be done geometrically. One method is to take the cosine of the angle between them as the metric to gauge semantic similarity.

```text
cosine([0],[1]) = 0.806861  (paraphrase)
cosine([0],[2]) = 0.140640  (unrelated)
cosine([1],[2]) = 0.128472  (unrelated)
```

Since comparing cosines with every other entry in the database is unscalable, a common index type is to create a graph of the vectors, called [HNSW](https://en.wikipedia.org/wiki/Hierarchical_navigable_small_world). Proximity searching this graph will allow finding other vectors closest to it without recomputation, and by layering multiple versions of the graph of increasing density it can narrow down where the vector is located in the vector space faster. Similar to the layers of a skiplist.

![Vector HNSW Layers](images/vector-hnsw-layers.svg)

To see the process in action, I set up Milvus to support small scale document searching on its [own documentation](https://github.com/milvus-io/milvus/tree/2ab22eeea9f61da145454f574c790204e0be9467/docs) in the repo.

Since these documents can span many topics, they're not vectorized as one single piece. Chunking breaks it up to allow the semantic search to better "see" the parts that are related without mixing it with the rest of the document. Several chunking strategies exist for this, I went with LangChain here which has a chunking method that can [interpret markdown](https://reference.langchain.com/python/langchain-text-splitters/markdown/MarkdownHeaderTextSplitter).

Once the database is configured with an address to the [embedding model](https://lmsysorg.mintlify.app/docs/supported-models/embedding_models#launch-server), create the collection and load the data.

```text
milvus_cli > show collection -c docs
+---------------+---------------------------------+
| Schema        |  - *id 5                        |
|               |  - doc_path 21 max_length: 1024 |
|               |  - title 21 max_length: 512     |
|               |  - section 21 max_length: 512   |
|               |  - chunk_index 5                |
|               |  - text 21 max_length: 4096     |
|               |  - vector 101 dim: 1024         |
```
```text
+----------------------+------------------------------------------------------------+---------------------------------+---------------------------------------------+-------------+
|          id          |                          doc_path                          |              title              |                 section                     | chunk_index |
+----------------------+------------------------------------------------------------+---------------------------------+---------------------------------------------+-------------+
| -8413997397327541304 | agent_guides/streaming-system/streaming-client/analyzer.md |       Analyzer execution        |          Analyzer file security             |      1      |
| -8413997397327541303 | agent_guides/streaming-system/streaming-client/analyzer.md |       Analyzer execution        |          Analyzer file security             |      2      |
|          ...         |                            ...                             |               ...               |                   ...                       |    ...      |
| -8413997397327541287 | agent_guides/streaming-system/streaming-client/analyzer.md |       Analyzer execution        | Configuration validation and file resources |     18      |
| -8370736363700954205 |            agent_guides/observability/README.md            | Observability - AI Agent Guides |               Rules of Thumb                |      1      |
| -8019868381154475420 | agent_guides/streaming-system/coordination/broadcaster.md  |           Broadcaster           |         Collection Flush Completion         |      1      |
```

Both the chunked `text` and processed `vector` are stored in the collection, used as the return value and lookup info respectively.

With everything set up, we can ask it questions like _"how does the index get structured across several nodes"?_ Postprocessing is used to convert this into easier-to-read content, but the raw results contain the relevant pointers like `IndexCoord/IndexNode/20210731-index_design.md`.

```bash
$ python3 milvus-search.py "how does the index get structured across several nodes?" --limit 3
1. cos=0.681  design-docs/design_docs/20260407-text_lob_storage.md  [MEP: TEXT Storage with LOB :: Design Details @ chunk 1]
   | QueryNode growing segment | Serves growing queries, including TEXT; does not supply persistence payloads or retain segments for flush handoff. |

2. cos=0.679  archive/milvus-2.5-2.6/load-segment-pipeline.md  [Part 3: All Scenarios That Trigger LoadSegments :: 3.3 Index Build Completion (Index Checker) @ chunk 2]
   - IndexChecker uses `Update` action (not `Reopen`) — QueryNode loads new index on top of existing data
   - Batch queries index info, at most 1024 segments per call to avoid oversized RPCs

3. cos=0.678  design-docs/design_docs/20210731-index_design.md  [8. IndexCoord Design :: 8.6 Key Term @ chunk 1]
   - mark_deleted: Mark whether the index has been deleted.
   - nodeID: ID of the IndexNode that built the index.
   - version: Number of retries for the index.
   - recycled: Mark whether the unused files of the index have been cleaned up.
```

At least we know the search could have been worse:

```bash
$ python3 milvus-search.py "what country is the Eiffel Tower in?" --limit 1
1. cos=0.348  archive/milvus-2.0/jaeger_guides/opentracing_user_guide.md  [Opentracing User Guide :: Jaeger Home page @ chunk 0]
   ### Search
```

## Segments and indexes

Starting with segments, they're the atomic storage unit. Incoming writes are batched and written to this append only segment, and once the max size is reached the segment is sealed. It can no longer be updated and the data is flushed.

Each segment owns their own indexes. While writes are active and the segment is unsealed, the index is incrementally built and can be used if it's up-to-date enough. The atomicity also means index information is not shared with each other.

To update the index on insertions, the first step is the pick the layer the entry will first appear at. This is based on an exponential distribution, exactly like a skiplist. To keep the example simple, we say that it starts at L0 but picking a higher layer would mainly mean that the following neighbor updating procedure runs over multiple layers.

![Vector HNSW Insert Part 1](images/vector-hnsw-insert-1.svg)

Then a beam search is done to try and get closer to the insertion point, since the greedy walk can miss the case where a longer bridge can lead to the closest adjacent neighbor. A top-K result is returned which becomes the candidate set for the new future neighbors.

![Vector HNSW Insert Part 1](images/vector-hnsw-insert-2.svg)

To ensure even distribution, calculating its new neighbors has these constraints to prevent hubs:
1. Candidate's neighbor list is capped to a max `M`
2. Candidate accepts new insertion only if, "new" is closer than all other already accepted candidates

For 2. the calculation taken from the perspective of neighbors helps prevent "new" from become a hub node. If "new" did k-nearest neighbors then all of `{C1,C2,C3}` may end up being its direct neighbors.

![Vector HNSW Insert Part 1](images/vector-hnsw-insert-3.svg)

To complete the implementation, the insertion algorithm does employ batch insertions to help with efficiency, and per-element locking. The contention is another reason for avoiding hub nodes.

## Data distribution

The next question was how is physical distribution of the data handled when load scales up. Here, Milvus follows the Postgres-style definitions of shards and partitions.

The sharding improves write throughput by letting the WAL be broken up across multiple physical streams. Milvus does the balancing in the background automatically for both streams and segments, directly influencing the locality of where components are placed.

The partitions split incoming data into smaller segments based on the partition key. From the example before, we can create a partition that's only the timestamped decision documents like `20210731-index_design.md` from earlier, to ignore all other docs in a search. The main thing this effects is how the segments are made, instead of the physical placement like shards do.

An operational note is that there's currently only a few shard/partitioning configurations available:

* `shards = hash(primaryKey) % numShards`
* `partitions = hash(chosenPartitionKey) % numPartitions`, or
  * `partitions = fully manual CRUD`

Except if using fully manual CRUD partitions, neither the shard/partition count can be changed after the collection is created. A migration to a new collection would be needed.

Taking into account the distribution, a vector search will consist of several fanouts out to the shards, and then segments within the shards.[^4]

```python
def search(partitions):
    for each shard:
        for each segment in shard:
            if segment not in partitions:
                continue
            if segment is sealed:
                use indexed search to return local_top_k
            if segment is not sealed:
                if interim HNSW is up-to-date:
                    use indexed search to return local_top_k
                else:
                    use brute force search to return local_top_k
        shard_results = shard collects all local_results

    final_results = proxy collects all shard_results
    return final_results
```

## Deployment watching

With the `docs` dataset being around 60-70MB we lower the segment sealing point to about 10MB through [`dataCoord.segment.maxSize`](https://milvus.io/docs/configure_datacoord.md#dataCoordsegmentmaxSize), down from around 123MB (effective default is 1024MB * 0.12). This should be enough for distribution take effect.

* Cluster configuration
  * 3 query nodes
  * 3 streaming nodes
  * `ChannelLevelScoreBalancer`
* Created `docs` collection
  * 3 shards
  * 10MB effective segment sealing

![Vector Upsert and Index Build](images/vector-upsert-index-build.png)

Once loading all the data was collection was complete and the indexes finished building, all physical assignments can be sourced through a combination of UI and cluster metadata in etcd.

First we check the shards. This will affect both the write streams and segment placements, and since the shard count and streaming nodes are equal the coordinator assigns them 1:1. They are seen as `vchannel` that's mapped to a node under `written-by`.[^1]

```text
vchannel                                      pch written-by        st     wstate     seg(r)              cp-tick
by-dev-rootcoord-dml_0_471175221990141556v0     0 streamingnode-35   1   assigned   3 (4606)   471176258524282882
by-dev-rootcoord-dml_10_471175221990141556v2   10 streamingnode-37   1   assigned   3 (4692)   471176258262140881
by-dev-rootcoord-dml_1_471175221990141556v1     1 streamingnode-36   1   assigned   2 (4588)   471176258524283882
```

When a segment is being built, the streaming node spawns a colocated query node that owns the segment and its construction.[^2][^6] Once that segment is sealed, it hands it off to the cluster coordinator to perform score based placement onto available query nodes. The scoring method is configurable but the default `ChannelLevelScoreBalancer`'s main criteria is the row count.

Even though the segment assignments are done through load scoring, the shard that produced the segment is tracked and used during retrieval. During search, the colocated query node will be elected as the shard leader that services the request over all its segments, sealed or unsealed. Starting in v2.6+ the leader is pinned to where the WAL is located.[^5]

By allowing segment assignment to be done across all shards allows scaling reads without needing to worry about managing its distribution. Below is an illustration physically mapping the segments from construction to query handoff in the cluster:

![Vector Shards Placement](images/vector-shards-placement.svg)

```text
segments(8)
 segment              state       rows   ch bloom  written-by   served-by      host
 471175221990881959   Flushed     2088    0    70  node 35      querynode-33   milvus-querynode-669559f4f-rflsr
 471175221990891961   Flushed     2106   10    70  node 37      querynode-30   milvus-querynode-669559f4f-lckps
 471175221991105220   Flushed     4156    1   138  node 36      querynode-26   milvus-querynode-669559f4f-9pqsv
 471175221991745568   Flushed     2020    0    68  node 35      querynode-33   milvus-querynode-669559f4f-rflsr
 471175221991755570   Flushed      498    0    17  node 35      querynode-30   milvus-querynode-669559f4f-lckps
 471175221991765572   Flushed      432    1    15  node 36      querynode-26   milvus-querynode-669559f4f-9pqsv
 471175221991775573   Flushed     2051   10    69  node 37      querynode-30   milvus-querynode-669559f4f-lckps
 471175221991785574   Flushed      535   10    18  node 37      querynode-33   milvus-querynode-669559f4f-rflsr
```

Lastly, for partitions the streaming nodes will split segment building along the partition boundary into two independent segments. Otherwise the post-seal scoring and assignment model remain unchanged. The responsibility of searching partition scoping is handled by shard leaders' filtering of segments outside of the partition.

## Thoughts

Milvus is a massive system. Looking into the vector-related components was helped by the extensive documentation, and setting up a small example reinforced the concepts to be more concrete.

I was also surprised to find out it was first released in late 2019, because the amount of progress is astounding and included significant architectural shifts. Overall this was informative and only the surface of the topic which needs more diving into.

[^1]: If it's not 1:1 then the assignment is virtualized between shards (vchannels) and the physical WALs (pchannel). [shard/vchannel:pchannel pool:nodes](https://milvus.io/docs/data_processing.md#Data-insertion).
[^2]: This separate colocated query node is also why they same node ID in the UI, while being written as two separate identities in session metadata. Code references: [dual role colocation: util.go#L140-L143](https://github.com/milvus-io/milvus/blob/v2.6.0/cmd/milvus/util.go#L140-L143), [consumer channel assignment: score_based_balancer.go#L185-L193](https://github.com/milvus-io/milvus/blob/v2.6.0/internal/querycoordv2/balance/score_based_balancer.go#L185-L193), [leader/delegator enacted @ node: services#L261-L275](https://github.com/milvus-io/milvus/blob/v2.6.0/internal/querynodev2/services.go#L261-L275).
[^4]: Shard fanout to segments in v3.0.7: [delegator.go#L638](https://github.com/milvus-io/milvus/blob/v3.0.7/internal/querynodev2/delegator/delegator.go#L638), [executeSubTasks(ctx, tasks, ...): delegator.go#L477](https://github.com/milvus-io/milvus/blob/v3.0.7/internal/querynodev2/delegator/delegator.go#L477)
[^5]: For v2.6-v3.0.x. Upcoming release will change the query fanout process by removing the colocated shard leader/delegator role, with the streaming role determining the shard-query plan before handing it off to the proxy for execution. [Distributed Query View Design Document](https://github.com/milvus-io/milvus/blob/181eaa8d11e685053e89e784309f141b82e72464/docs/design-docs/design_docs/qviews/README.md)
[^6]: For v2.6.0-9, this was forcibly assigned but was switched over to preferential starting v2.6.10+. [score_based_balancer.go#L205](https://github.com/milvus-io/milvus/pull/47192/changes#diff-8429799101bdb14ad9cbce86a2f59a303e20cf75b7619385e2c70031cd45dcdbL205)
