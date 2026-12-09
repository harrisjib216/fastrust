# addr2line (gimli-rs symbolication library and CLI)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier D** (directional only) · ✅ Holds up · Open source · `Rust` · `Apache-2.0 OR MIT` · 🟢 active

> Rust DWARF symbolizer (library and addr2line-compatible CLI); its own chart shows it 2.6x to 16x faster than binutils addr2line and ahead of llvm-addr2line on four big binaries.

| | |
|---|---|
| **Beats** | GNU binutils addr2line; elfutils eu-addr2line and llvm-addr2line were measured alongside |
| **Claimed result** | Chart only, mean seconds read from the SVG bar heights for gimli addr2line / llvm-addr2line / binutils addr2line / eu-addr2line (derived from page data): clangd-18 about 0.18 / 0.39 / 2.9 / 2.2, libxul.so about 0.10 / 0.48 / 1.15 / 3.2, mold about 0.14 / 0.36 / 1.19 / 0.82, postgres about 0.067 / 0.079 / 0.18 / 1.9, so roughly 16x, 11x, 8.5x and 2.6x faster than binutils and 1.2x to 4.8x faster than llvm-addr2line (derived from page data) |
| **Workload** | Random addresses sampled from each binary's own symbol list (500 for clangd-18 and Firefox's libxul.so, 1000 for mold, 10000 for PostgreSQL 16's postgres) piped to each tool as `-af -e <debug file>`, against the separate debug files from openSUSE's debuginfo packages (360MB, 162MB, 314MB and 38MB) |
| **Metric** | wall time (hyperfine mean, seconds) |
| **OS** | openSUSE Tumbleweed (Docker image) |
| **Toolchain** | cargo build --release --features bin on Rust stable from rustup (version not stated) |
| **Measured** | 2024-08 |
| **Last commit** | 2026-12-06 |
| **Platforms** | Library on any Rust target (no_std core); the CLI reads object files through the object crate (ELF, Mach-O, PE); MSRV 1.88 |
| **Install** | cargo install addr2line --features bin (CLI), or cargo add addr2line (library) |
| **Links** | [repository](https://github.com/gimli-rs/addr2line) · [documentation](https://docs.rs/addr2line) · [benchmark](https://github.com/gimli-rs/addr2line/blob/5f3bb355bb05c96c8e61cb57262c3b7a74d611eb/README.md) |

## Verdict

The project's own hyperfine run on four large debug-info files shows the Rust addr2line fastest on every input: reading the chart, about 16x, 11x, 8.5x and 2.6x faster than binutils addr2line and 1.2x to 4.8x faster than llvm-addr2line. The numbers exist only as bar heights in the README's SVG.

**Why tier D:** First-party and chart-only: the benchmark script, Dockerfile (openSUSE Tumbleweed) and plotting script are public, but the README publishes no figures, only an SVG bar chart from August 2024, and the hardware and rustc version aren't stated.

## Use it when

- You symbolize many addresses against large debug files, in a profiler, crash reporter or backtrace tool
- You want symbolication as a Rust library (it is what std's backtrace support builds on) rather than shelling out to binutils

## Skip it when

- You resolve a handful of addresses once, where startup and file-mapping costs dominate and any tool is fast enough
- Memory is tight: the README says it optimizes for speed over memory by caching

## How it is fast

It parses DWARF lazily and caches what it has parsed (units, line tables, function ranges), trading memory for speed, so a batch of lookups against one file reuses work instead of rescanning debug sections per address.

## What it costs

- Higher memory use from caching parsed DWARF
- The CLI is a separate install behind the bin feature

## Problems with the evidence

- Numbers are only bar heights in an SVG chart generated on 2024-08-06; the values here are read from its coordinates, not published figures
- No hardware or rustc version stated; the tools are whatever openSUSE Tumbleweed shipped at the time
- One-shot batches of 500 to 10000 queries; hyperfine was allowed a single run (--min-runs=1)

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-08</summary>

> The library aims to perform similarly to equivalent existing tools such as `addr2line` from binutils, `eu-addr2line` from elfutils, and `llvm-addr2line` from the llvm project. Current benchmarks show a performance improvement in all cases:
>
> — [github.com/gimli-rs/addr2line/blob/5f3bb355bb05c96c8e61cb57262c3b7a…](https://github.com/gimli-rs/addr2line/blob/5f3bb355bb05c96c8e61cb57262c3b7a74d611eb/README.md)

> `addr2line` optimizes for speed over memory by caching parsed information. The DWARF information is parsed lazily where possible.
>
> — [github.com/gimli-rs/addr2line/blob/5f3bb355bb05c96c8e61cb57262c3b7a…](https://github.com/gimli-rs/addr2line/blob/5f3bb355bb05c96c8e61cb57262c3b7a74d611eb/README.md)

> <dc:date>2024-08-06T07:04:37.806123</dc:date>
>
> — [github.com/gimli-rs/addr2line/blob/5f3bb355bb05c96c8e61cb57262c3b7a…](https://github.com/gimli-rs/addr2line/blob/5f3bb355bb05c96c8e61cb57262c3b7a74d611eb/benchmark-time.svg)

> <!-- Time [s] -->
>
> — [github.com/gimli-rs/addr2line/blob/5f3bb355bb05c96c8e61cb57262c3b7a…](https://github.com/gimli-rs/addr2line/blob/5f3bb355bb05c96c8e61cb57262c3b7a74d611eb/benchmark-time.svg)

> benchmark /usr/lib/debug/usr/lib64/firefox/libxul.so.debug 500 benchmark /usr/lib/debug/usr/bin/clangd-18.debug 500 benchmark /usr/lib/debug/usr/bin/mold.debug 1000 benchmark /usr/lib/debug/usr/lib/postgresql16/bin/postgres.debug 10000
>
> — [github.com/gimli-rs/addr2line/blob/5f3bb355bb05c96c8e61cb57262c3b7a…](https://github.com/gimli-rs/addr2line/blob/5f3bb355bb05c96c8e61cb57262c3b7a74d611eb/scripts/benchmark-addr2line.sh)

> --min-runs=1
>
> — [github.com/gimli-rs/addr2line/blob/5f3bb355bb05c96c8e61cb57262c3b7a…](https://github.com/gimli-rs/addr2line/blob/5f3bb355bb05c96c8e61cb57262c3b7a74d611eb/scripts/benchmark-addr2line.sh)

> "{tool} -af -e $1 < $SYMBOLS_PATH"
>
> — [github.com/gimli-rs/addr2line/blob/5f3bb355bb05c96c8e61cb57262c3b7a…](https://github.com/gimli-rs/addr2line/blob/5f3bb355bb05c96c8e61cb57262c3b7a74d611eb/scripts/benchmark-addr2line.sh)

> FROM opensuse/tumbleweed
>
> — [github.com/gimli-rs/addr2line/blob/5f3bb355bb05c96c8e61cb57262c3b7a…](https://github.com/gimli-rs/addr2line/blob/5f3bb355bb05c96c8e61cb57262c3b7a74d611eb/scripts/docker/Dockerfile-opensuse)

</details>
