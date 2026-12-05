# StringZilla (Rust bindings, substring search)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [String and byte search](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `C (SIMD kernels) with Rust bindings` · `Apache-2.0` · 🟢 active

> SIMD string library in C with Rust bindings; reverse search is 3.5x-4.9x faster than memchr, but forward search beats memmem only on AVX-512 x86.

| | |
|---|---|
| **Beats** | memchr 2.8.3's memmem (find, Finder, rfind, FinderRev), the fastest Rust alternative in each row; the rows labelled std::str::find call bstr's ByteSlice::find on a byte slice, which is memmem underneath, so std's own str::find was not measured |
| **Claimed result** | Xeon6 Granite Rapids: find 12.1 vs 8.68 GB/s on short-word needles (1.39×) and 17.8 vs 15.5 GB/s on long-line needles (1.15×); rfind 11.0 vs 2.31 GB/s (4.75×) and 14.2 vs 3.72 GB/s (3.81×). Graviton4: find 9.32 vs 11.2 GB/s (0.83×) and 13.4 vs 19.3 GB/s (0.69×), StringZilla slower; rfind 9.10 vs 2.59 GB/s (3.52×) and 14.8 vs 3.45 GB/s (4.30×). Apple M5 Pro: find 17.5 vs 21.9 GB/s (0.80×) and 22.1 vs 48.4 GB/s (0.46×), StringZilla slower; rfind 17.3 vs 4.34 GB/s (3.99×) and 31.0 vs 6.38 GB/s (4.85×) |
| **Workload** | Count every occurrence of 16 needles, sampled evenly from the dataset's whitespace-delimited words (short words) or its lines (long lines), across the whole haystack, forward with find and backward with rfind; the default dataset is the multilingual XL-Sum CSV. Single-core throughput in haystack bytes scanned per second. |
| **Metric** | throughput |
| **Hardware** | Intel Xeon6 Granite Rapids; AWS Graviton4; Apple M5 Pro (single core) |
| **Toolchain** | Rust 1.100 (rust-toolchain.toml), RUSTFLAGS="-C target-cpu=native", cargo bench with the release profile; stringzilla 6.0.0-rc.1 from a git revision, memchr 2.8.3 |
| **Measured** | 2026-11-27 |
| **Last commit** | 2026-12-01 |
| **Platforms** | x86_64 (up to AVX-512) and Arm (NEON, SVE) with kernels picked at runtime, plus RISC-V, PowerPC, LoongArch and wasm backends; serial SWAR fallback elsewhere |
| **Install** | cargo add stringzilla (needs CMake and a C compiler; the measured 6.0 release candidate also needs Rust 1.100) |
| **Links** | [repository](https://github.com/ashvardanian/StringZilla) · [documentation](https://docs.rs/stringzilla) · [benchmark](https://github.com/ashvardanian/StringWars/blob/7d933f224d99e936d098d92a992f908a505bd348/find/README.md) |

## Verdict

Forward search beats memmem only on the AVX-512 Xeon6 (1.15x to 1.39x); on Graviton4 and Apple M5 Pro StringZilla's find is slower, at 0.46x to 0.83x of memmem. Reverse search is the real win: rfind runs 3.5x to 4.9x faster than memmem's FinderRev on all three CPUs, because memchr's reverse searcher is not vectorized.

**Why tier A:** Public benchmark code (StringWars find/bench.rs) with a pinned toolchain, the target-cpu=native flag, the CPUs and the measurement date stated. First-party: StringWars is maintained by StringZilla's author.

## Use it when

- You search backward (rfind, rsplit, last-occurrence parsing), where it is 3.5x to 4.9x faster than memchr on x86 and Arm
- You run on AVX-512 x86 servers and forward substring search is hot
- You also want its other kernels (byte-set search, hashing, sorting, edit distances) from one dependency

## Skip it when

- You only search forward on Arm (Graviton, Apple Silicon): memchr::memmem was faster in every forward row there
- You cannot build C with CMake in your toolchain, or need a pure-Rust dependency
- You need the measured version from crates.io: the benchmark used 6.0.0-rc.1 from git, while the latest release is 5.3.2

## How it is fast

Hand-written SIMD kernels in C for each ISA, chosen at runtime from the CPU's capabilities. For exact search they compare several bytes picked from different offsets of the needle at once, which keeps false candidates rare, fall back to SWAR on 64-bit words without SIMD, and use Boyer-Moore-Horspool with the Raita heuristic for long needles. The reverse search gets the same vectorized treatment as the forward one, which is where it pulls away from memchr.

## What it costs

- A C library built by CMake from build.rs, so cross-compiling and wasm need a matching C toolchain
- All calls cross an FFI boundary into unsafe C
- Global sz_* symbols: Cargo refuses two copies of the crate in one dependency graph (links = "stringzilla")

## Problems with the evidence

- First-party: StringWars is written by StringZilla's author to compare it against Rust and Python alternatives
- The rows labelled std::str::find call bstr's ByteSlice::find on a &[u8] haystack (bstr is imported in find/bench.rs), so std's own str::find, which the memchr record shows is several times slower than memmem, was never measured
- Every table is built with -C target-cpu=native; the Xeon6 run uses AVX-512, which most deployed x86 binaries do not enable at compile time (StringZilla dispatches at runtime, memchr's AVX2 path does too)
- Benchmarked stringzilla 6.0.0-rc.1 from a pinned git revision; crates.io's latest release is 5.3.2 (2026-10-25)
- OS not stated; one run per CPU, single core, on one dataset
- StringZilla's own README headline (3x faster than LibC on Arm servers, 9x on Apple Silicon) is for the C kernel and Python binding against strstr and std::string::find, not for Rust

## Evidence

<details>
<summary>29 quotes from the sources, checked 2026-12-05</summary>

> Every table reports single-core throughput in bytes per second, for queries over whitespace-delimited words (_short words_) and newline-delimited lines (_long lines_).
>
> — [github.com/ashvardanian/StringWars/blob/7d933f224d99e936d098d92a992…](https://github.com/ashvardanian/StringWars/blob/7d933f224d99e936d098d92a992f908a505bd348/find/README.md)

> ## Intel Xeon6 Granite Rapids
>
> — [github.com/ashvardanian/StringWars/blob/7d933f224d99e936d098d92a992…](https://github.com/ashvardanian/StringWars/blob/7d933f224d99e936d098d92a992f908a505bd348/find/README.md)

> | `stringzilla::find`, short words         | 12.1 GB/s |   1.39× | `memmem::Finder`     | 8.68 GB/s |
>
> — [github.com/ashvardanian/StringWars/blob/7d933f224d99e936d098d92a992…](https://github.com/ashvardanian/StringWars/blob/7d933f224d99e936d098d92a992f908a505bd348/find/README.md)

> | `stringzilla::find`, long lines          | 17.8 GB/s |   1.15× | `memmem::find`       | 15.5 GB/s |
>
> — [github.com/ashvardanian/StringWars/blob/7d933f224d99e936d098d92a992…](https://github.com/ashvardanian/StringWars/blob/7d933f224d99e936d098d92a992f908a505bd348/find/README.md)

> | `stringzilla::rfind`, short words        | 11.0 GB/s |   4.75× | `memmem::FinderRev`  | 2.31 GB/s |
>
> — [github.com/ashvardanian/StringWars/blob/7d933f224d99e936d098d92a992…](https://github.com/ashvardanian/StringWars/blob/7d933f224d99e936d098d92a992f908a505bd348/find/README.md)

> | `stringzilla::rfind`, long lines         | 14.2 GB/s |   3.81× | `memmem::rfind`      | 3.72 GB/s |
>
> — [github.com/ashvardanian/StringWars/blob/7d933f224d99e936d098d92a992…](https://github.com/ashvardanian/StringWars/blob/7d933f224d99e936d098d92a992f908a505bd348/find/README.md)

> ## AWS Graviton4
>
> — [github.com/ashvardanian/StringWars/blob/7d933f224d99e936d098d92a992…](https://github.com/ashvardanian/StringWars/blob/7d933f224d99e936d098d92a992f908a505bd348/find/README.md)

> | `stringzilla::find`, short words         | 9.32 GB/s |   0.83× | `memmem::Finder`     | 11.2 GB/s |
>
> — [github.com/ashvardanian/StringWars/blob/7d933f224d99e936d098d92a992…](https://github.com/ashvardanian/StringWars/blob/7d933f224d99e936d098d92a992f908a505bd348/find/README.md)

> | `stringzilla::find`, long lines          | 13.4 GB/s |   0.69× | `std::str::find`     | 19.3 GB/s |
>
> — [github.com/ashvardanian/StringWars/blob/7d933f224d99e936d098d92a992…](https://github.com/ashvardanian/StringWars/blob/7d933f224d99e936d098d92a992f908a505bd348/find/README.md)

> | `stringzilla::rfind`, short words        | 9.10 GB/s |   3.52× | `memmem::FinderRev`  | 2.59 GB/s |
>
> — [github.com/ashvardanian/StringWars/blob/7d933f224d99e936d098d92a992…](https://github.com/ashvardanian/StringWars/blob/7d933f224d99e936d098d92a992f908a505bd348/find/README.md)

> | `stringzilla::rfind`, long lines         | 14.8 GB/s |   4.30× | `memmem::FinderRev`  | 3.45 GB/s |
>
> — [github.com/ashvardanian/StringWars/blob/7d933f224d99e936d098d92a992…](https://github.com/ashvardanian/StringWars/blob/7d933f224d99e936d098d92a992f908a505bd348/find/README.md)

> ## Apple M5 Pro CPU
>
> — [github.com/ashvardanian/StringWars/blob/7d933f224d99e936d098d92a992…](https://github.com/ashvardanian/StringWars/blob/7d933f224d99e936d098d92a992f908a505bd348/find/README.md)

> | `stringzilla::find`, short words         | 17.5 GB/s |   0.80× | `memmem::Finder`     | 21.9 GB/s |
>
> — [github.com/ashvardanian/StringWars/blob/7d933f224d99e936d098d92a992…](https://github.com/ashvardanian/StringWars/blob/7d933f224d99e936d098d92a992f908a505bd348/find/README.md)

> | `stringzilla::find`, long lines          | 22.1 GB/s |   0.46× | `memmem::Finder`     | 48.4 GB/s |
>
> — [github.com/ashvardanian/StringWars/blob/7d933f224d99e936d098d92a992…](https://github.com/ashvardanian/StringWars/blob/7d933f224d99e936d098d92a992f908a505bd348/find/README.md)

> | `stringzilla::rfind`, short words        | 17.3 GB/s |   3.99× | `memmem::FinderRev`  | 4.34 GB/s |
>
> — [github.com/ashvardanian/StringWars/blob/7d933f224d99e936d098d92a992…](https://github.com/ashvardanian/StringWars/blob/7d933f224d99e936d098d92a992f908a505bd348/find/README.md)

> | `stringzilla::rfind`, long lines         | 31.0 GB/s |   4.85× | `memmem::FinderRev`  | 6.38 GB/s |
>
> — [github.com/ashvardanian/StringWars/blob/7d933f224d99e936d098d92a992…](https://github.com/ashvardanian/StringWars/blob/7d933f224d99e936d098d92a992f908a505bd348/find/README.md)

> > Measured November 27, 2026.
>
> — [github.com/ashvardanian/StringWars/blob/7d933f224d99e936d098d92a992…](https://github.com/ashvardanian/StringWars/blob/7d933f224d99e936d098d92a992f908a505bd348/find/README.md)

> > The folder tables cover several CPUs and GPUs, using Rust with `-C target-cpu=native` optimization flag.
>
> — [github.com/ashvardanian/StringWars/blob/7d933f224d99e936d098d92a992…](https://github.com/ashvardanian/StringWars/blob/7d933f224d99e936d098d92a992f908a505bd348/README.md)

> channel = "1.100"
>
> — [github.com/ashvardanian/StringWars/blob/7d933f224d99e936d098d92a992…](https://github.com/ashvardanian/StringWars/blob/7d933f224d99e936d098d92a992f908a505bd348/rust-toolchain.toml)

> stringzilla = { version = "6.0.0-rc.1", git = "https://github.com/ashvardanian/StringZilla", rev = "ebe1f4e0620efcb851942102bbd6ed41f5976c79", default-features = false }
>
> — [github.com/ashvardanian/StringWars/blob/7d933f224d99e936d098d92a992…](https://github.com/ashvardanian/StringWars/blob/7d933f224d99e936d098d92a992f908a505bd348/Cargo.toml)

> name = "memchr" version = "2.8.3"
>
> — [github.com/ashvardanian/StringWars/blob/7d933f224d99e936d098d92a992…](https://github.com/ashvardanian/StringWars/blob/7d933f224d99e936d098d92a992f908a505bd348/Cargo.lock)

> use bstr::ByteSlice;
>
> — [github.com/ashvardanian/StringWars/blob/7d933f224d99e936d098d92a992…](https://github.com/ashvardanian/StringWars/blob/7d933f224d99e936d098d92a992f908a505bd348/find/bench.rs)

> fn bench_substring_forward(settings: &Settings, haystack: &[u8], sample: &[&[u8]]) {
>
> — [github.com/ashvardanian/StringWars/blob/7d933f224d99e936d098d92a992…](https://github.com/ashvardanian/StringWars/blob/7d933f224d99e936d098d92a992f908a505bd348/find/bench.rs)

> while let Some(found) = haystack[position..].find(needle) {
>
> — [github.com/ashvardanian/StringWars/blob/7d933f224d99e936d098d92a992…](https://github.com/ashvardanian/StringWars/blob/7d933f224d99e936d098d92a992f908a505bd348/find/bench.rs)

> const NEEDLES_PER_PASS: usize = 16;
>
> — [github.com/ashvardanian/StringWars/blob/7d933f224d99e936d098d92a992…](https://github.com/ashvardanian/StringWars/blob/7d933f224d99e936d098d92a992f908a505bd348/find/bench.rs)

> find = { dataset = "data/xlsum/xlsum.csv", tokens = "words" }
>
> — [github.com/ashvardanian/StringWars/blob/7d933f224d99e936d098d92a992…](https://github.com/ashvardanian/StringWars/blob/7d933f224d99e936d098d92a992f908a505bd348/stringwars.toml)

> - It can be __3x faster than LibC__ doing substring search on Arm servers, and __9x on Apple Silicon__, where the system `strstr` is weaker.
>
> — [github.com/ashvardanian/StringZilla/blob/a6f4b593b6e1fe67e3a39d4d81…](https://github.com/ashvardanian/StringZilla/blob/a6f4b593b6e1fe67e3a39d4d81e7f5baa3872908/README.md)

> - Boyer-Moore-Horspool (BMH) algorithm with Raita heuristic variation for longer needles.
>
> — [github.com/ashvardanian/StringZilla/blob/a6f4b593b6e1fe67e3a39d4d81…](https://github.com/ashvardanian/StringZilla/blob/a6f4b593b6e1fe67e3a39d4d81e7f5baa3872908/README.md)

> version = "6.0.0-rc.1"
>
> — [github.com/ashvardanian/StringZilla/blob/a6f4b593b6e1fe67e3a39d4d81…](https://github.com/ashvardanian/StringZilla/blob/a6f4b593b6e1fe67e3a39d4d81e7f5baa3872908/Cargo.toml)

</details>
