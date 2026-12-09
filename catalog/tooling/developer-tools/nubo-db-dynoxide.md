# Dynoxide (DynamoDB emulator on SQLite)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> A DynamoDB emulator in Rust on SQLite that starts in milliseconds instead of seconds and runs test suites several times faster than the JVM-based DynamoDB Local.

| | |
|---|---|
| **Beats** | DynamoDB Local (AWS's JVM emulator in Docker), the usual local stand-in for DynamoDB in tests and CI; LocalStack, Floci and MiniStack for startup and memory only |
| **Claimed result** | GitHub Actions (4-core AMD EPYC 9V74): cold start 0.4 ms embedded and 2.2 ms HTTP vs 1,564 ms for DynamoDB Local; p50 per operation CreateTable 0.64 vs 19.8 ms (31x), GetItem 0.24 vs 0.64 ms (2.7x), PutItem 0.29 vs 0.66 ms (2.3x), Scan 72.5 vs 232.8 ms (3.2x); total workload 2.3 s vs 8.5 s (3.7x); 50-test suite 702 ms embedded / 626 ms HTTP vs 1,853 ms sequential (2.6x / 3.0x) and 330 ms vs 1,429 ms 4x parallel (4.3x); idle RSS ~8.2 MB vs ~135 MB. Mac Studio: total workload 1.3 s vs 10.0 s (7.5x) |
| **Workload** | The same DynamoDB API workload driven through the AWS SDK against each emulator (CreateTable, item reads and writes, queries, scans, batches, transactions), a simulated CI run of 50 integration tests sequentially and 4-way parallel, cold start to first ListTables, and idle resident memory. |
| **Metric** | startup time, p50 latency per operation, wall-clock time and memory |
| **Hardware** | GitHub Actions ubuntu-latest, 4-core AMD EPYC 9V74, 16 GB RAM; also a Mac Studio (Apple M-series) |
| **OS** | Ubuntu (GitHub Actions); macOS |
| **Toolchain** | cargo run --release / cargo bench (criterion); rust-version 1.89; exact rustc not stated |
| **Measured** | 2026-11 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux, macOS and Windows binaries, container images, npm and PyPI packages, an embeddable Rust library (including iOS) and a WebAssembly build |
| **Install** | Homebrew, cargo install, npm, PyPI, the container image, or the release binaries; cargo add dynoxide-rs for embedded use |
| **Links** | [repository](https://github.com/nubo-db/dynoxide) · [documentation](https://docs.rs/dynoxide-rs) · [benchmark](https://github.com/nubo-db/dynoxide/blob/5a6bdc13be65092ee5724bb69b16dcb7667ccefe/benchmarks/README.md) |

## Verdict

On the project's GitHub Actions runner the HTTP server starts in about 2 ms against 1,564 ms for DynamoDB Local, single operations are 2.2-31x faster at p50, a 50-test suite runs 2.6-4.3x faster and idle memory is about 8 MB against 135 MB; most of the end-to-end gain is JVM start-up, which the authors note disappears once DynamoDB Local is warm (~2 ms).

**Why tier A:** First-party, but the harness (criterion benches, startup, workload and CI-suite drivers) is in benchmarks/, the CI numbers name the runner CPU and commit, the emulator image digests are listed, and the Apple Silicon and CI results are published side by side.

## Use it when

- CI pipelines that start DynamoDB Local per job or per test and wait on JVM start-up
- Rust test suites that can use the embedded mode for an isolated in-memory database per test
- Local development or coding agents that need a DynamoDB endpoint with little memory

## Skip it when

- You need behaviour that only the real service has (IAM, multi-shard streams, capacity throttling); test against AWS for those
- A long-lived, already warm DynamoDB Local is fine for you: once the JVM is warm the per-operation gap shrinks to 2-5x on CI

## How it is fast

A native binary with no JVM to start or warm up, an axum HTTP front end, and an in-process embedded API (Database::memory()) that skips HTTP and serialisation entirely, so each test can get its own fresh in-memory database instead of sharing one slow-starting container.

## What it costs

- An emulator, not DynamoDB: streams expose a single shard and some paging parameters are accepted but ignored
- Backed by SQLite, so very large tables are not its target

## Problems with the evidence

- Most of the end-to-end difference is JVM cold start; DynamoDB Local's warm start is about 2 ms by the authors' own measurement
- Ratios differ by machine: total workload 7.5x on Apple Silicon but 3.7x on the CI runner
- Compatibility is measured by the authors' own 526-test conformance suite against real DynamoDB

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-08</summary>

> Results from `ubuntu-latest` (<!-- prose:ci_runner_hardware -->4-core AMD EPYC 9V74, 16GB RAM<!-- /bench -->).
>
> — [github.com/nubo-db/dynoxide/blob/5a6bdc13be65092ee5724bb69b16dcb766…](https://github.com/nubo-db/dynoxide/blob/5a6bdc13be65092ee5724bb69b16dcb7667ccefe/benchmarks/README.md)

> | Dynoxide Embedded | <!-- bench:ci_startup_embedded_mean -->0.4ms<!-- /bench --> |
>
> — [github.com/nubo-db/dynoxide/blob/5a6bdc13be65092ee5724bb69b16dcb766…](https://github.com/nubo-db/dynoxide/blob/5a6bdc13be65092ee5724bb69b16dcb7667ccefe/benchmarks/README.md)

> | Dynoxide HTTP | <!-- bench:ci_startup_http_mean -->2.2ms<!-- /bench --> |
>
> — [github.com/nubo-db/dynoxide/blob/5a6bdc13be65092ee5724bb69b16dcb766…](https://github.com/nubo-db/dynoxide/blob/5a6bdc13be65092ee5724bb69b16dcb7667ccefe/benchmarks/README.md)

> | DynamoDB Local | <!-- bench:ci_startup_ddb_local_mean -->1,564ms<!-- /bench --> |
>
> — [github.com/nubo-db/dynoxide/blob/5a6bdc13be65092ee5724bb69b16dcb766…](https://github.com/nubo-db/dynoxide/blob/5a6bdc13be65092ee5724bb69b16dcb7667ccefe/benchmarks/README.md)

> DynamoDB Local warm start (after JVM JIT): ~2ms. The cold start cost is what CI pipelines actually pay.
>
> — [github.com/nubo-db/dynoxide/blob/5a6bdc13be65092ee5724bb69b16dcb766…](https://github.com/nubo-db/dynoxide/blob/5a6bdc13be65092ee5724bb69b16dcb7667ccefe/benchmarks/README.md)

> | CreateTable | <!-- bench:ci_op_CreateTable_http -->0.64ms<!-- /bench --> | <!-- bench:ci_op_CreateTable_ddb -->19.8ms<!-- /bench --> | <!-- bench:ci_op_CreateTable_ratio -->**31x**<!-- /bench --> | | GetItem | <!-- bench:ci_op_GetItem_http -->0.24ms<!-- /bench --> | <!-- bench:ci_op_GetItem_ddb -->0.64ms<!-- /bench --> | <!-- bench:ci_op_GetItem_ratio -->**2.7x**<!-- /bench --> | | PutItem | <!-…
>
> — [github.com/nubo-db/dynoxide/blob/5a6bdc13be65092ee5724bb69b16dcb766…](https://github.com/nubo-db/dynoxide/blob/5a6bdc13be65092ee5724bb69b16dcb7667ccefe/benchmarks/README.md)

> | Scan (full table) | <!-- bench:ci_op_Scan_http -->72.5ms<!-- /bench --> | <!-- bench:ci_op_Scan_ddb -->232.8ms<!-- /bench --> | <!-- bench:ci_op_Scan_ratio -->**3.2x**<!-- /bench --> |
>
> — [github.com/nubo-db/dynoxide/blob/5a6bdc13be65092ee5724bb69b16dcb766…](https://github.com/nubo-db/dynoxide/blob/5a6bdc13be65092ee5724bb69b16dcb7667ccefe/benchmarks/README.md)

> | **Total workload** | <!-- bench:ci_workload_http -->**2.3s**<!-- /bench --> | <!-- bench:ci_workload_ddb -->**8.5s**<!-- /bench --> | <!-- bench:ci_workload_ratio -->**3.7x**<!-- /bench --> |
>
> — [github.com/nubo-db/dynoxide/blob/5a6bdc13be65092ee5724bb69b16dcb766…](https://github.com/nubo-db/dynoxide/blob/5a6bdc13be65092ee5724bb69b16dcb7667ccefe/benchmarks/README.md)

> | **Total workload** | <!-- bench:local_workload_http -->**1.3s**<!-- /bench --> | <!-- bench:local_workload_ddb -->**10.0s**<!-- /bench --> | <!-- bench:local_workload_ratio -->**7.5x**<!-- /bench --> |
>
> — [github.com/nubo-db/dynoxide/blob/5a6bdc13be65092ee5724bb69b16dcb766…](https://github.com/nubo-db/dynoxide/blob/5a6bdc13be65092ee5724bb69b16dcb7667ccefe/benchmarks/README.md)

> | Dynoxide Embedded (sequential) | <!-- bench:ci_suite_embedded_seq -->702ms<!-- /bench --> | <!-- bench:ci_suite_embedded_seq_ratio -->**2.6x**<!-- /bench --> | | Dynoxide Embedded (4x parallel) | <!-- bench:ci_suite_embedded_par -->330ms<!-- /bench --> | <!-- bench:ci_suite_embedded_par_ratio -->**4.3x**<!-- /bench --> | | Dynoxide HTTP (sequential) | <!-- bench:ci_suite_http_seq -->626ms<!-- /b…
>
> — [github.com/nubo-db/dynoxide/blob/5a6bdc13be65092ee5724bb69b16dcb766…](https://github.com/nubo-db/dynoxide/blob/5a6bdc13be65092ee5724bb69b16dcb7667ccefe/benchmarks/README.md)

> ### CI Pipeline Simulation (50 integration tests)
>
> — [github.com/nubo-db/dynoxide/blob/5a6bdc13be65092ee5724bb69b16dcb766…](https://github.com/nubo-db/dynoxide/blob/5a6bdc13be65092ee5724bb69b16dcb7667ccefe/benchmarks/README.md)

> | DynamoDB Local (sequential) | <!-- bench:ci_suite_ddb_seq -->1,853ms<!-- /bench --> | - | | DynamoDB Local (4x parallel) | <!-- bench:ci_suite_ddb_par -->1,429ms<!-- /bench --> | - |
>
> — [github.com/nubo-db/dynoxide/blob/5a6bdc13be65092ee5724bb69b16dcb766…](https://github.com/nubo-db/dynoxide/blob/5a6bdc13be65092ee5724bb69b16dcb7667ccefe/benchmarks/README.md)

> | Idle memory (RSS) | <!-- bench:ci_memory_embedded_idle -->~8.2 MB<!-- /bench --> | <!-- bench:ci_memory_http_idle -->~8 MB<!-- /bench --> | <!-- bench:ci_memory_ddb_local_idle -->~135 MB<!-- /bench --> |
>
> — [github.com/nubo-db/dynoxide/blob/5a6bdc13be65092ee5724bb69b16dcb766…](https://github.com/nubo-db/dynoxide/blob/5a6bdc13be65092ee5724bb69b16dcb7667ccefe/README.md)

> Measured on a Mac Studio between March and November 2026, before 1.9.0. The CI figures below are from 1.9.0.
>
> — [github.com/nubo-db/dynoxide/blob/5a6bdc13be65092ee5724bb69b16dcb766…](https://github.com/nubo-db/dynoxide/blob/5a6bdc13be65092ee5724bb69b16dcb7667ccefe/README.md)

</details>
