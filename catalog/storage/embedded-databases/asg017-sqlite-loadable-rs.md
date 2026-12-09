# sqlite-loadable-rs (framework for SQLite loadable extensions)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Embedded databases](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟡 stale

> Rust framework for SQLite loadable extensions that is far faster than Go extensions but 9% to 66% slower than equivalent C extensions in its own benchmarks.

| | |
|---|---|
| **Beats** | The same SQLite extension written in C against the SQLite C API (and in Go with riyaz-ali/sqlite) |
| **Claimed result** | README: a hello-world extension is "about 10-15% slower" than C and "20-30x faster" than Go. benchmarks/README: yo() 1 million calls "~45 milliseconds", "about 40% slower" than C; add() "about 15% slower" than C, "~20x faster" than Go; surround() "about 66% slower" than C; generate_series of 1e6 rows "about 9% slower" than C, Go "520x" slower |
| **Workload** | SQLite scalar functions (static string, integer add, string formatting over a word list) and a generate_series table function, each called about a million times from the sqlite3 CLI |
| **Metric** | time (hyperfine wall clock) |
| **Hardware** | Author's Mac (model not stated) |
| **OS** | macOS |
| **Toolchain** | hyperfine --warmup 10; rustc version not stated |
| **Measured** | 2022-12 |
| **Last commit** | 2025-05-02 |
| **Platforms** | Linux, macOS, Windows (as a loadable .so/.dylib/.dll) |
| **Install** | cargo add sqlite-loadable |
| **Links** | [repository](https://github.com/asg017/sqlite-loadable-rs) · [documentation](https://docs.rs/sqlite-loadable) · [benchmark](https://github.com/asg017/sqlite-loadable-rs/blob/26cb2d88825451d4658c9eb8b61cee36a9577545/benchmarks/README.md) |

## Verdict

The only "faster" claim is against Go extensions built on riyaz-ali/sqlite (about 20x on add(), 520x on generate_series); against the real default, a C extension, Rust is slower in every published benchmark, by 9% to 66%, and the top-level "10-15% slower" summary understates the 40% and 66% gaps on the string-returning functions.

**Why tier C:** First-party hyperfine benchmarks with the C, Go and Rust extensions and scripts in the repository; the machine is only "my Mac", with no SQLite, compiler or rustc versions, measured December 2022.

## Use it when

- You want to write SQLite extensions in Rust to reuse Rust crates (regex, csv) where the extension logic, not call overhead, dominates
- You would otherwise write the extension in Go

## Skip it when

- Per-call overhead matters and the logic is trivial; a C extension is faster
- You already use rusqlite's function and vtab APIs, which this crate cannot reuse

## How it is fast

Extensions call the SQLite C API directly through thin unsafe wrappers, with no cgo-style boundary; the remaining gap to C comes from Rust-side allocations (for example building result strings with format! instead of sqlite3_mprintf or static strings).

## What it costs

- Unsafe-heavy API surface over the SQLite C API
- Alpha versioning (0.0.x) with breaking changes

## Problems with the evidence

- The faster-than claim is only against Go; against C it is slower in all four benchmarks
- The README summary (10-15% slower) is rosier than the detailed results (40% and 66% slower on string functions)
- December 2022 measurements on an unnamed Mac; the author notes the Go slowdown may be a bug in the Go library
- Heavy use of unsafe, untested in multi-threaded SQLite modes per the README

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> a "hello world" extension built with `sqlite-loadable-rs` is about 10-15% slower than one built in C, and several orders of magnitude faster than extensions written in Go with `riyaz-ali/sqlite` (20-30x faster).
>
> — [github.com/asg017/sqlite-loadable-rs/blob/26cb2d88825451d4658c9eb8b…](https://github.com/asg017/sqlite-loadable-rs/blob/26cb2d88825451d4658c9eb8b61cee36a9577545/README.md)

> Calling `yo()` (which is a deterministic scalar function that returns the string "yo") 1 million times takes about ~45 milliseconds on my Mac using `sqlite-loadable-rs`, about 40% slower than the same extension written in C.
>
> — [github.com/asg017/sqlite-loadable-rs/blob/26cb2d88825451d4658c9eb8b…](https://github.com/asg017/sqlite-loadable-rs/blob/26cb2d88825451d4658c9eb8b61cee36a9577545/benchmarks/README.md)

> Here, Rust is about 15% slower at implementing an `add()` function than C, but is ~20x faster than the same thing in Go.
>
> — [github.com/asg017/sqlite-loadable-rs/blob/26cb2d88825451d4658c9eb8b…](https://github.com/asg017/sqlite-loadable-rs/blob/26cb2d88825451d4658c9eb8b61cee36a9577545/benchmarks/README.md)

> `sqlite-loadable-rs` is about 66% slower than the same extension in C
>
> — [github.com/asg017/sqlite-loadable-rs/blob/26cb2d88825451d4658c9eb8b…](https://github.com/asg017/sqlite-loadable-rs/blob/26cb2d88825451d4658c9eb8b61cee36a9577545/benchmarks/README.md)

> Here, we see `sqlite-loadable-rs` perform about 9% slower than the C counterpart, which is pretty good!
>
> — [github.com/asg017/sqlite-loadable-rs/blob/26cb2d88825451d4658c9eb8b…](https://github.com/asg017/sqlite-loadable-rs/blob/26cb2d88825451d4658c9eb8b61cee36a9577545/benchmarks/README.md)

> With lower numbers like `1e4` instead of `1e6` it's only 20-40x slower instead of 520x, so there may be some bugs in the underlying library.
>
> — [github.com/asg017/sqlite-loadable-rs/blob/26cb2d88825451d4658c9eb8b…](https://github.com/asg017/sqlite-loadable-rs/blob/26cb2d88825451d4658c9eb8b61cee36a9577545/benchmarks/README.md)

> hyperfine --warmup 10 --export-json=results-add.json
>
> — [github.com/asg017/sqlite-loadable-rs/blob/26cb2d88825451d4658c9eb8b…](https://github.com/asg017/sqlite-loadable-rs/blob/26cb2d88825451d4658c9eb8b61cee36a9577545/benchmarks/scalar/bench.sh)

</details>
