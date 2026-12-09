# ReductStore (time-series blob store)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Streaming, logging and analytics servers](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Rust time-series store for blobs (images, sensor packets); the vendor measured 9x to 83x MinIO's blob throughput, but against a MinIO client that writes and lists one object at a time.

| | |
|---|---|
| **Beats** | MinIO (S3-compatible object store, latest Docker image in February 2024) storing one object per blob; a second post compares TimescaleDB with blobs in a table column |
| **Claimed result** | Blobs per second, MinIO vs ReductStore: 1 KB write 614 vs 9256, read 724 vs 60159; 10 KB write 570 vs 9290, read 632 vs 38996; 100 KB write 422 vs 5434, read 690 vs 10703; 1 MB write 104 vs 975, read 474 vs 1380. TimescaleDB vs ReductStore: 1 KB write 3124 vs 9322, read 40300 vs 51505; 1 MB write 56 vs 898, read 173 vs 1336. Against MinIO that is 15x faster writes and 83x faster reads at 1 KB, and 9.4x and 2.9x at 1 MB (derived from page data). |
| **Workload** | A Python client writes 1 GB of random blobs of 1 KB, 10 KB, 100 KB or 1 MB to a local server in Docker, then reads back everything written in that time range; MinIO gets one PUT per blob and a list-and-filter read, ReductStore gets batched writes and a time-range query, TimescaleDB gets batched INSERTs via psycopg2 execute_values |
| **Metric** | throughput (blobs per second) |
| **Hardware** | Unnamed machine with an NVMe drive |
| **Toolchain** | Docker images reduct/store:latest and minio/minio (unpinned); Python SDKs (reduct-py, minio, psycopg2) |
| **Measured** | 2024-02-08 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux, macOS and Windows binaries; Docker images |
| **Install** | docker run -p 8383:8383 reduct/store:latest (or cargo install reductstore) |
| **Links** | [repository](https://github.com/reductstore/reductstore) · [documentation](https://www.reduct.store/docs) · [benchmark](https://www.reduct.store/blog/comparisons/computer-vision/iot/performance-comparison-reductstore-vs-minio) |

## Verdict

The vendor's blog posts show ReductStore writing 9x to 15x and reading 3x to 83x more blobs per second than MinIO, and 3x to 16x more than TimescaleDB on writes. But the MinIO client writes each blob with its own request and finds blobs by listing the whole folder and filtering names in Python, while the ReductStore client batches writes and runs a server-side time-range query, so much of the gap is the access pattern, not the storage engine.

**Why tier C:** First-party; the Python benchmark code is in the post and in public repositories, but the hardware is only 'an NVMe drive', the images are unpinned (latest), and each figure is a single run.

## Use it when

- You store a continuous history of small binary records (camera frames, vibration samples, robot logs) and read them back by time range
- You want a disk-quota FIFO that drops the oldest data automatically on an edge device

## Skip it when

- You need general object storage with S3 semantics, arbitrary keys and the S3 tool ecosystem
- Your records are small structured rows you aggregate with SQL; the TimescaleDB post itself says to keep TimescaleDB for those

## How it is fast

Records are appended into large time-ordered block files with a per-entry index, so many small blobs share one write and a time-range query streams consecutive records in one HTTP response; an object store pays a request, an object and filesystem metadata per blob, and has no time index to query.

## What it costs

- Not S3-compatible: applications use ReductStore's HTTP API or SDKs
- Built for append-mostly, time-indexed data rather than random updates

## Problems with the evidence

- The MinIO client does one PUT per blob and lists the whole prefix, filtering names client-side, to read; ReductStore writes in batches and queries by time on the server
- Vendor benchmark with unpinned 'latest' images, an unnamed machine and single runs; numbers from early 2024
- The TimescaleDB post was republished in September 2026 with the original 2024 table

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-08</summary>

> February 8, 2024
>
> — [reduct.store/blog/comparisons/computer-vision/iot/performance-compa…](https://www.reduct.store/blog/comparisons/computer-vision/iot/performance-comparison-reductstore-vs-minio)

> On my device with an NVMe drive, these were the numbers I received: Blob Size Operation Minio, blob/s ReductStore, blob/s ReducStore, % 1 KB Write 614 9256 1400 % Read 724 60159 8310 % 10 KB Write 570 9290 1629 % Read 632 38996 6170 % 100 KB Write 422 5434 1288 % Read 690 10703 1552 % 1 MB Write 104 975 936 % Read 474 1380 291 %
>
> — [reduct.store/blog/comparisons/computer-vision/iot/performance-compa…](https://www.reduct.store/blog/comparisons/computer-vision/iot/performance-comparison-reductstore-vs-minio)

> The minio_client does not offer an API for pattern-based data queries. Therefore, the client side has to browse the entire folder to locate the necessary object.
>
> — [reduct.store/blog/comparisons/computer-vision/iot/performance-compa…](https://www.reduct.store/blog/comparisons/computer-vision/iot/performance-comparison-reductstore-vs-minio)

> With ReductStore, you can batch data before writing it to the database. This is more efficient than writing each object individually.
>
> — [reduct.store/blog/comparisons/computer-vision/iot/performance-compa…](https://www.reduct.store/blog/comparisons/computer-vision/iot/performance-comparison-reductstore-vs-minio)

> BLOB_COUNT = 1_000_000_000 // BLOB_SIZE
>
> — [reduct.store/blog/comparisons/computer-vision/iot/performance-compa…](https://www.reduct.store/blog/comparisons/computer-vision/iot/performance-comparison-reductstore-vs-minio)

> On my device, which has an NVMe drive, here are the results I obtained: Chunk Size Operation TimescaleDB, blob/s ReductStore, blob/s ReductStore, % 1 KB Write 3124 9322 +198% Read 40300 51505 +28% 10 KB Write 2114 8395 +297% Read 10241 42322 +313% 100 KB Write 491 5026 +924% Read 1602 11244 +603% 1 MB Write 56 898 +1604% Read 173 1336 +671%
>
> — [reduct.store/blog/comparisons/iot/reductstore-vs-timescaledb](https://www.reduct.store/blog/comparisons/iot/reductstore-vs-timescaledb)

> Keep TimescaleDB when your records are structured rows and you ask for them by aggregate.
>
> — [reduct.store/blog/comparisons/iot/reductstore-vs-timescaledb](https://www.reduct.store/blog/comparisons/iot/reductstore-vs-timescaledb)

</details>
