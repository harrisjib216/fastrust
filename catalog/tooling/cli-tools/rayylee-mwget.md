# mwget (multi-connection wget)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `LGPL-3.0-only` · 🟢 active

> A wget-style downloader that splits a file across 4 HTTP range connections; its 4x-over-wget table is an artifact of a per-connection rate limit in the test server.

| | |
|---|---|
| **Beats** | GNU wget and curl, one connection each (versions not stated) |
| **Claimed result** | Download time in ms, mwget vs wget vs curl: small 2538 vs 10232 vs 10231; mid 12792 vs 51254 vs 51310; large 51335 vs 205279 vs 205341. README: "approximately 4x faster" and "often achieving 2x to 10x". Ratios vs wget 4.03x, 4.01x and 4.00x (derived from page data), equal to the default of 4 connections |
| **Workload** | benchmarks/run.sh starts a local nginx serving 10 MB and 50 MB random files and a 200 MB sparse file with limit_rate 1000k, then runs mwget, wget and curl simultaneously in three tmux panes against 127.0.0.1 and records each tool's wall time once. |
| **Metric** | wall time per download (ms), one run |
| **Toolchain** | cargo build --release; rustc version not stated |
| **Last commit** | 2026-09-20 |
| **Platforms** | Linux, macOS and Windows (Tokio and reqwest with rustls) |
| **Install** | cargo install mwget (crates.io has 1.0.2; the repository is at 1.2.0), or cargo build --release from source |
| **Links** | [repository](https://github.com/rayylee/mwget) · [benchmark](https://github.com/rayylee/mwget/blob/33d8f90e6c489b6c19dc47f5fa0cfcc4040da8df/README.md) |

## Verdict

The "approximately 4x faster" table is produced by an nginx server that caps every request at 1000 KB/s with limit_rate; mwget opens 4 connections by default, so it gets 4x the cap and finishes in a quarter of the time (10232 / 2538 ms is about 4.03x, 205279 / 51335 ms about 4.00x, derived from page data). It measures the throttle, not the client, and says nothing about a link a single connection can already fill.

**Why tier C:** First-party; the benchmark scripts are in the repository, but no hardware, versions or repeat counts are given, and all three tools ran at the same time against one local server.

## Use it when

- A server or CDN throttles each connection and allows range requests, so parallel ranges multiply the rate
- You want a wget-like command line with segmented downloads in a single Rust binary

## Skip it when

- One connection already saturates your link, where parallel ranges add nothing
- Servers that forbid or penalise multiple concurrent connections from one client
- You need wget's full feature set; mwget disables concurrency for --continue and --recursive

## How it is fast

It issues several HTTP range requests in parallel (4 by default, -n to change) and writes the pieces into one file. That helps only when something limits each connection rather than the link: per-connection server throttles, long-fat-network TCP windows, or per-flow shaping.

## What it costs

- Several connections per download put more load on the server and can trip rate limits or bans
- Requires the server to support HTTP range requests

## Problems with the evidence

- nginx limit_rate is per request, so the measured ratio is the connection count (4), not client efficiency
- The three tools ran at the same time in tmux panes against one server on localhost, with one timed run each
- The 200 MB file is a sparse file of zeros
- No tool versions, hardware or OS are given
- aria2c and axel, the existing multi-connection downloaders, are not compared

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> | small | **2538**  | 10232  | 10231  | | mid   | **12792** | 51254  | 51310  | | large | **51335** | 205279 | 205341 |
>
> — [github.com/rayylee/mwget/blob/33d8f90e6c489b6c19dc47f5fa0cfcc4040da…](https://github.com/rayylee/mwget/blob/33d8f90e6c489b6c19dc47f5fa0cfcc4040da8df/README.md)

> On average, **mwget achieves approximately 4x faster download speeds** (300% improvement⚡) compared to wget and curl across all file sizes.
>
> — [github.com/rayylee/mwget/blob/33d8f90e6c489b6c19dc47f5fa0cfcc4040da…](https://github.com/rayylee/mwget/blob/33d8f90e6c489b6c19dc47f5fa0cfcc4040da8df/README.md)

> often achieving **2x to 10x** 🚀 faster performance compared to single-threaded tools
>
> — [github.com/rayylee/mwget/blob/33d8f90e6c489b6c19dc47f5fa0cfcc4040da…](https://github.com/rayylee/mwget/blob/33d8f90e6c489b6c19dc47f5fa0cfcc4040da8df/README.md)

> root $PWD/.tmp;             autoindex on;             limit_rate 1000k;
>
> — [github.com/rayylee/mwget/blob/33d8f90e6c489b6c19dc47f5fa0cfcc4040da…](https://github.com/rayylee/mwget/blob/33d8f90e6c489b6c19dc47f5fa0cfcc4040da8df/benchmarks/run.sh)

> dd if=/dev/zero of=.tmp/200MB.data bs=1M count=0 seek=200 2>/dev/null
>
> — [github.com/rayylee/mwget/blob/33d8f90e6c489b6c19dc47f5fa0cfcc4040da…](https://github.com/rayylee/mwget/blob/33d8f90e6c489b6c19dc47f5fa0cfcc4040da8df/benchmarks/run.sh)

> # Create tmux session with three vertical panes
>
> — [github.com/rayylee/mwget/blob/33d8f90e6c489b6c19dc47f5fa0cfcc4040da…](https://github.com/rayylee/mwget/blob/33d8f90e6c489b6c19dc47f5fa0cfcc4040da8df/benchmarks/run.sh)

> ["small"]="http://127.0.0.1:8989/10MB.data"
>
> — [github.com/rayylee/mwget/blob/33d8f90e6c489b6c19dc47f5fa0cfcc4040da…](https://github.com/rayylee/mwget/blob/33d8f90e6c489b6c19dc47f5fa0cfcc4040da8df/benchmarks/download.sh)

> self.concurrent.unwrap_or(4)
>
> — [github.com/rayylee/mwget/blob/33d8f90e6c489b6c19dc47f5fa0cfcc4040da…](https://github.com/rayylee/mwget/blob/33d8f90e6c489b6c19dc47f5fa0cfcc4040da8df/src/cli.rs)

> "Concurrent downloads (>1) cannot be used with --continue or --recursive options"
>
> — [github.com/rayylee/mwget/blob/33d8f90e6c489b6c19dc47f5fa0cfcc4040da…](https://github.com/rayylee/mwget/blob/33d8f90e6c489b6c19dc47f5fa0cfcc4040da8df/src/cli.rs)

> The limit is set per a request, and so if a client simultaneously opens two connections, the overall rate will be twice as much as the specified limit.
>
> — [nginx.org/en/docs/http/ngx_http_core_module.html](https://nginx.org/en/docs/http/ngx_http_core_module.html)

</details>
