# TrailBase (application server on SQLite)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Database servers and SQL caches](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `OSL-3.0` · 🟢 active

> A single-file Firebase-style backend on SQLite and axum whose own benchmarks insert records 11x faster than PocketBase and 40x faster than Supabase.

| | |
|---|---|
| **Beats** | PocketBase v0.25.0 (Go, SQLite) and Supabase (PostgreSQL behind PostgREST); Payload CMS and in-process SQLite with drizzle also measured |
| **Claimed result** | 100k inserts into a chat-room table: 170 times faster than Payload, almost 40 times faster than Supabase, and 11 times faster than PocketBase. Median read and insert latency about 5x lower with the Dart clients; read p50 24x lower with C# and 65x with Rust; insert p50 8x lower with C# and 52x with Rust. |
| **Workload** | Insert 100k messages into a mock chat-room schema through each system's client library over loopback, and measure read and insert latency distributions with Dart, JS, C# and Rust clients. |
| **Metric** | total time and latency (p50) |
| **Hardware** | AMD Ryzen 7 7840U laptop (8 cores, 16 threads) |
| **Toolchain** | PocketBase built with Go 1.23.5, mattn/go-sqlite3 and GOAMD64=v4 |
| **Measured** | 2025 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux, macOS and Windows; single executable or Docker image |
| **Install** | Release binaries or the trailbase/trailbase Docker image |
| **Links** | [repository](https://github.com/trailbaseio/trailbase) · [documentation](https://trailbase.io) · [benchmark](https://trailbase.io/reference/benchmarks/) |

## Verdict

TrailBase's own page has it inserting 100k records about 11x faster than PocketBase and almost 40x faster than Supabase, with p50 latencies 5x to 65x lower than PocketBase depending on the client. The insert ratios are from a run against TrailBase v0.9 and older competitor versions, the page notes the clients were the bottleneck, and the absolute numbers are only in charts.

**Why tier D:** First-party, with the benchmark code public in trailbase-benchmark and the laptop CPU named, but every absolute figure is in a chart; the text gives only rounded ratios, and the runs mix TrailBase v0.35.1 client numbers with a stale v0.9 for the rest.

## Use it when

- Small and medium apps that want auth, record APIs and realtime on one machine with low latency
- Replacing PocketBase where request latency or throughput matters

## Skip it when

- Workloads that need PostgreSQL features, multiple writers across machines, or Supabase's managed ecosystem

## How it is fast

One Rust process (axum on Tokio) talks to an in-process SQLite with WAL, so a request is an HTTP parse, an authorization lookup and a local SQLite statement, with no separate database server, connection pool or REST gateway between them.

## What it costs

- SQLite's single-writer model and single-node deployment
- OSL-3.0 copyleft licence

## Problems with the evidence

- All numbers are from the TrailBase authors, shown mostly as charts
- The comparison mixes versions: TrailBase client numbers updated to v0.35.1, other clients tested against a stale v0.9
- The page notes TrailBase's latencies were bottlenecked by the client runtimes
- The Supabase set-up skipped row-level access checks

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-08</summary>

> TrailBase can insert 100k records 170 times faster than Payload
>
> — [trailbase.io/reference/benchmarks/](https://trailbase.io/reference/benchmarks/)

> almost 40 times faster than Supabase
>
> — [trailbase.io/reference/benchmarks/](https://trailbase.io/reference/benchmarks/)

> comfortably 11 times faster than PocketBase
>
> — [trailbase.io/reference/benchmarks/](https://trailbase.io/reference/benchmarks/)

> Comparing the Dart clients, both median read and insert latencies were about 5x lower for TrailBase.
>
> — [trailbase.io/reference/benchmarks/](https://trailbase.io/reference/benchmarks/)

> TrailBase’s read latencies (p50) were 24x lower for C# compared to PocketBase and 65x for Rust. Insertion latencies (p50) were 8x lower for C# and 52x for Rust.
>
> — [trailbase.io/reference/benchmarks/](https://trailbase.io/reference/benchmarks/)

> the benchmark ran on a machine with 8 physical cores and 16 threads: 7840U
>
> — [trailbase.io/reference/benchmarks/](https://trailbase.io/reference/benchmarks/)

> The other clients are tested against a stale v0.9.
>
> — [trailbase.io/reference/benchmarks/](https://trailbase.io/reference/benchmarks/)

> Curiously, TrailBase is fast enough that we’re being bottlenecked by the client runtime.
>
> — [trailbase.io/reference/benchmarks/](https://trailbase.io/reference/benchmarks/)

> we built v0.25.0 with the latest go compiler (v1.23.5 at the time of writing), the mattn/go-sqlite3 driver
>
> — [trailbase.io/reference/benchmarks/](https://trailbase.io/reference/benchmarks/)

</details>
