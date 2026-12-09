# fasthex (parallel SIMD hex dumper, against xxd and hexdump)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Multi-threaded AVX2 hex dumper that dumped 16 MiB 24x faster than xxd and 260x faster than hexdump -C to /dev/null; its 196x headline on 5 GiB is hard to square with its own small-file rate.

| | |
|---|---|
| **Beats** | xxd (from Vim) and util-linux hexdump -C, the usual command-line hex dumpers, with hexyl and HastyHex alongside |
| **Claimed result** | 16 MiB canonical, mean wall time: fasthex 0.3.8 3.6 ± 0.0 ms; HastyHex 21.1 ms (5.9×); xxd 86.3 ms (24.0×); hexyl 131.7 ms (36.6×); hexdump 934.4 ms (259.6×). 16 MiB plain hex: 4.5 ms vs xxd 57.2 ms (12.7×). 5 GiB random canonical: 0.138 ± 0.003 s vs xxd 26.938 s (195.6×), HastyHex 7.252 s (52.7×) |
| **Workload** | Canonical (offset, hex bytes, ASCII column) and plain hex dumps of random files of 16 MiB and 5 GiB, already in the page cache, written to /dev/null |
| **Metric** | mean wall time (hyperfine; 2 runs for 5 GiB, 3 or 10 for 16 MiB) |
| **Toolchain** | nightly Rust, release profile with fat LTO and one codegen unit |
| **Last commit** | 2026-12-03 |
| **Platforms** | Linux (splice/vmsplice and madvise paths); other Unix targets fall back to plain writes |
| **Install** | cargo install fasthex (or paru -S fasthex on Arch) |
| **Links** | [repository](https://github.com/CallMeAlphabet/fasthex) · [documentation](https://crates.io/crates/fasthex) · [benchmark](https://github.com/CallMeAlphabet/fasthex/blob/429d682042c71e5fbe0d4790c925ba9b50d5f416/README.md) |

## Verdict

The README's hyperfine runs have fasthex 0.3.8 dumping 16 MiB in 3.6 ms against xxd's 86.3 ms (24.0x) and hexdump's 934.4 ms, all to /dev/null. The headline 5 GiB result, 0.138 s against xxd's 26.938 s (195.6x), works out to about 39 GB/s of input and nearly five times that in formatted output, about eight times the per-byte rate of its own 16 MiB run (derived from page data); it was timed over 2 runs and we could not reconcile or reproduce it. fasthex is multi-threaded and the baselines are single-threaded, so the per-core gain is unmeasured.

**Why tier C:** First-party hyperfine commands are given, but the README states no hardware, OS or compiler version, the large-file runs are 2 repetitions, and all output goes to /dev/null.

## Use it when

- Dumping very large binaries to files or pipes where xxd or hexdump take seconds to minutes
- Scripts that hex-encode data in bulk (plain hex mode)

## Skip it when

- Interactive viewing of small files, where any dumper is instant and hexyl's colours help
- You need byte-exact xxd or hexdump output formats for existing tooling; check the options first

## How it is fast

Files are memory-mapped and formatted in parallel with Rayon in 64 MiB chunks, 32 bytes (two rows) per AVX2 step with SSE and scalar fallbacks; a writer thread drains finished chunks while the next is formatted, and on Linux output to files and pipes goes through vmsplice/splice instead of copying writes. xxd and hexdump format byte by byte with printf-style code on one thread.

## What it costs

- Uses all cores for a task usually done on one
- Builds on nightly Rust

## Problems with the evidence

- No hardware, OS or compiler version in the README
- The 5 GiB figure implies formatting at a rate we could not reconcile with the 16 MiB result (about 4.6 GB/s of input, derived from page data)
- Multi-threaded against single-threaded tools, writing to /dev/null
- Measured on 0.3.8; the current release is 0.4.x

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> | **fasthex 0.3.8** | **0.138 ± 0.003 s** | **—** | | HastyHex | 7.252 ± 0.779 s | 52.7× | | xxd | 26.938 ± 0.280 s | 195.6× |
>
> — [github.com/CallMeAlphabet/fasthex/blob/429d682042c71e5fbe0d4790c925…](https://github.com/CallMeAlphabet/fasthex/blob/429d682042c71e5fbe0d4790c925ba9b50d5f416/README.md)

> | **fasthex 0.3.8** | **3.6 ± 0.0 ms** | **—** | | HastyHex | 21.1 ± 0.1 ms | 5.9× | | hexyl | 131.7 ± 0.7 ms | 36.6× | | xxd | 86.3 ± 1.2 ms | 24.0× | | hexdump | 934.4 ± 6.7 ms | 259.6× |
>
> — [github.com/CallMeAlphabet/fasthex/blob/429d682042c71e5fbe0d4790c925…](https://github.com/CallMeAlphabet/fasthex/blob/429d682042c71e5fbe0d4790c925ba9b50d5f416/README.md)

> | **fasthex 0.3.8** | **4.5 ± 0.5 ms** | **—** | | xxd | 57.2 ± 0.6 ms | 12.7× |
>
> — [github.com/CallMeAlphabet/fasthex/blob/429d682042c71e5fbe0d4790c925…](https://github.com/CallMeAlphabet/fasthex/blob/429d682042c71e5fbe0d4790c925ba9b50d5f416/README.md)

> hyperfine --shell=default --warmup 0 --runs 2 \   --prepare 'cat "$HOME/benchmark-inputs/random-5GiB.bin" > /dev/null' \   './target/release/fasthex "$HOME/benchmark-inputs/random-5GiB.bin" > /dev/null'
>
> — [github.com/CallMeAlphabet/fasthex/blob/429d682042c71e5fbe0d4790c925…](https://github.com/CallMeAlphabet/fasthex/blob/429d682042c71e5fbe0d4790c925ba9b50d5f416/README.md)

> 1. mmap path: output formatted in parallel with rayon in 64 MiB chunks.   2. AVX2 path: processes 32 bytes (2 rows) per SIMD call; falls back to      SSE4.1/SSSE3 (16 bytes / 1 row) or scalar.
>
> — [github.com/CallMeAlphabet/fasthex/blob/429d682042c71e5fbe0d4790c925…](https://github.com/CallMeAlphabet/fasthex/blob/429d682042c71e5fbe0d4790c925ba9b50d5f416/README.md)

> channel = "nightly"
>
> — [github.com/CallMeAlphabet/fasthex/blob/429d682042c71e5fbe0d4790c925…](https://github.com/CallMeAlphabet/fasthex/blob/429d682042c71e5fbe0d4790c925ba9b50d5f416/rust-toolchain.toml)

</details>
