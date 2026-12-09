# memx (memchr/memmem and friends)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [String and byte search](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Pure-Rust memchr/memmem/memcmp family with SSE2/AVX2; 10x faster than str::find on many short haystacks, but measured against memchr 2.5 in 2023.

| | |
|---|---|
| **Beats** | str::find and iter().position (std), with the memchr crate 2.5 and glibc/musl memchr/memmem alongside |
| **Claimed result** | i5-4570, glibc, English text: memmem 0.798 µs vs 8.445 µs (str::find), 9.127 µs (memchr crate) and 2.173 µs (libc); memchr 4.451 µs vs 11.419 µs (iter().position), 4.767 µs (memchr crate) and 4.849 µs (libc). |
| **Workload** | Criterion: search each of 21 short lines (alternating 367- and 1,233-byte English paragraphs, or Japanese text) for the byte 'r' or for the phrase 'just before we went into the very simple problem', counting all matches, with caches flushed before each benchmark. |
| **Metric** | time per pass |
| **Hardware** | Intel Core i5-4570 (also Core 2 Quad Q6600 tables) |
| **OS** | Linux (glibc and musl targets) |
| **Toolchain** | rustc 1.69.0; bench profile opt-level 3, codegen-units 1, LTO |
| **Measured** | 2023-05 |
| **Last commit** | 2026-06-03 |
| **Platforms** | All Rust targets (no_std); SSE2/AVX2 paths on x86 and x86-64; MSRV 1.65 |
| **Install** | cargo add memx |
| **Links** | [repository](https://github.com/aki-akaguma/memx) · [documentation](https://docs.rs/memx) · [benchmark](https://github.com/aki-akaguma/memx/blob/3307839dd1d51de38329b6a484fafd3c44613c87/docs/README.memmem.md) |

## Verdict

On the author's i5-4570 run, memx's memmem found a 48-byte phrase in 0.798 µs against 8.445 µs for str::find and 9.127 µs for memchr::memmem::find, and its memchr took 4.451 µs against 11.419 µs for iter().position. The workload is 21 short lines (367 and 1,233 bytes) searched one call per line, which mostly measures per-call setup: memchr::memmem::find builds a searcher on every call. The memchr crate's single-byte search was within 7% (4.767 µs), and the run predates memchr 2.6's rewritten substring search.

**Why tier A:** Public criterion harness in the repository (xbench) with LTO and one codegen unit, rustc 1.69.0 and the CPU stated; first-party.

## Use it when

- Many substring searches over short buffers where building a searcher per call would dominate
- You want libc-style mem* functions (memrchr, memnechr, double/triple-byte variants) in pure Rust and no_std

## Skip it when

- You search the same needle repeatedly: build a memchr::memmem::Finder once instead of calling find per line, which this benchmark never does
- Long haystacks: the benchmark covers only short lines
- Non-x86 targets, where only the portable path runs

## How it is fast

Each function scans 16 or 32 bytes per step with SSE2 or AVX2 compares, picked at runtime through a function pointer. memmem runs that single-byte scan for the needle's first (or last) byte and confirms each hit with a SIMD memeq, with no searcher to build, so a call on a short haystack has almost no setup cost.

## What it costs

- memmem is a candidate-byte scan plus verify, with no Two-Way or similar fallback, so a needle whose first byte is common in the haystack degrades toward haystack length times needle length
- Fewer architectures get SIMD than with the memchr crate, which also has NEON and wasm paths

## Problems with the evidence

- Results are from May 2023 with memchr 2.5; memchr 2.6 (August 2023) rewrote its substring search, and the harness now pins memchr 2.8 without republished numbers
- The comparison calls memchr::memmem::find per line, paying searcher construction each time, rather than reusing a Finder
- Single tiny workload (21 lines) chosen by the author

## Evidence

<details>
<summary>17 quotes from the sources, checked 2026-12-08</summary>

> - compile by rustc 1.69.0 (84c898d65 2023-04-16)
>
> — [github.com/aki-akaguma/memx/blob/3307839dd1d51de38329b6a484fafd3c44…](https://github.com/aki-akaguma/memx/blob/3307839dd1d51de38329b6a484fafd3c44613c87/docs/README.memmem.md)

> 0. x86_64-unknown-linux- @i5-4570:
>
> — [github.com/aki-akaguma/memx/blob/3307839dd1d51de38329b6a484fafd3c44…](https://github.com/aki-akaguma/memx/blob/3307839dd1d51de38329b6a484fafd3c44613c87/docs/README.memmem.md)

> | std_memmem              |    8.445 µs |    7.395 µs |    8.519 µs |    7.522 µs |
>
> — [github.com/aki-akaguma/memx/blob/3307839dd1d51de38329b6a484fafd3c44…](https://github.com/aki-akaguma/memx/blob/3307839dd1d51de38329b6a484fafd3c44613c87/docs/README.memmem.md)

> | libc_memmem             |    2.173 µs |    3.828 µs |    3.948 µs |    7.010 µs |
>
> — [github.com/aki-akaguma/memx/blob/3307839dd1d51de38329b6a484fafd3c44…](https://github.com/aki-akaguma/memx/blob/3307839dd1d51de38329b6a484fafd3c44613c87/docs/README.memmem.md)

> | memchr_memmem           |    9.127 µs |    8.645 µs |    9.178 µs |    8.726 µs |
>
> — [github.com/aki-akaguma/memx/blob/3307839dd1d51de38329b6a484fafd3c44…](https://github.com/aki-akaguma/memx/blob/3307839dd1d51de38329b6a484fafd3c44613c87/docs/README.memmem.md)

> | memx_memmem             |    0.798 µs |    1.230 µs |    0.794 µs |    1.197 µs |
>
> — [github.com/aki-akaguma/memx/blob/3307839dd1d51de38329b6a484fafd3c44…](https://github.com/aki-akaguma/memx/blob/3307839dd1d51de38329b6a484fafd3c44613c87/docs/README.memmem.md)

> | std_memchr              |   11.419 µs |   19.754 µs |   10.772 µs |   19.372 µs |
>
> — [github.com/aki-akaguma/memx/blob/3307839dd1d51de38329b6a484fafd3c44…](https://github.com/aki-akaguma/memx/blob/3307839dd1d51de38329b6a484fafd3c44613c87/docs/README.memchr.md)

> | libc_memchr             |    4.849 µs |    5.764 µs |    8.757 µs |   10.205 µs |
>
> — [github.com/aki-akaguma/memx/blob/3307839dd1d51de38329b6a484fafd3c44…](https://github.com/aki-akaguma/memx/blob/3307839dd1d51de38329b6a484fafd3c44613c87/docs/README.memchr.md)

> | memchr_memchr           |    4.767 µs |    5.547 µs |    4.689 µs |    5.417 µs |
>
> — [github.com/aki-akaguma/memx/blob/3307839dd1d51de38329b6a484fafd3c44…](https://github.com/aki-akaguma/memx/blob/3307839dd1d51de38329b6a484fafd3c44613c87/docs/README.memchr.md)

> | memx_memchr             |    4.451 µs |    5.402 µs |    4.426 µs |    5.322 µs |
>
> — [github.com/aki-akaguma/memx/blob/3307839dd1d51de38329b6a484fafd3c44…](https://github.com/aki-akaguma/memx/blob/3307839dd1d51de38329b6a484fafd3c44613c87/docs/README.memchr.md)

> pub fn std_memmem_impl(haystack: &str, needle: &str) -> Option<usize> {     haystack.find(needle) }
>
> — [github.com/aki-akaguma/memx/blob/3307839dd1d51de38329b6a484fafd3c44…](https://github.com/aki-akaguma/memx/blob/3307839dd1d51de38329b6a484fafd3c44613c87/xbench/benches/bench-memmem.rs)

> memchr::memmem::find(haystack, needle)
>
> — [github.com/aki-akaguma/memx/blob/3307839dd1d51de38329b6a484fafd3c44…](https://github.com/aki-akaguma/memx/blob/3307839dd1d51de38329b6a484fafd3c44613c87/xbench/benches/bench-memmem.rs)

> buf.iter().position(|&x| x == by1)
>
> — [github.com/aki-akaguma/memx/blob/3307839dd1d51de38329b6a484fafd3c44…](https://github.com/aki-akaguma/memx/blob/3307839dd1d51de38329b6a484fafd3c44613c87/xbench/benches/bench-memchr.rs)

> let s = r#"just before we went into the very simple problem"#;
>
> — [github.com/aki-akaguma/memx/blob/3307839dd1d51de38329b6a484fafd3c44…](https://github.com/aki-akaguma/memx/blob/3307839dd1d51de38329b6a484fafd3c44613c87/xbench/benches/create_data.rs)

> memchr = "2.5"
>
> — [github.com/aki-akaguma/memx/blob/2664a66ff4123c7c217702c8c23ac7a56d…](https://github.com/aki-akaguma/memx/blob/2664a66ff4123c7c217702c8c23ac7a56d5f9fe7/xbench/Cargo.toml)

> memchr = "2.8"
>
> — [github.com/aki-akaguma/memx/blob/3307839dd1d51de38329b6a484fafd3c44…](https://github.com/aki-akaguma/memx/blob/3307839dd1d51de38329b6a484fafd3c44613c87/xbench/Cargo.toml)

> [profile.bench] opt-level = 3 codegen-units = 1 lto = true
>
> — [github.com/aki-akaguma/memx/blob/3307839dd1d51de38329b6a484fafd3c44…](https://github.com/aki-akaguma/memx/blob/3307839dd1d51de38329b6a484fafd3c44613c87/Cargo.toml)

</details>
