# obstore (Python object storage client)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust core (the object_store crate through PyO3) with a Python API` · `MIT` · 🟢 active

> Python S3/GCS/Azure client built on Rust's object_store; 1.5x-2.9x the throughput of aioboto3 for many small concurrent async reads, about even for large ones.

| | |
|---|---|
| **Beats** | fsspec's async S3 filesystem (s3fs 2024.12.0) and aioboto3 13.4.0, the async wrapper around boto3; aiohttp 3.11 making the same signed range requests by hand is the closest pure-Python-plus-C comparison |
| **Claimed result** | README: roughly 9x higher throughput than fsspec and 2.8x higher throughput than aioboto3 for many concurrent, small, get requests from an async context. Mean received MB/s in the cited and later runs (derived from page data): January 2025, obstore 18.1 vs fsspec 2.07 (8.7x) and aiohttp 4.93 (3.7x), February 2025 on EC2 m5.4xlarge, obstore 253.4 vs aioboto3 87.9 (2.9x) and aiohttp 216.6 and 231.6 (1.09x-1.17x), April 2025 on m5.8xlarge, 16 KB ranges 220.7 vs aioboto3 143.2 (1.54x), 64 KB 795.6 vs 521.0 (1.53x), 1 MB 934.0 vs 1039.1 (0.90x) |
| **Workload** | Many concurrent async GET requests for the first 16 KB (and, in the April 2025 run, 16 KB to 8 MB) of one Sentinel-2 COG file in the public sentinel-cogs bucket in us-west-2, up to 500 in flight, measuring the container's network receive rate with cAdvisor and Prometheus. |
| **Metric** | throughput |
| **Hardware** | January 2025 run: not stated; February 2025: AWS m5.4xlarge; April 2025: AWS m5.8xlarge |
| **Toolchain** | Python 3.11+ (poetry); obstore 0.3.0 (0.4.0 in April 2025), aioboto3 13.4.0, s3fs/fsspec 2024.12.0, aiohttp 3.11.11 (3.11.18 in April 2025) |
| **Measured** | 2025-02-19 |
| **Last commit** | 2026-12-07 |
| **Platforms** | CPython wheels for Linux, macOS and Windows; Amazon S3 and S3-compatible stores, Google Cloud Storage, Azure Storage, HTTP and local files |
| **Install** | pip install obstore |
| **Links** | [repository](https://github.com/developmentseed/obstore) · [documentation](https://developmentseed.org/obstore/latest/) · [benchmark](https://github.com/geospatial-jeff/pyasyncio-benchmark/blob/40e67509a248c5102a6b1608bcb9773295691213/test_results/20250218_results/ec2_m5/aggregated_results.csv) |

## Verdict

The README's 9x over fsspec comes from a January 2025 run of a few seconds per library, before the benchmark had an EC2 setup, and the 2.8x over aioboto3 from one EC2 run in February 2025. In that EC2 run a plain aiohttp client got within 1.1x-1.2x of obstore, and the benchmark's later run with request sizes varied shows obstore 1.5x ahead of aioboto3 for 16-64 KB reads but 10% behind at 1 MB. The gain is real for many small concurrent reads; it is mostly the overhead of aioboto3 and fsspec, not of Python HTTP in general.

**Why tier C:** The benchmark code, library versions (poetry.lock) and EC2 instance types are public, but the results are raw CSV files from single runs with no write-up, the repository is the one obstore's own blog calls its benchmarking, and later runs disagree with the headline numbers.

## Use it when

- You issue many concurrent small range reads from async Python, such as COG headers, Zarr chunks or Parquet footers, where per-request Python overhead is the limit
- You want one client for S3, GCS and Azure without boto3, botocore or fsspec as dependencies

## Skip it when

- You transfer a few large objects: in the April 2025 run aioboto3 and plain aiohttp were as fast or faster from 256 KB up, and obstore had failed requests at 4 MB and 8 MB
- You make one request at a time: obstore's own docs expect no gain there, since network conditions rather than Python overhead are the limit
- You need boto3's full S3 API, such as bucket management

## How it is fast

Requests are made by the Rust object_store crate on a Tokio runtime with a reqwest connection pool, so signing, HTTP and response handling run outside the interpreter and without the GIL; Python only awaits a future and receives the bytes zero-copy through the buffer protocol. aioboto3 and s3fs instead run botocore's request building, signing and response parsing in Python for every request, which dominates when each request moves only a few kilobytes.

## What it costs

- A smaller API than boto3: no bucket administration, ACLs or S3 Select; it covers get, put, list, copy, rename and delete
- Errors and retries follow object_store's behaviour, not botocore's configuration

## Problems with the evidence

- The 9x is from a January 2025 run of seconds per library with no instance type recorded, in which obstore made 25,000 requests and fsspec 10,000; in the April 2025 run every fsspec request failed, so no later fsspec figure exists
- The benchmark repository is by Jeff Albrecht, not the obstore maintainers, but obstore's 0.5 release post calls it 'benchmarking obstore' and obstore's author edited its README; it is not an independent review
- Each figure is one run; obstore's own throughput on the 16 KB header test ranged from 46.9 MB/s (April 23) to 253.4 MB/s (February 19) between runs
- The 2.8x compares against aioboto3, which is much slower than aiohttp on the same requests; against aiohttp the February 2025 margin is 1.09x-1.17x (derived from page data)
- obstore's docs say the synchronous API has not been benchmarked; the Zarr comparison its 0.4 post cites (load times cut in half versus fsspec) is chart-only

## Evidence

<details>
<summary>19 quotes from the sources, checked 2026-12-08</summary>

> [^1]: Benchmarking is ongoing, but preliminary results indicate roughly [9x higher throughput than fsspec](https://github.com/geospatial-jeff/pyasyncio-benchmark/blob/fe8f290cb3282dcc3bc96cae06ed5f90ad326eff/test_results/cog_header_results.csv) and [2.8x higher throughput than aioboto3](https://github.com/geospatial-jeff/pyasyncio-benchmark/blob/40e67509a248c5102a6b1608bcb9773295691213/test_result…
>
> — [github.com/developmentseed/obstore/blob/a25c5c890d3cfbb9d38a642ac5c…](https://github.com/developmentseed/obstore/blob/a25c5c890d3cfbb9d38a642ac5c6f9d932f58edc/README.md)

> That specific benchmark considered fetching the first 16KB of a file many times from an async context.
>
> — [github.com/developmentseed/obstore/blob/a25c5c890d3cfbb9d38a642ac5c…](https://github.com/developmentseed/obstore/blob/a25c5c890d3cfbb9d38a642ac5c6f9d932f58edc/docs/performance.md)

> **Using the synchronous API**. We haven't benchmarked the synchronous API.
>
> — [github.com/developmentseed/obstore/blob/a25c5c890d3cfbb9d38a642ac5c…](https://github.com/developmentseed/obstore/blob/a25c5c890d3cfbb9d38a642ac5c6f9d932f58edc/docs/performance.md)

> - Single-request throughput: if you're making _one request_, the limiting factor is likely network conditions, not Python overhead, so it's unlikely that obstore will be faster.
>
> — [github.com/developmentseed/obstore/blob/a25c5c890d3cfbb9d38a642ac5c…](https://github.com/developmentseed/obstore/blob/a25c5c890d3cfbb9d38a642ac5c6f9d932f58edc/docs/performance.md)

> We've continued work on [benchmarking obstore](https://github.com/geospatial-jeff/pyasyncio-benchmark).
>
> — [github.com/developmentseed/obstore/blob/a25c5c890d3cfbb9d38a642ac5c…](https://github.com/developmentseed/obstore/blob/a25c5c890d3cfbb9d38a642ac5c6f9d932f58edc/docs/blog/posts/obstore-0.5.md)

> fsspec_async,cog_header,2025-01-28 08:06:26.258247,2025-01-28 08:07:44.079897,10000,0,10000,b207a6e3b37a5fd48c33407f6f662bdc0ddfb906e04662a864c8154b08d38d1e,1,72.0,2068585.2763197517
>
> — [github.com/geospatial-jeff/pyasyncio-benchmark/blob/fe8f290cb3282dc…](https://github.com/geospatial-jeff/pyasyncio-benchmark/blob/fe8f290cb3282dcc3bc96cae06ed5f90ad326eff/test_results/cog_header_results.csv)

> aiohttp,cog_header,2025-01-28 08:06:04.100033,2025-01-28 08:06:12.246690,10000,0,10000,dd9a3826b11488f4b48ccf222b5eddfa036c01d4a99d43ba9408c46629189e6a,1,7.0,4933292.426246697
>
> — [github.com/geospatial-jeff/pyasyncio-benchmark/blob/fe8f290cb3282dc…](https://github.com/geospatial-jeff/pyasyncio-benchmark/blob/fe8f290cb3282dcc3bc96cae06ed5f90ad326eff/test_results/cog_header_results.csv)

> obstore,cog_header,2025-01-28 08:11:52.301688,2025-01-28 08:12:02.238360,25000,0,25000,86439a7c03196225bbf5b6967e6a4ff87d8dc455b5675d1442fe273b7525a796,1,6.0,18095177.183682714
>
> — [github.com/geospatial-jeff/pyasyncio-benchmark/blob/fe8f290cb3282dc…](https://github.com/geospatial-jeff/pyasyncio-benchmark/blob/fe8f290cb3282dcc3bc96cae06ed5f90ad326eff/test_results/cog_header_results.csv)

> obstore,cog_header,2025-02-19 04:04:04.916245,2025-02-19 04:07:38.248813,3000000,0,3e1e7817-4ed7-4036-8f49-ea36c78b7a5f,250,True,30,True,184.0,253384242.38919276
>
> — [github.com/geospatial-jeff/pyasyncio-benchmark/blob/40e67509a248c51…](https://github.com/geospatial-jeff/pyasyncio-benchmark/blob/40e67509a248c5102a6b1608bcb9773295691213/test_results/20250218_results/ec2_m5/aggregated_results.csv)

> aioboto3,cog_header,2025-02-19 02:57:37.562635,2025-02-19 03:04:26.062449,2000000,0,b014b757-2635-4e0b-bb7e-fce116f3645b,250,True,30,True,379.0,87910179.81740437
>
> — [github.com/geospatial-jeff/pyasyncio-benchmark/blob/40e67509a248c51…](https://github.com/geospatial-jeff/pyasyncio-benchmark/blob/40e67509a248c5102a6b1608bcb9773295691213/test_results/20250218_results/ec2_m5/aggregated_results.csv)

> aiohttp,cog_header,2025-02-19 03:44:11.272613,2025-02-19 03:46:57.541452,2000000,13,54da7216-2f40-4a04-b828-efc57da2e9ae,250,True,30,True,137.0,216605086.93353295
>
> — [github.com/geospatial-jeff/pyasyncio-benchmark/blob/40e67509a248c51…](https://github.com/geospatial-jeff/pyasyncio-benchmark/blob/40e67509a248c5102a6b1608bcb9773295691213/test_results/20250218_results/ec2_m5/aggregated_results.csv)

> aiohttp,cog_header,2025-02-19 03:49:58.337298,2025-02-19 03:56:23.434082,5000000,5,bb3d2c60-34ea-4d0c-b584-5fcc23ebdad2,250,True,30,True,356.0,231605561.08586794
>
> — [github.com/geospatial-jeff/pyasyncio-benchmark/blob/40e67509a248c51…](https://github.com/geospatial-jeff/pyasyncio-benchmark/blob/40e67509a248c5102a6b1608bcb9773295691213/test_results/20250218_results/ec2_m5/aggregated_results.csv)

> obstore,fetch_range,"{""request_size"": 16384}",2025-04-29 20:55:14.484525,2025-04-29 20:56:40.065753,1041010,0,97653534-c788-44a9-aee5-bbcf4bf8ab35,100,True,30,True,76.0,220729288.6297807
>
> — [github.com/geospatial-jeff/pyasyncio-benchmark/blob/8809b62125ae75b…](https://github.com/geospatial-jeff/pyasyncio-benchmark/blob/8809b62125ae75b3d216475e9964a6df4d96a91c/test_results/20250430_results/fetch_range_parameterized/aggregated_results.csv)

> aioboto3,fetch_range,"{""request_size"": 16384}",2025-04-29 21:13:18.287793,2025-04-29 21:14:33.338090,600558,0,76286316-36ae-4a36-b48c-1b8ce146f30a,100,True,30,True,66.0,143189067.12507024
>
> — [github.com/geospatial-jeff/pyasyncio-benchmark/blob/8809b62125ae75b…](https://github.com/geospatial-jeff/pyasyncio-benchmark/blob/8809b62125ae75b3d216475e9964a6df4d96a91c/test_results/20250430_results/fetch_range_parameterized/aggregated_results.csv)

> obstore,fetch_range,"{""request_size"": 65536}",2025-04-29 20:58:37.088418,2025-04-29 21:00:06.660074,1031695,0,cda92233-50c0-4912-a9cc-3779a9c5b9fa,100,True,30,True,80.0,795575097.6958501
>
> — [github.com/geospatial-jeff/pyasyncio-benchmark/blob/8809b62125ae75b…](https://github.com/geospatial-jeff/pyasyncio-benchmark/blob/8809b62125ae75b3d216475e9964a6df4d96a91c/test_results/20250430_results/fetch_range_parameterized/aggregated_results.csv)

> aioboto3,fetch_range,"{""request_size"": 65536}",2025-04-29 21:16:20.534671,2025-04-29 21:17:32.385506,549075,0,3aa9ddff-52de-4524-89e8-5b9cf23bddce,100,True,30,True,62.0,521033517.1216247
>
> — [github.com/geospatial-jeff/pyasyncio-benchmark/blob/8809b62125ae75b…](https://github.com/geospatial-jeff/pyasyncio-benchmark/blob/8809b62125ae75b3d216475e9964a6df4d96a91c/test_results/20250430_results/fetch_range_parameterized/aggregated_results.csv)

> obstore,fetch_range,"{""request_size"": 1048576}",2025-04-29 21:05:48.905277,2025-04-29 21:07:22.143968,70690,20,b42da29a-edb4-4cbb-a764-d487169ca8ac,100,True,30,True,84.0,934010090.4425936
>
> — [github.com/geospatial-jeff/pyasyncio-benchmark/blob/8809b62125ae75b…](https://github.com/geospatial-jeff/pyasyncio-benchmark/blob/8809b62125ae75b3d216475e9964a6df4d96a91c/test_results/20250430_results/fetch_range_parameterized/aggregated_results.csv)

> aioboto3,fetch_range,"{""request_size"": 1048576}",2025-04-29 21:22:17.900700,2025-04-29 21:23:31.332685,68257,0,c4211a40-23b2-46ae-8531-0f54908dec8a,100,True,30,True,64.0,1039132151.3199291
>
> — [github.com/geospatial-jeff/pyasyncio-benchmark/blob/8809b62125ae75b…](https://github.com/geospatial-jeff/pyasyncio-benchmark/blob/8809b62125ae75b3d216475e9964a6df4d96a91c/test_results/20250430_results/fetch_range_parameterized/aggregated_results.csv)

> fsspec_async,fetch_range,"{""request_size"": 16384}",2025-04-30 00:32:26.911764,2025-04-30 00:33:37.565738,1393363,1393363
>
> — [github.com/geospatial-jeff/pyasyncio-benchmark/blob/8809b62125ae75b…](https://github.com/geospatial-jeff/pyasyncio-benchmark/blob/8809b62125ae75b3d216475e9964a6df4d96a91c/test_results/20250430_results/fetch_range_parameterized/aggregated_results.csv)

</details>
