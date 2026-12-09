# fastlogging-rs (multi-language logging core)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Logging and tracing](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust, with bindings for Python, C, C++, Go, Java and C#` · `MIT OR Apache-2.0` · 🟢 active

> Rust logging core with Python, Java, Go and C bindings; about 8-12x faster than Python logging to files per its README, not the 147-207x of its launch post.

| | |
|---|---|
| **Beats** | Python's standard-library logging module (and Apache log4j 1.x for the Java binding) |
| **Claimed result** | README: 12,500 messages to a real file, best of 5, Python stdlib logging ~0.19–0.24 s vs pyfastlogging ~0.022–0.028 s; rotating file ~0.25 s vs ~0.022 s, 'the ~8–12× gap'. log4j 1.532 s vs jfastlogging 0.148 s. Launch post: file 'up to 147× faster', rotating 'up to 207× faster', 'up to 9× faster' than Log4j |
| **Workload** | Log 12,500 messages (500 iterations of 25, cycling five levels) from one producer thread to a plain or rotating file (1 MiB, 8 backups), Python binding against the stdlib logging module; Java binding against log4j with long messages at INFO |
| **Metric** | total time to log the batch (s) |
| **Hardware** | AMD Ryzen 5 (model not stated) |
| **OS** | Ubuntu 26.04 |
| **Toolchain** | Release build (rustc version not stated); Python 3.13 |
| **Measured** | 2026-09 |
| **Last commit** | 2026-12-01 |
| **Platforms** | Linux, macOS and Windows |
| **Install** | cargo add fastlogging (pip install pyfastlogging) |
| **Links** | [repository](https://github.com/brmmm3/fastlogging-rs) · [documentation](https://docs.rs/fastlogging) · [benchmark](https://github.com/brmmm3/fastlogging-rs/blob/3442896d93a85dcdf88cda18ad19649bddb1d21f/README.md) |

## Verdict

The launch post says writing to a file is 'up to 147×' and rotating files 'up to 207×' faster than Python's logging, but the project's own README, from data committed in the repository, puts the gap at about 8-12x (0.19-0.24 s vs 0.022-0.028 s for 12,500 messages) and calls that the meaningful signal. The Java comparison (1.532 s vs 0.148 s) is against log4j 1.x rather than log4j2.

**Why tier C:** First-party. Raw benchmark JSON and scripts are committed and the CPU family and OS are named, but not the exact CPU or rustc version, and the launch post's larger multipliers have no matching published data.

## Use it when

- Python or JVM services that log heavily to files and where logging time shows up in profiles

## Skip it when

- You need a guarantee that every record is on disk when the call returns: writes are asynchronous
- Rust code already on tracing or log, which have their own non-blocking writers

## How it is fast

A log call does one integer level comparison and pushes the message onto a channel; a background thread drains it and hands records to per-writer threads, so formatting and file I/O happen off the caller's thread, while Python's logging formats and writes synchronously under a lock.

## What it costs

- Messages queued at a crash can be lost unless shut down cleanly
- A native extension per language instead of a pure-Python or pure-Java library

## Problems with the evidence

- The launch post's 147x and 207x figures do not appear in the README's committed data, which shows ~8-12x
- Stdlib timings varied about ±30% run to run
- The Java comparison uses log4j 1.x; log4j2 data is committed but not summarised
- Asynchronous logging can be timed before records reach the file

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-08</summary>

> **Test conditions.** Linux, Ryzen 5, Ubuntu 26.04, Python 3.13, release build. 12,500 messages per measurement (500 iterations × 25 messages, cycling all five levels), single producer thread, written to a real file; the rotating variant rotates at 1 MiB keeping 8 backups. Best of 5 runs
>
> — [github.com/brmmm3/fastlogging-rs/blob/3442896d93a85dcdf88cda18ad196…](https://github.com/brmmm3/fastlogging-rs/blob/3442896d93a85dcdf88cda18ad19649bddb1d21f/README.md)

> | Plain file | ~0.19–0.24 s | ~0.022–0.028 s | | Rotating file (1 MiB, 8 backups) | ~0.25 s | ~0.022 s |
>
> — [github.com/brmmm3/fastlogging-rs/blob/3442896d93a85dcdf88cda18ad196…](https://github.com/brmmm3/fastlogging-rs/blob/3442896d93a85dcdf88cda18ad19649bddb1d21f/README.md)

> The `pyfastlogging` timings were stable across repeated runs; the stdlib timings varied by roughly ±30 % run to run, so treat the ~8–12× gap as the meaningful signal rather than the exact decimals.
>
> — [github.com/brmmm3/fastlogging-rs/blob/3442896d93a85dcdf88cda18ad196…](https://github.com/brmmm3/fastlogging-rs/blob/3442896d93a85dcdf88cda18ad19649bddb1d21f/README.md)

> exceptions, `INFO`, plain file: **log4j 1.532 s vs jfastlogging 0.148 s**.
>
> — [github.com/brmmm3/fastlogging-rs/blob/3442896d93a85dcdf88cda18ad196…](https://github.com/brmmm3/fastlogging-rs/blob/3442896d93a85dcdf88cda18ad19649bddb1d21f/README.md)

> Writing to a file is up to 147× faster Rotating file logging is up to 207× faster Even compared to Apache Log4j, fastlogging-rs is up to 9× faster
>
> — [dev.to/martin_bammer_6838a4d3b65/fastlogging-rs-high-performance-lo…](https://dev.to/martin_bammer_6838a4d3b65/fastlogging-rs-high-performance-logging-for-many-different-programming-languages-772)

</details>
