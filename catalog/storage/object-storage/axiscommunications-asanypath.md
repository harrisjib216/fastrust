# asanypath (async pathlib-style API over S3, Azure, GCS, HTTP, SFTP and FTP, with a Rust/reqwest transport)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [S3-compatible object storage](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Python (anyio) with a Rust/PyO3 transport (reqwest, russh)` · `MIT` · 🟢 active

> One async path API across cloud stores with a Rust HTTP/SFTP transport; level with or slightly ahead of reused SDK clients, with bigger S3 wins against handicapped baselines.

| | |
|---|---|
| **Beats** | s3fs, aiobotocore, azure-sdk, adlfs, gcloud-aio, gcsfs, cloudpathlib, aiohttp/requests and asyncssh |
| **Claimed result** | S3 (live, c=1): read 3.78 ms vs s3fs 9.10 ms, aiobotocore 23.15 ms; write 8.80 vs 12.67 / 28.07 ms. Azurite: read 0.51 vs 1.15 ms azure-sdk. GCS emulator: write 0.45 vs 0.51 ms, read 0.22 vs 0.18 ms (slower). SFTP: read 0.21 vs 0.36 ms asyncssh |
| **Workload** | Write, read, exists and iterdir on 10 small objects per backend, one operation at a time |
| **Metric** | median per-operation latency over 20 rounds |
| **Last commit** | 2026-12-09 |
| **Platforms** | CPython 3.11+ wheels |
| **Install** | pip install asanypath |
| **Links** | [repository](https://github.com/AxisCommunications/asanypath) · [documentation](https://pypi.org/project/asanypath/) · [benchmark](https://github.com/AxisCommunications/asanypath/blob/f8dae91e8a5d57e37cb642f3b297314a7c15f8d5/README.md#benchmarks) |

## Verdict

The per-operation medians are small (20 rounds, 10 objects, concurrency 1), and the clearest S3 wins come from handicapped baselines. The aiobotocore adapter in scripts/bench.py opens a new client for every operation, so its 21.92-28.07 ms includes client and connection setup. s3fs is called through its sync API wrapped in asyncio.to_thread rather than its async mode. Where baselines reuse their clients, the gaps are smaller: Azure read 0.51 vs 1.15 ms, GCS write 0.45 vs 0.51 ms, and GCS read loses (0.22 vs 0.18 ms). Artifactory is within 10% of aiohttp. The native russh SFTP path beats asyncssh by about 1.6-2x. Azure, GCS, SFTP and FTP ran against local emulators. The FTP backend is aioftp itself, so its row is wrapper noise. No hardware or live S3 provider is named.

**Why tier C:** First-party with a committed multi-backend harness, but no hardware, no named live endpoints and no versions.

## Use it when

- You want one async pathlib-like API across S3, Azure, GCS, HTTP and SFTP
- You use asyncssh for SFTP and want lower per-operation latency

## Skip it when

- You need evidence of S3 throughput against a reused aiobotocore client or s3fs in async mode (not measured)

## How it is fast

Cloud and HTTP requests go through a shared reqwest client in Rust with signing done natively, and SFTP runs off the GIL in russh.

## What it costs

- Native extension needed for cloud backends

## Problems with the evidence

- aiobotocore baseline creates a client per operation
- s3fs is called through asyncio.to_thread
- Most backends measured against local emulators
- FTP uses aioftp, so it is not a Rust path

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> | write | **8.80 ms** | 12.67 ms | 28.07 ms | 41.75 ms | | read | **3.78 ms** | 9.10 ms | 23.15 ms | 12.83 ms | | exists | **3.57 ms** | 4.25 ms | 21.92 ms | 4.02 ms |
>
> — [github.com/AxisCommunications/asanypath/blob/f8dae91e8a5d57e37cb642…](https://github.com/AxisCommunications/asanypath/blob/f8dae91e8a5d57e37cb642f3b297314a7c15f8d5/README.md)

> | Operation | asanypath | s3fs | aiobotocore | cloudpathlib |
>
> — [github.com/AxisCommunications/asanypath/blob/f8dae91e8a5d57e37cb642…](https://github.com/AxisCommunications/asanypath/blob/f8dae91e8a5d57e37cb642f3b297314a7c15f8d5/README.md)

> | read | **0.51 ms** | 1.15 ms | 2.44 ms | 3.19 ms |
>
> — [github.com/AxisCommunications/asanypath/blob/f8dae91e8a5d57e37cb642…](https://github.com/AxisCommunications/asanypath/blob/f8dae91e8a5d57e37cb642f3b297314a7c15f8d5/README.md)

> | write | **0.45 ms** | 0.51 ms | 3.53 ms | 0.58 ms | | read | 0.22 ms | **0.18 ms** | 1.48 ms | 0.30 ms |
>
> — [github.com/AxisCommunications/asanypath/blob/f8dae91e8a5d57e37cb642…](https://github.com/AxisCommunications/asanypath/blob/f8dae91e8a5d57e37cb642f3b297314a7c15f8d5/README.md)

> | read | **0.21 ms** | 0.36 ms |
>
> — [github.com/AxisCommunications/asanypath/blob/f8dae91e8a5d57e37cb642…](https://github.com/AxisCommunications/asanypath/blob/f8dae91e8a5d57e37cb642f3b297314a7c15f8d5/README.md)

> Latencies are per-operation medians over 20 rounds. S3 and Artifactory ran against live services; Azure, GCS, SSH/SFTP, and FTP against local emulators
>
> — [github.com/AxisCommunications/asanypath/blob/f8dae91e8a5d57e37cb642…](https://github.com/AxisCommunications/asanypath/blob/f8dae91e8a5d57e37cb642f3b297314a7c15f8d5/README.md)

> | `ftp://` | `FTPPath` | `aioftp` |
>
> — [github.com/AxisCommunications/asanypath/blob/f8dae91e8a5d57e37cb642…](https://github.com/AxisCommunications/asanypath/blob/f8dae91e8a5d57e37cb642f3b297314a7c15f8d5/README.md)

>         async with self._session.create_client("s3", **self._client_kwargs()) as client:             await client.put_object(Bucket=bucket, Key=key, Body=data)
>
> — [github.com/AxisCommunications/asanypath/blob/f8dae91e8a5d57e37cb642…](https://github.com/AxisCommunications/asanypath/blob/f8dae91e8a5d57e37cb642f3b297314a7c15f8d5/scripts/bench.py)

>         await asyncio.to_thread(self._fs.pipe, path, data)
>
> — [github.com/AxisCommunications/asanypath/blob/f8dae91e8a5d57e37cb642…](https://github.com/AxisCommunications/asanypath/blob/f8dae91e8a5d57e37cb642f3b297314a7c15f8d5/scripts/bench.py)

</details>
