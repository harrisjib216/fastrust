# dmoj (unsynchronized print!/println! for online judges)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Buffered stdout and console output](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `AGPL-3.0` · 🔴 abandoned

> Drop-in print!/println! macros for online judges claiming about 10x faster output by buffering stdout without locks.

| | |
|---|---|
| **Beats** | std's print!/println! (stdout locked on every call and line-buffered) |
| **Claimed result** | print! and println! about 10 times faster than the std macros (no measurements published). |
| **Workload** | Printing many lines to stdout from a single-threaded competitive-programming solution |
| **Metric** | output time |
| **Measured** | 2016-09 |
| **Last commit** | 2016-11-07 |
| **Platforms** | Targets with libc (it registers an atexit flush) |
| **Install** | cargo add dmoj |
| **Links** | [repository](https://github.com/DMOJ/dmoj-rust) · [documentation](https://docs.rs/dmoj) · [benchmark](https://github.com/DMOJ/dmoj-rust/blob/634b65a95e36f0ee1a88dbc99f71df693c03ef0a/README.md) |

## Verdict

The README says its print!/println! are about 10 times faster than std's, with no benchmark. The gain comes from writing into one global BufWriter flushed at exit, without locking or flushing per line, which plain std code gets by locking stdout once and wrapping it in a BufWriter; the crate gives up thread safety for it, is AGPL-licensed and has been untouched since 2016.

**Why tier D:** One first-party sentence; no benchmark, workload or numbers beyond the factor.

## Use it when

- A single-threaded online-judge solution that prints a lot through print!/println! and you want buffering without rewriting the output calls

## Skip it when

- Any program you can edit: let mut out = BufWriter::new(stdout().lock()) with writeln! gets the same buffering safely
- Output from more than one thread: the macros sacrifice thread safety

## How it is fast

The macros write into a single global BufWriter<Stdout> behind a not-thread-safe wrapper and flush it only at process exit, so each call skips std's stdout lock and its LineWriter flush on every newline.

## What it costs

- Not thread-safe; output appears only when the buffer fills, on flush!, or at exit

## Problems with the evidence

- No benchmark behind the 10x figure
- AGPL-3.0 licence

## Evidence

<details>
<summary>3 quotes from the sources, checked 2026-12-09</summary>

> These versions are about 10 times faster and fully API compatible, but sacrifice thread safety.
>
> — [github.com/DMOJ/dmoj-rust/blob/634b65a95e36f0ee1a88dbc99f71df693c03…](https://github.com/DMOJ/dmoj-rust/blob/634b65a95e36f0ee1a88dbc99f71df693c03ef0a/README.md)

> NotThreadSafe::new(BufWriter::new(io::stdout()))
>
> — [github.com/DMOJ/dmoj-rust/blob/634b65a95e36f0ee1a88dbc99f71df693c03…](https://github.com/DMOJ/dmoj-rust/blob/634b65a95e36f0ee1a88dbc99f71df693c03ef0a/src/io/stdout.rs)

> libc::atexit(flush_stdout_at_exit);
>
> — [github.com/DMOJ/dmoj-rust/blob/634b65a95e36f0ee1a88dbc99f71df693c03…](https://github.com/DMOJ/dmoj-rust/blob/634b65a95e36f0ee1a88dbc99f71df693c03ef0a/src/io/stdout.rs)

</details>
