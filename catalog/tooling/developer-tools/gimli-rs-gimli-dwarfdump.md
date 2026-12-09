# gimli dwarfdump (example DWARF dumper)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> The dwarfdump example in the gimli DWARF crate; printed libxul.so's 25GiB of .debug_info in 26s on eight threads in 2018, against about three minutes for readelf and objdump.

| | |
|---|---|
| **Beats** | GNU binutils readelf and objdump printing .debug_info (readelf --debug-dump=info / objdump --dwarf=info) |
| **Claimed result** | Dumping .debug_info of Firefox's libxul.so (25GiB of text) to /dev/null: 26s with eight worker threads, 30s with four, 47s with two and 77s with one, down from 506s before the changes; objdump and readelf take about three minutes. That is roughly 7x faster than readelf with eight threads and 2.3x with one thread (derived from page data) |
| **Workload** | Pretty-printing the main .debug_info section of Firefox's libxul.so (about 25GiB of output) to /dev/null |
| **Metric** | wall-clock time (s) |
| **Hardware** | Quad-core, eight-hardware-thread Intel Skylake laptop |
| **OS** | Linux |
| **Measured** | 2018-03 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Any platform Rust and the object crate support (ELF, Mach-O, PE, Wasm inputs) |
| **Install** | Not published as a binary: clone gimli and cargo run --release --bin dwarfdump -- -i <file> from crates/examples |
| **Links** | [repository](https://github.com/gimli-rs/gimli) · [documentation](https://docs.rs/gimli) · [benchmark](https://robert.ocallahan.org/2018/03/speeding-up-dwarfdump-with-rust.html) |

## Verdict

The 2018 post measured 26s with eight worker threads (77s single-threaded) on Firefox's libxul.so against 'about three minutes' for readelf and objdump, so the direction is credible, but the baseline is a rounded figure, the author notes dwarfdump prints more data than readelf, so the outputs differ, and nothing has been re-measured against current binutils or llvm-dwarfdump since.

**Why tier C:** First-party write-up by the contributor who made the changes; the code is public, but the hardware is described only as a quad-core Skylake laptop, with no rustc version, no binutils version and a rounded baseline.

## Use it when

- You need to dump the DWARF of very large binaries (browser or game-engine libraries) and readelf or objdump are the bottleneck
- You have several cores free: most of the gain over readelf comes from formatting compilation units in parallel

## Skip it when

- You need readelf's or llvm-dwarfdump's exact output format for scripts or diffs: gimli's dwarfdump prints its own format and more data than readelf
- You want a packaged tool: it is an example binary in the gimli repository, not a published crate or distro package

## How it is fast

Output is buffered per compilation unit into a Vec<u8> instead of println! per line, indentation is written as slices of a static string of spaces instead of padded format!, and compilation units are formatted on a fixed pool of worker threads in round-robin order, with each unit's buffer written to stdout in order.

## What it costs

- Uses up to 16 worker threads (capped at the CPU count) and holds one output buffer per worker, each of which can be tens of megabytes
- Output format differs from readelf, objdump and llvm-dwarfdump

## Problems with the evidence

- Measured in March 2018 on one machine; binutils, llvm-dwarfdump and gimli have all changed since
- The readelf/objdump baseline is given only as 'about three minutes', and the outputs are not equivalent (the author notes dwarfdump dumps more data than readelf)
- The 506s starting point is gimli's own dwarfdump before the changes, not a default tool

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> For Firefox's libxul.so, dwarfdump's pretty-printed output of just the main .debug_info is 25GiB. The standard objdump and readelf tools take about three minutes to print it to /dev/null.
>
> — [robert.ocallahan.org/2018/03/speeding-up-dwarfdump-with-rust.html](https://robert.ocallahan.org/2018/03/speeding-up-dwarfdump-with-rust.html)

> Initially it took about eight minutes to dump libxul, although the comparison is unfair because dwarfdump dumps more data than readelf.
>
> — [robert.ocallahan.org/2018/03/speeding-up-dwarfdump-with-rust.html](https://robert.ocallahan.org/2018/03/speeding-up-dwarfdump-with-rust.html)

> I reduced the dump time from 506s to 26s by fixing some simple issues
>
> — [robert.ocallahan.org/2018/03/speeding-up-dwarfdump-with-rust.html](https://robert.ocallahan.org/2018/03/speeding-up-dwarfdump-with-rust.html)

> With eight worker threads (for my quad-core, eight-hardware-threads Skylake laptop) this reduced the run time to 26s.
>
> — [robert.ocallahan.org/2018/03/speeding-up-dwarfdump-with-rust.html](https://robert.ocallahan.org/2018/03/speeding-up-dwarfdump-with-rust.html)

> Even with a single worker thread, run time dropped to 77s
>
> — [robert.ocallahan.org/2018/03/speeding-up-dwarfdump-with-rust.html](https://robert.ocallahan.org/2018/03/speeding-up-dwarfdump-with-rust.html)

> Two threads give 47s, and four threads give 30s.
>
> — [robert.ocallahan.org/2018/03/speeding-up-dwarfdump-with-rust.html](https://robert.ocallahan.org/2018/03/speeding-up-dwarfdump-with-rust.html)

> parallel_output(w, 16, units, process_unit)
>
> — [github.com/gimli-rs/gimli/blob/f9cd7cbe00846557ff361d73c9b378a50554…](https://github.com/gimli-rs/gimli/blob/f9cd7cbe00846557ff361d73c9b378a505544536/crates/examples/src/bin/dwarfdump.rs)

> A `dwarfdump` clone
>
> — [github.com/gimli-rs/gimli/blob/f9cd7cbe00846557ff361d73c9b378a50554…](https://github.com/gimli-rs/gimli/blob/f9cd7cbe00846557ff361d73c9b378a505544536/README.md)

</details>
