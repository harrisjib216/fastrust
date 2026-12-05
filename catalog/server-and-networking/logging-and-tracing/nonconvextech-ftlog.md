# ftlog (asynchronous log backend)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Logging and tracing](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Asynchronous log-crate backend that hands records to a logger thread; its 'few times faster' than env_logger times only the hand-off, and is 1.15-1.43x against a buffered env_logger on EPYC.

| | |
|---|---|
| **Beats** | env_logger 0.9 writing synchronously to a file, with and without a BufWriter (November 2022); in an independent 2025 run, tracing 0.1.41 with tracing-appender 0.2.3's non_blocking file writer |
| **Claimed result** | README: ftlog 'can improve log performance in main/worker thread a few times over'. Apple M1 Pro: ftlog 75 ns (static string) and 106 ns (with i32) vs env_logger to a file 1,674 and 1,681 ns, or 279 and 278 ns with a BufWriter. AMD EPYC 7T83: ftlog 385 and 491 ns vs env_logger 1,142 and 1,179 ns, or 550 and 565 ns with a BufWriter. spdlog-rs benchmark: ftlog 0.2.15 233.98 ns per call to an async file vs 699.95 ns for tracing's non_blocking writer. Ratios: 15.9x to 22x and 2.6x to 3.7x on M1, 2.4x to 3.0x and 1.15x to 1.43x on EPYC, 3.0x against tracing (derived from page data). |
| **Workload** | One info-level call per iteration from a single thread, a static string or a string with one i32 argument, timing only the calling thread. In the README run ftlog formats with a custom format! formatter and writes to std::io::sink (very likely; see caveats); env_logger writes to a file synchronously. In spdlog-rs's run, a fixed message to a file through ftlog's default builder vs tracing-subscriber's fmt subscriber through tracing-appender's non_blocking writer. |
| **Metric** | latency |
| **Hardware** | Apple M1 Pro and AMD EPYC 7T83 (README, both listed at 3.2 GHz); Intel Core i9-10900KF (spdlog-rs run) |
| **OS** | Not stated for the README run; Windows 10 64-bit for the spdlog-rs run |
| **Toolchain** | Rust 1.67.0-nightly, build flags not stated (README); cargo 1.92.0-nightly (2025-09-24), cargo bench (spdlog-rs run) |
| **Measured** | 2023-02 |
| **Last commit** | 2026-08-18 |
| **Platforms** | Any std target; the tsc clock feature is x86/x86_64 Linux only; MSRV 1.75 |
| **Install** | cargo add ftlog (it implements the log crate's Log trait and re-exports its macros) |
| **Links** | [repository](https://github.com/nonconvextech/ftlog) · [documentation](https://docs.rs/ftlog) · [benchmark](https://github.com/nonconvextech/ftlog/blob/468797842e11fe34d99f5cc210d3523cd68113e2/README.md) |

## Verdict

The README table times only the calling thread's hand-off to ftlog's logger thread, measured in February 2023 with output to std::io::sink and a channel that discards messages when full, against env_logger numbers from November 2022 that include writing to a file. Against env_logger with a BufWriter, the gap on the AMD EPYC server is 1.15x to 1.43x. Async against async, spdlog-rs's independent run puts ftlog's calling-thread cost at about a third of tracing-appender's non_blocking writer (234 vs 700 ns), so the advantage is real but smaller than the 15x to 22x the M1 rows suggest.

**Why tier B:** The README numbers are first-party, with CPU and nightly toolchain stated but no published code for the env_logger side. The comparison with tracing comes from spdlog-rs's public benchmark (code, CPU, OS and cargo version stated), which is independent of ftlog's authors but run by the author of a competing logger.

## Use it when

- Latency of the calling thread matters more than when the line reaches disk, as in the trading systems it was built for
- You use the log crate's macros and want an asynchronous file backend with rotation, expiry, per-call rate limits and random drop

## Skip it when

- You cannot lose log lines: by default the 100,000-entry channel discards messages when it is full
- Total logging throughput is the bottleneck: moving the write to another thread does not make the write cheaper
- You are on tracing: ftlog is a log backend and does not record spans

## How it is fast

The log call boxes the record's level, thread name, location and message (borrowing static strings rather than formatting them) and sends it over a crossbeam channel to a dedicated logger thread, which formats the timestamp and line and writes through a BufWriter. Timezone lookup is done once at startup, and the optional tsc feature reads the CPU's time-stamp counter instead of the system clock.

## What it costs

- Lines are written later by another thread, so a crash can lose whatever is still in the channel
- The default bounded channel drops messages under bursts instead of applying backpressure (bounded(size, true) blocks instead)
- One extra thread per process, and memory for up to 100,000 queued records

## Problems with the evidence

- The ftlog and env_logger rows were measured months apart with different harnesses: the env_logger rows are unchanged from the November 2022 README (libtest benches), while the ftlog rows were replaced on 2023-02-05 the same day a custom bench script, examples/string-bench.rs, was added
- That script, whose 'static string' and 'with i32' runs match the table's row names, writes to std::io::sink rather than a file and uses a bounded channel that discards messages when full, and it stops the clock before flushing; env_logger is timed doing the formatting and the file write itself
- The env_logger benchmark code was never committed; env_logger 0.9 was a dev-dependency for one day in November 2022. env_logger is now at 0.11
- With the 2023 script the EPYC ftlog numbers got worse (197 ns in the 2022 table, 385 ns now), shrinking the lead over a buffered env_logger to 1.15x to 1.43x
- The independent comparison with tracing comes from spdlog-rs, a competing logger whose author wrote the ftlog and tracing benchmark code; there ftlog (233.98 ns) and spdlog-rs's own async sink (244.50 ns) are within 5% of each other
- In ftlog 0.1 (the 2022 numbers) the channel was unbounded; since then the default is bounded at 100,000 and drops excess messages, so a benchmark that outruns the logger thread is partly timing dropped calls

## Evidence

<details>
<summary>24 quotes from the sources, checked 2026-12-05</summary>

> `ftlog` can improve log performance in main/worker thread a few times over.
>
> — [github.com/nonconvextech/ftlog/blob/468797842e11fe34d99f5cc210d3523…](https://github.com/nonconvextech/ftlog/blob/468797842e11fe34d99f5cc210d3523cd68113e2/README.md)

> > Rust：1.67.0-nightly
>
> — [github.com/nonconvextech/ftlog/blob/468797842e11fe34d99f5cc210d3523…](https://github.com/nonconvextech/ftlog/blob/468797842e11fe34d99f5cc210d3523cd68113e2/README.md)

> |  message type | Apple M1 Pro, 3.2GHz  | AMD EPYC 7T83, 3.2GHz |
>
> — [github.com/nonconvextech/ftlog/blob/468797842e11fe34d99f5cc210d3523…](https://github.com/nonconvextech/ftlog/blob/468797842e11fe34d99f5cc210d3523cd68113e2/README.md)

> | `ftlog`                                           | static string |   75 ns/iter    | 385 ns/iter    |
>
> — [github.com/nonconvextech/ftlog/blob/468797842e11fe34d99f5cc210d3523…](https://github.com/nonconvextech/ftlog/blob/468797842e11fe34d99f5cc210d3523cd68113e2/README.md)

> | `ftlog`                                           | with i32      |   106 ns/iter   | 491 ns/iter    |
>
> — [github.com/nonconvextech/ftlog/blob/468797842e11fe34d99f5cc210d3523…](https://github.com/nonconvextech/ftlog/blob/468797842e11fe34d99f5cc210d3523cd68113e2/README.md)

> | `env_logger` <br/> output to file                 | static string | 1,674 ns/iter  | 1,142 ns/iter   |
>
> — [github.com/nonconvextech/ftlog/blob/468797842e11fe34d99f5cc210d3523…](https://github.com/nonconvextech/ftlog/blob/468797842e11fe34d99f5cc210d3523cd68113e2/README.md)

> | `env_logger` <br/> output to file                 | with i32      | 1,681 ns/iter   | 1,179 ns/iter   |
>
> — [github.com/nonconvextech/ftlog/blob/468797842e11fe34d99f5cc210d3523…](https://github.com/nonconvextech/ftlog/blob/468797842e11fe34d99f5cc210d3523cd68113e2/README.md)

> | `env_logger` <br/> output to file with `BufWriter`| static string | 279 ns/iter     | 550 ns/iter     |
>
> — [github.com/nonconvextech/ftlog/blob/468797842e11fe34d99f5cc210d3523…](https://github.com/nonconvextech/ftlog/blob/468797842e11fe34d99f5cc210d3523cd68113e2/README.md)

> | `env_logger` <br/> output to file with `BufWriter`| with i32      | 278 ns/iter     | 565 ns/iter     |
>
> — [github.com/nonconvextech/ftlog/blob/468797842e11fe34d99f5cc210d3523…](https://github.com/nonconvextech/ftlog/blob/468797842e11fe34d99f5cc210d3523cd68113e2/README.md)

> | `ftlog`                                           | static string |   89 ns/iter (±22)    | 197 ns/iter (±232)    |
>
> — [github.com/nonconvextech/ftlog/blob/0bc976bde17e255894a6af5030da824…](https://github.com/nonconvextech/ftlog/blob/0bc976bde17e255894a6af5030da82432e0c8d2b/README.md)

> | `env_logger` <br/> output to file with `BufWriter`| static string | 279 ns/iter (±43)     | 550 ns/iter (±96)     |
>
> — [github.com/nonconvextech/ftlog/blob/0bc976bde17e255894a6af5030da824…](https://github.com/nonconvextech/ftlog/blob/0bc976bde17e255894a6af5030da82432e0c8d2b/README.md)

> let (sync_sender, receiver) = unbounded();
>
> — [github.com/nonconvextech/ftlog/blob/0bc976bde17e255894a6af5030da824…](https://github.com/nonconvextech/ftlog/blob/0bc976bde17e255894a6af5030da82432e0c8d2b/src/lib.rs)

> env_logger = "0.9"
>
> — [github.com/nonconvextech/ftlog/blob/1860936c4db1aa0bba977d95c7ebe4f…](https://github.com/nonconvextech/ftlog/blob/1860936c4db1aa0bba977d95c7ebe4f1941dab51/Cargo.toml)

> .root(std::io::sink())
>
> — [github.com/nonconvextech/ftlog/blob/a2bfcf1eb8d5f12a7a6299010032be9…](https://github.com/nonconvextech/ftlog/blob/a2bfcf1eb8d5f12a7a6299010032be95e77c3031/examples/string-bench.rs)

> .bounded(100_000, false)
>
> — [github.com/nonconvextech/ftlog/blob/a2bfcf1eb8d5f12a7a6299010032be9…](https://github.com/nonconvextech/ftlog/blob/a2bfcf1eb8d5f12a7a6299010032be95e77c3031/examples/string-bench.rs)

> let elapsed = now.elapsed();             ftlog::logger().flush();
>
> — [github.com/nonconvextech/ftlog/blob/a2bfcf1eb8d5f12a7a6299010032be9…](https://github.com/nonconvextech/ftlog/blob/a2bfcf1eb8d5f12a7a6299010032be95e77c3031/examples/string-bench.rs)

> run!("static string", {
>
> — [github.com/nonconvextech/ftlog/blob/a2bfcf1eb8d5f12a7a6299010032be9…](https://github.com/nonconvextech/ftlog/blob/a2bfcf1eb8d5f12a7a6299010032be95e77c3031/examples/string-bench.rs)

> /// - bounded channel between worker thread and log thread, with a size limit of 100_000     /// - discard excessive log messages
>
> — [github.com/nonconvextech/ftlog/blob/468797842e11fe34d99f5cc210d3523…](https://github.com/nonconvextech/ftlog/blob/468797842e11fe34d99f5cc210d3523cd68113e2/src/lib.rs)

> `FileAppender` use `BufWriter` internally to improve IO performance.
>
> — [github.com/nonconvextech/ftlog/blob/468797842e11fe34d99f5cc210d3523…](https://github.com/nonconvextech/ftlog/blob/468797842e11fe34d99f5cc210d3523cd68113e2/src/appender/file.rs)

> The following results are generated on `Windows 10 64 bit` and `Intel i9-10900KF CPU @ 3.70GHz` with `cargo 1.92.0-nightly (f2932725b 2025-09-24)`.
>
> — [github.com/SpriteOvO/spdlog-rs/blob/5f31ef533c9405ae50a76ada821d2e3…](https://github.com/SpriteOvO/spdlog-rs/blob/5f31ef533c9405ae50a76ada821d2e3d987d2e4a/spdlog/benches/README.md)

> name = "ftlog" version = "0.2.15" raw = """ test bench_1_file               ...                   unavailable test bench_2_file_async         ... bench:         233.98 ns/iter (+/- 22.20)
>
> — [github.com/SpriteOvO/spdlog-rs/blob/5f31ef533c9405ae50a76ada821d2e3…](https://github.com/SpriteOvO/spdlog-rs/blob/5f31ef533c9405ae50a76ada821d2e3d987d2e4a/spdlog/benches/results/data.toml)

> test bench_2_file_async         ... bench:         699.95 ns/iter (+/- 47.68)
>
> — [github.com/SpriteOvO/spdlog-rs/blob/5f31ef533c9405ae50a76ada821d2e3…](https://github.com/SpriteOvO/spdlog-rs/blob/5f31ef533c9405ae50a76ada821d2e3d987d2e4a/spdlog/benches/results/data.toml)

> test bench_2_file_async         ... bench:         244.50 ns/iter (+/- 11.37)
>
> — [github.com/SpriteOvO/spdlog-rs/blob/5f31ef533c9405ae50a76ada821d2e3…](https://github.com/SpriteOvO/spdlog-rs/blob/5f31ef533c9405ae50a76ada821d2e3d987d2e4a/spdlog/benches/results/data.toml)

> let _guard = ftlog::builder()         .root(FileAppender::builder().path(path).build())
>
> — [github.com/SpriteOvO/spdlog-rs/blob/5f31ef533c9405ae50a76ada821d2e3…](https://github.com/SpriteOvO/spdlog-rs/blob/5f31ef533c9405ae50a76ada821d2e3d987d2e4a/spdlog/benches/ftlog/1-file-async.rs)

</details>
