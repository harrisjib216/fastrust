# Qdrant (vector database server)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Vector similarity search](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Rust vector database server; leads throughput in its own 2024 benchmark against Milvus, Weaviate, Elasticsearch and Redis, but competitors' later runs put Postgres and Milvus ahead.

| | |
|---|---|
| **Beats** | Other open-source vector database servers rather than FAISS or hnswlib, which Qdrant's benchmark declines to compare against: in Qdrant's June 2024 run, Milvus 2.3.1, Weaviate 1.25.1, Elasticsearch 8.10.2 and Redis (RediSearch 2.8.8), per the compose files of the time; in competitors' runs, Postgres 16.8 with pgvector 0.6.1 and pgvectorscale 0.7.0 (Timescale) and Milvus 2.5.11 (Zilliz) |
| **Claimed result** | Claimed: "Qdrant achieves highest RPS and lowest latencies in almost all the scenarios, no matter the precision threshold and the metric we choose" (updated January/June 2024). Qdrant's raw data, dbpedia-openai 1M 1536-dimensional vectors, 100 parallel clients, best configuration at 0.99 mean precision or more: Qdrant 1238.00 requests per second vs Weaviate 845.49, Elasticsearch 712.98, Redis 337.35 and Milvus 219.11. Qdrant is 1.46x, 1.74x, 3.67x and 5.65x higher (derived from page data). On that dataset Milvus's upload plus indexing took 69.87 s against Qdrant's 1466.17 s; one client on deep-image-96 at 0.95 precision or more, Redis 381.65 vs Qdrant 314.46 requests per second. Timescale, 50M Cohere 768-dimensional vectors at 99% recall: Postgres with pgvector and pgvectorscale 471.57 queries per second vs Qdrant 41.47 (11.4x); Qdrant's p95 latency 36.73 ms vs 60.42 ms; index builds about 11.1 hours for pgvectorscale vs 3.3 for Qdrant. Zilliz VectorDBBench, Cohere 1M 768-dimensional vectors on 16c64g: Qdrant Cloud 1242.428 QPS at recall 0.9474 vs Milvus with SQ8 3465.1696 at 0.9528. Milvus is 2.8x faster in Zilliz's run and indexed 21x faster in Qdrant's dbpedia run (derived from page data). |
| **Workload** | ANN-Benchmarks-style search through each engine's Python client: upload a dataset, wait for indexing, then run the test queries with 1 or 100 client threads; each engine's index settings are swept and the fastest configuration above a mean-precision threshold is kept. Qdrant's run: dbpedia-openai 1M x 1536 (cosine), deep-image 10M x 96, gist 1M x 960 and glove 1.2M x 100, top-10, server limited to 25 GB of RAM. Timescale's: 50M Cohere Wikipedia embeddings x 768 at 99% recall, Qdrant with binary quantization and rescoring. Zilliz's: Cohere 1M x 768, top-100, concurrency up to 80. |
| **Metric** | throughput (requests per second at a precision threshold), latency and indexing time |
| **Hardware** | Qdrant's run: server Azure Standard D8s v3 (8 vCPUs, 32 GiB), client Standard D8ls v5; Timescale: AWS r6id.4xlarge (16 vCPUs, 128 GB, local NVMe) for server and client; Zilliz: 16 vCPU, 64 GB instances (Qdrant Cloud managed, Milvus self-hosted) |
| **OS** | Timescale: Ubuntu 24.04; otherwise not stated |
| **Toolchain** | Engines run from their release Docker images; Qdrant's run used Qdrant 1.9.5 per its compose file, Timescale's 1.13.4, Zilliz's Qdrant Cloud 1.14.1 |
| **Measured** | 2024-06-15 |
| **Last commit** | 2026-12-07 |
| **Platforms** | Server for Linux, macOS and Windows (Docker images for x86_64 and arm64), with clients in Rust (qdrant-client), Python, Go, Java, .NET and TypeScript over gRPC or REST |
| **Install** | docker run -p 6333:6333 -p 6334:6334 qdrant/qdrant; client: cargo add qdrant-client |
| **Links** | [repository](https://github.com/qdrant/qdrant) · [documentation](https://qdrant.tech/documentation/) · [benchmark](https://qdrant.tech/benchmarks/) |

## Verdict

In Qdrant's own benchmark, Qdrant leads multi-client throughput at 0.99 precision on 1M 1536-dimensional vectors, by 1.46x over Weaviate and 5.65x over Milvus. But Redis answers single queries faster on two of the four datasets, and Milvus indexes about 21x faster. That data is from June 2024. Two competitors' later runs reverse the throughput result: Timescale measured Postgres with pgvectorscale at 11.4x Qdrant's queries per second on 50M vectors (Qdrant had the better tail latency and built its index 3.4x faster), and Zilliz measured self-hosted Milvus at 2.8x Qdrant Cloud's queries per second at about the same recall. "Highest RPS and lowest latencies in almost all the scenarios" holds only on Qdrant's own setup.

**Why tier B:** Qdrant's benchmark harness (vector-db-benchmark), configurations, raw results and hardware are public, but it is a vendor benchmark that says it is probably biased. The counter-evidence is independent of Qdrant's authors but comes from competing vendors (Timescale's fork of ANN-Benchmarks and Zilliz's VectorDBBench), each publishing machine sizes and engine versions; no compiler details anywhere.

## Use it when

- You need a standalone vector database with filtering, payloads, replication and sharding rather than an embedded index
- Many concurrent clients on a dataset that fits the node's RAM with quantization, the case where Qdrant's own run shows it ahead
- Filtered search is common: Qdrant's payload-aware HNSW avoids the accuracy collapse of post-filtering

## Skip it when

- You only need an in-process index for a Rust program: an embedded library avoids the server and client round-trips that these benchmarks include
- You already run Postgres and need high throughput on tens of millions of vectors: pgvectorscale beat Qdrant 11.4x in Timescale's run
- Indexing time dominates: Milvus indexed far faster in Qdrant's own data

## How it is fast

Each collection is split into segments, each with its own HNSW graph, searched in parallel and merged. The HNSW graph gets extra links per payload value (filterable HNSW), and a query planner picks between graph search and a payload-index scan by the filter's estimated cardinality, so filtered queries neither post-filter nor pass a full mask. Scalar, binary and product quantization keep compressed vectors in RAM and rescore the top candidates against originals on disk (memory-mapped, or io_uring), with SIMD distance kernels for x86 and Arm.

## What it costs

- A separate server to deploy and operate, with its own storage, snapshots and upgrades
- Index builds and quantization settings trade indexing time and memory against recall; the defaults weren't the fastest configuration in any of these runs
- Throughput depends heavily on segment, quantization and HNSW settings, so results don't transfer between datasets without tuning

## Problems with the evidence

- Every benchmark here is by a vendor: Qdrant says of its own "Are we biased? Probably, yes.", and Timescale and Zilliz sell competing products.
- Qdrant's published results are from June 2024 with Qdrant 1.9.5 and Milvus 2.3.1; the server is now 1.20, and the harness repository has since moved to newer images without republishing.
- Qdrant's FAQ explains why it doesn't compare against FAISS or Annoy, so there is no number against an in-process library.
- Qdrant's best configurations use scalar quantization ("qdrant-sq") while some competitors ran full precision; Zilliz's run gave Milvus SQ8 against full-precision Qdrant Cloud, a managed service reached over the network.
- Timescale ran Qdrant's throughput test in batch mode and says it struggled to tune Qdrant's HNSW parameters; Qdrant led its latency percentiles.
- All numbers go through Python clients (gRPC for Qdrant), so client overhead is part of the measurement.

## Evidence

<details>
<summary>31 quotes from the sources, checked 2026-12-08</summary>

> Qdrant achieves highest RPS and lowest latencies in almost all the scenarios, no matter the precision threshold and the metric we choose.
>
> — [qdrant.tech/benchmarks/](https://qdrant.tech/benchmarks/)

> Updated: January/June 2024
>
> — [qdrant.tech/benchmarks/](https://qdrant.tech/benchmarks/)

> Milvus is the fastest when it comes to indexing time and maintains good precision.
>
> — [qdrant.tech/benchmarks/](https://qdrant.tech/benchmarks/)

> It also achieved low latency with single thread, however its latency goes up quickly with more parallel requests.
>
> — [qdrant.tech/benchmarks/](https://qdrant.tech/benchmarks/)

> Server: 8 vcpus, 32 GiB memory, 64GiB storage
>
> — [qdrant.tech/benchmarks/](https://qdrant.tech/benchmarks/)

> Are we biased? Probably, yes.
>
> — [qdrant.tech/benchmarks/](https://qdrant.tech/benchmarks/)

> Why you are not comparing with FAISS or Annoy?
>
> — [qdrant.tech/benchmarks/](https://qdrant.tech/benchmarks/)

> "setup_name": "qdrant-sq-rps-m-64-ef-512", "dataset_name": "dbpedia-openai-1M-1536-angular", "upload_time": 211.02451519703027, "total_upload_time": 1466.1785857389914, "p95_time": 0.0049595953045354696, "rps": 1238.0016347972962, "parallel": 100, "p99_time": 0.008626417246123319, "mean_time": 0.00354270715782186, "mean_precisions": 0.9915200000000001,
>
> — [qdrant.tech/benchmarks/results-1-100-thread-2024-06-15.json](https://qdrant.tech/benchmarks/results-1-100-thread-2024-06-15.json)

> "setup_name": "latest-weaviate-m32", "dataset_name": "dbpedia-openai-1M-1536-angular", "upload_time": 836.9633269459009, "total_upload_time": 836.9633825644851, "parallel": 100, "engine_params": { "ef": 256 }, "mean_time": 0.10114564417898655, "mean_precisions": 0.9950399999999998, "std_time": 0.03514314062092781, "min_time": 0.007459118962287903, "max_time": 0.2930614799261093, "rps": 845.4959659…
>
> — [qdrant.tech/benchmarks/results-1-100-thread-2024-06-15.json](https://qdrant.tech/benchmarks/results-1-100-thread-2024-06-15.json)

> "setup_name": "elasticsearch-m-32-ef-256", "dataset_name": "dbpedia-openai-1M-1536-angular", "upload_time": 1400.049110705033, "total_upload_time": 10058.765229195007, "p95_time": 0.12137416162877344, "rps": 712.986780406697, "parallel": 100, "p99_time": 0.1297527443745639, "mean_time": 0.09075350076924078, "mean_precisions": 0.99006,
>
> — [qdrant.tech/benchmarks/results-1-100-thread-2024-06-15.json](https://qdrant.tech/benchmarks/results-1-100-thread-2024-06-15.json)

> "setup_name": "redis-m-32-ef-512", "dataset_name": "dbpedia-openai-1M-1536-angular", "upload_time": 10910.278148930985, "total_upload_time": 10910.278176284977, "p95_time": 0.2988632217282429, "rps": 337.3548762635344, "parallel": 100, "p99_time": 0.3560698534315453, "mean_time": 0.2777310832571238, "mean_precisions": 0.99164,
>
> — [qdrant.tech/benchmarks/results-1-100-thread-2024-06-15.json](https://qdrant.tech/benchmarks/results-1-100-thread-2024-06-15.json)

> "setup_name": "milvus-m-16-ef-128", "dataset_name": "dbpedia-openai-1M-1536-angular", "upload_time": 16.44080770702567, "total_upload_time": 69.87649160204455, "p95_time": 0.4413246157404501, "rps": 219.1164855675971, "parallel": 100, "p99_time": 0.5766513449500781, "mean_time": 0.39331543537132674, "mean_precisions": 0.99734,
>
> — [qdrant.tech/benchmarks/results-1-100-thread-2024-06-15.json](https://qdrant.tech/benchmarks/results-1-100-thread-2024-06-15.json)

> "setup_name": "redis-m-64-ef-512", "dataset_name": "deep-image-96-angular", "upload_time": 40278.94373696999, "total_upload_time": 40278.943770205995, "p95_time": 0.0032086467501358127, "rps": 381.6541735529214, "parallel": 1, "p99_time": 0.0036309680904378183, "mean_time": 0.002572175571067783, "mean_precisions": 0.9515720000000001,
>
> — [qdrant.tech/benchmarks/results-1-100-thread-2024-06-15.json](https://qdrant.tech/benchmarks/results-1-100-thread-2024-06-15.json)

> "setup_name": "qdrant-sq-rps-m-16-ef-128", "dataset_name": "deep-image-96-angular", "upload_time": 284.7286567820047, "total_upload_time": 1419.7107531639995, "p95_time": 0.0037679739762097593, "rps": 314.46906998496655, "parallel": 1, "p99_time": 0.004177009910345078, "mean_time": 0.003116243740171194, "mean_precisions": 0.9543710000000001,
>
> — [qdrant.tech/benchmarks/results-1-100-thread-2024-06-15.json](https://qdrant.tech/benchmarks/results-1-100-thread-2024-06-15.json)

> image: ${CONTAINER_REGISTRY:-docker.io}/qdrant/qdrant:v1.9.5
>
> — [github.com/qdrant/vector-db-benchmark/blob/a7d5d68e4e953f53f5c65be4…](https://github.com/qdrant/vector-db-benchmark/blob/a7d5d68e4e953f53f5c65be4240e100ef60af54e/engine/servers/qdrant-single-node/docker-compose.yaml)

> image: milvusdb/milvus:v2.3.1
>
> — [github.com/qdrant/vector-db-benchmark/blob/a7d5d68e4e953f53f5c65be4…](https://github.com/qdrant/vector-db-benchmark/blob/a7d5d68e4e953f53f5c65be4240e100ef60af54e/engine/servers/milvus-single-node/docker-compose.yaml)

> image: cr.weaviate.io/semitechnologies/weaviate:1.25.1
>
> — [github.com/qdrant/vector-db-benchmark/blob/a7d5d68e4e953f53f5c65be4…](https://github.com/qdrant/vector-db-benchmark/blob/a7d5d68e4e953f53f5c65be4240e100ef60af54e/engine/servers/weaviate-single-node/docker-compose.yaml)

> image: docker.elastic.co/elasticsearch/elasticsearch:8.10.2
>
> — [github.com/qdrant/vector-db-benchmark/blob/a7d5d68e4e953f53f5c65be4…](https://github.com/qdrant/vector-db-benchmark/blob/a7d5d68e4e953f53f5c65be4240e100ef60af54e/engine/servers/elasticsearch-single-node/docker-compose.yaml)

> image: redislabs/redisearch:2.8.8
>
> — [github.com/qdrant/vector-db-benchmark/blob/a7d5d68e4e953f53f5c65be4…](https://github.com/qdrant/vector-db-benchmark/blob/a7d5d68e4e953f53f5c65be4240e100ef60af54e/engine/servers/redis-single-node/docker-compose.yaml)

> In terms of throughput at 99 % recall, Postgres with pgvector and pgvectorscale demonstrates significantly higher capacity on a single node, achieving 11.4x more throughput than Qdrant (471.57 queries per second vs. 41.47 QPS).
>
> — [tigerdata.com/blog/pgvector-vs-qdrant](https://www.tigerdata.com/blog/pgvector-vs-qdrant)

> Qdrant achieves 1 % better p50 query latency (30.75 ms vs. 31.07 ms), 39 % lower p95 latency (36.73 ms vs. 60.42 ms), and 48 % better p99 query latency (38.71 ms vs. 74.60 ms) compared to Postgres with pgvector and pgvectorscale.
>
> — [tigerdata.com/blog/pgvector-vs-qdrant](https://www.tigerdata.com/blog/pgvector-vs-qdrant)

> Pgvectorscale took around 11.1 hours to build an index for 50M vectors. Qdrant took only around 3.3 hours to build the same index.
>
> — [tigerdata.com/blog/pgvector-vs-qdrant](https://www.tigerdata.com/blog/pgvector-vs-qdrant)

> Dataset: 50 million Cohere embeddings of 768 dimensions each.
>
> — [tigerdata.com/blog/pgvector-vs-qdrant](https://www.tigerdata.com/blog/pgvector-vs-qdrant)

> Qdrant version 1.13.4 deployed via Docker
>
> — [tigerdata.com/blog/pgvector-vs-qdrant](https://www.tigerdata.com/blog/pgvector-vs-qdrant)

> We ran Postgres version 16.8, pgvector version 0.6.1, pgvectorscale version 0.7.0.
>
> — [tigerdata.com/blog/pgvector-vs-qdrant](https://www.tigerdata.com/blog/pgvector-vs-qdrant)

> We used AWS r6id.4xlarge EC2 machines, which have 16 vCPUs and 128 GB RAM.
>
> — [tigerdata.com/blog/pgvector-vs-qdrant](https://www.tigerdata.com/blog/pgvector-vs-qdrant)

> We should note that we had trouble finding the right parameters for Qdrant’s HNSW.
>
> — [tigerdata.com/blog/pgvector-vs-qdrant](https://www.tigerdata.com/blog/pgvector-vs-qdrant)

> "load_duration": 1499.8799, "qps": 1242.428, "serial_latency_p99": 0.0064, "recall": 0.9474,
>
> — [github.com/zilliztech/VectorDBBench/blob/0faf2d39580996746dbc499739…](https://github.com/zilliztech/VectorDBBench/blob/0faf2d39580996746dbc499739eaed3ff53e470a/vectordb_bench/results/QdrantCloud/result_20250602_standard_qdrantcloud.json)

> "db_label": "16c64g", "version": "1.14.1",
>
> — [github.com/zilliztech/VectorDBBench/blob/0faf2d39580996746dbc499739…](https://github.com/zilliztech/VectorDBBench/blob/0faf2d39580996746dbc499739eaed3ff53e470a/vectordb_bench/results/QdrantCloud/result_20250602_standard_qdrantcloud.json)

> "load_duration": 916.29, "qps": 3465.1696, "serial_latency_p99": 0.0022, "recall": 0.9528,
>
> — [github.com/zilliztech/VectorDBBench/blob/0faf2d39580996746dbc499739…](https://github.com/zilliztech/VectorDBBench/blob/0faf2d39580996746dbc499739eaed3ff53e470a/vectordb_bench/results/Milvus/result_20250509_standard_milvus.json)

> "db_label": "16c64g-sq8", "version": "2.5.11",
>
> — [github.com/zilliztech/VectorDBBench/blob/0faf2d39580996746dbc499739…](https://github.com/zilliztech/VectorDBBench/blob/0faf2d39580996746dbc499739eaed3ff53e470a/vectordb_bench/results/Milvus/result_20250509_standard_milvus.json)

</details>
