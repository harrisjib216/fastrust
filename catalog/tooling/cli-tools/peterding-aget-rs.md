# aget-rs (ag, concurrent chunked downloader)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT/Apache-2.0` · 🟢 active

> Single-threaded async downloader using many range requests; its 10x/50x over curl come from a server throttled per connection, not from faster code.

| | |
|---|---|
| **Beats** | curl with a single connection |
| **Claimed result** | 10 MB file served at 100 KB/s per connection: curl one connection 'time cost: 102s'; aget-rs 10 connections 'time cost: 10s, 10 times faster than curl'; 100 connections 'time cost: 2s, 50 times faster than curl' |
| **Workload** | Downloading a 10 MB file from a local nginx limited to 100 KB/s per connection, with 1, 10 and 100 connections |
| **Metric** | Wall time (time) |
| **OS** | Linux (CI script exits on other OSes) |
| **Measured** | 2019-06 |
| **Last commit** | 2026-06-20 |
| **Platforms** | Linux, macOS and Windows (release binaries) |
| **Install** | Release binaries from the GitHub releases page, or cargo build --release from source (not published on crates.io) |
| **Links** | [repository](https://github.com/PeterDing/aget-rs) · [benchmark](https://github.com/PeterDing/aget-rs/blob/39f5238ffcd967418699633ac230aaa7bc6f3c23/README.md) |

## Verdict

The 10x and 50x are arithmetic from the setup, not measurements of aget-rs's speed: the local nginx caps each connection at 100 KB/s with no connection limit, so 10 MB takes 102 s over curl's one connection and 10 s or 2 s over aget-rs's 10 or 100 range requests, exactly as the script's comments predict. Any multi-connection downloader (aria2c -x, or curl with parallel ranges) would show the same; against servers without a per-connection cap, the README publishes nothing. The numbers date from June 2019.

**Why tier C:** First-party; the nginx config and script are in the repository, but the README gives no machine or versions and the script times a debug build.

## Use it when

- Servers or CDNs that throttle each connection but allow many, where parallel range requests multiply throughput
- You also want M3U8, torrent or magnet downloads from the same tool

## Skip it when

- The link is already saturated by one connection, where splitting adds no speed
- Servers that limit connections per client or do not support range requests

## How it is fast

It splits the file into chunks and fetches them with many concurrent HTTP range requests on one async thread, so total throughput scales with the connection count wherever the server limits bandwidth per connection.

## What it costs

- Opening 100 connections to one server is impolite and may get a client rate-limited or banned

## Problems with the evidence

- The speedup equals the number of connections by construction of the benchmark
- The CI script times target/debug/ag, and the numbers are from 2019
- No comparison with aria2c or other multi-connection downloaders

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> The server which hosts the file has been set a limit rate to 100KB/s, but no connecting count limit.
>
> — [github.com/PeterDing/aget-rs/blob/39f5238ffcd967418699633ac230aaa7b…](https://github.com/PeterDing/aget-rs/blob/39f5238ffcd967418699633ac230aaa7bc6f3c23/README.md)

> real 1m42.147s
>
> — [github.com/PeterDing/aget-rs/blob/39f5238ffcd967418699633ac230aaa7b…](https://github.com/PeterDing/aget-rs/blob/39f5238ffcd967418699633ac230aaa7bc6f3c23/README.md)

> **time cost: 102s**
>
> — [github.com/PeterDing/aget-rs/blob/39f5238ffcd967418699633ac230aaa7b…](https://github.com/PeterDing/aget-rs/blob/39f5238ffcd967418699633ac230aaa7bc6f3c23/README.md)

> **time cost: 10s, 10 times faster than curl**
>
> — [github.com/PeterDing/aget-rs/blob/39f5238ffcd967418699633ac230aaa7b…](https://github.com/PeterDing/aget-rs/blob/39f5238ffcd967418699633ac230aaa7bc6f3c23/README.md)

> **time cost: 2s, 50 times faster than curl**
>
> — [github.com/PeterDing/aget-rs/blob/39f5238ffcd967418699633ac230aaa7b…](https://github.com/PeterDing/aget-rs/blob/39f5238ffcd967418699633ac230aaa7bc6f3c23/README.md)

> It requests a resource with a number of concurrent asynchronous request in a single thread.
>
> — [github.com/PeterDing/aget-rs/blob/39f5238ffcd967418699633ac230aaa7b…](https://github.com/PeterDing/aget-rs/blob/39f5238ffcd967418699633ac230aaa7bc6f3c23/README.md)

> # 10240k / (100 * 100k/s) = 1s, each interval is 102.4k time target/debug/ag http://localhost:9010/abc -s 100 -k 103k
>
> — [github.com/PeterDing/aget-rs/blob/39f5238ffcd967418699633ac230aaa7b…](https://github.com/PeterDing/aget-rs/blob/39f5238ffcd967418699633ac230aaa7bc6f3c23/ci/benchmark.bash)

> if [[ $RUNNER_OS != Linux ]]; then
>
> — [github.com/PeterDing/aget-rs/blob/39f5238ffcd967418699633ac230aaa7b…](https://github.com/PeterDing/aget-rs/blob/39f5238ffcd967418699633ac230aaa7bc6f3c23/ci/benchmark.bash)

</details>
