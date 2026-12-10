# bzip2 0.6 (libbz2-rs-sys Rust backend)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Zstandard, LZ4, Snappy and Brotli](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> bzip2 crate 0.6 swapped C libbzip2 for a Rust port: 10-15% fewer cycles to compress, 4-10% fewer to decompress.

| | |
|---|---|
| **Beats** | The C libbzip2 that the bzip2 crate linked through bzip2-sys before 0.6.0 |
| **Claimed result** | Compression: -14.87% CPU cycles (sample3.ref), -14.30% (silesia-small.tar level 1), - 9.66% (level 9); decompression: - 4.48% to -10.00% CPU cycles across six files. |
| **Workload** | Compress sample3.ref and silesia-small.tar at levels 1 and 9; decompress six .bz2 files from 2.5M to 2.3G cycles of work. |
| **Metric** | CPU cycles |
| **Measured** | 2025-06-17 |
| **Adoption** | 174 stars |
| **Last commit** | 2026-01-13 |
| **Platforms** | Any Rust target, including wasm32 and Windows without a C toolchain |
| **Install** | cargo add bzip2 (0.6.0 or later uses the Rust backend by default) |
| **Links** | [repository](https://github.com/trifectatechfoundation/bzip2-rs) · [documentation](https://docs.rs/bzip2) · [benchmark](https://trifectatech.org/blog/bzip2-crate-switches-from-c-to-rust/) |

## Verdict

The Rust port needs 9.66% to 14.87% fewer CPU cycles to compress and 4.48% to 10.00% fewer to decompress across the published inputs. Since bzip2 0.6.0 it is the crate's default, so upgrading gets the gain.

**Why tier B:** Beyond Trifecta's own cycle counts, an independent wall-clock benchmark (bzip2-turbo-rs README, November 2026, public criterion code, CPU stated) compares bzip2 0.6 with bzip2 0.5's C libbzip2 on Silesia files.

## Use it when

- You already depend on bzip2 (often indirectly through zip or tar crates): upgrading to 0.6 gets the speedup
- You need bzip2 on wasm or cross-compiled targets where building C is a problem

## Skip it when

- You need byte-identical behavior with a system libbzip2 shared library for some external reason

## How it is fast

libbz2-rs-sys started as a c2rust translation of libbzip2 and was then cleaned up and tuned with the lessons from zlib-rs. The post does not break down which changes produced the gain.

## What it costs

- Contains unsafe code to mirror the C interface; tested under Miri and audited by Radically Open Security
- libbz2-rs-sys is distributed under the bzip2-1.0.6 license, while the bzip2 crate is MIT OR Apache-2.0

## Problems with the evidence

- Cycle counts, not wall time; the post does not name the machine and notes noisier decompression results on its macOS benchmark machine
- First-party numbers with no CPU named
- An independent wall-clock run in the bzip2-turbo-rs README (criterion, one core of an AWS c8a.large, AMD EPYC 9R45 Zen 5, November 2026, four Silesia files) compared bzip2 0.6 (libbz2-rs-sys) with bzip2 0.5 (C libbzip2) directly: 21.6 vs 19.9 MiB/s at level 1, 21.2 vs 19.6 at level 9 and 44.3 vs 40.9 MiB/s decoding, about 8% faster in each case (derived from page data), with identical compressed sizes.

## Evidence

<details>
<summary>18 quotes from the sources, checked 2026-12-09</summary>

> which uses our rust implementation of the bzip2 algorithm
>
> — [trifectatech.org/blog/bzip2-crate-switches-from-c-to-rust/](https://trifectatech.org/blog/bzip2-crate-switches-from-c-to-rust/)

> Our rust implementation generally outperforms the C implementation, though there are a couple of cases where we only match C performance.
>
> — [trifectatech.org/blog/bzip2-crate-switches-from-c-to-rust/](https://trifectatech.org/blog/bzip2-crate-switches-from-c-to-rust/)

> sample3.ref (level 1)
>
> — [trifectatech.org/blog/bzip2-crate-switches-from-c-to-rust/](https://trifectatech.org/blog/bzip2-crate-switches-from-c-to-rust/)

> silesia-small.tar (level 1)
>
> — [trifectatech.org/blog/bzip2-crate-switches-from-c-to-rust/](https://trifectatech.org/blog/bzip2-crate-switches-from-c-to-rust/)

> silesia-small.tar (level 9)
>
> — [trifectatech.org/blog/bzip2-crate-switches-from-c-to-rust/](https://trifectatech.org/blog/bzip2-crate-switches-from-c-to-rust/)

> -14.87%
>
> — [trifectatech.org/blog/bzip2-crate-switches-from-c-to-rust/](https://trifectatech.org/blog/bzip2-crate-switches-from-c-to-rust/)

> -14.30%
>
> — [trifectatech.org/blog/bzip2-crate-switches-from-c-to-rust/](https://trifectatech.org/blog/bzip2-crate-switches-from-c-to-rust/)

> - 9.66%
>
> — [trifectatech.org/blog/bzip2-crate-switches-from-c-to-rust/](https://trifectatech.org/blog/bzip2-crate-switches-from-c-to-rust/)

> - 4.48%
>
> — [trifectatech.org/blog/bzip2-crate-switches-from-c-to-rust/](https://trifectatech.org/blog/bzip2-crate-switches-from-c-to-rust/)

> -10.00%
>
> — [trifectatech.org/blog/bzip2-crate-switches-from-c-to-rust/](https://trifectatech.org/blog/bzip2-crate-switches-from-c-to-rust/)

> `cargo bench` ([criterion.rs](https://github.com/bheisler/criterion.rs)), one core of an AWS `c8a.large` (AMD EPYC 9R45, Zen 5), on `dickens`, `ooffice`, `xml` and `x-ray` from the [Silesia corpus](https://sun.aei.polsl.pl/~sdeor/index.php?page=silesia) (30 MB).
>
> — [tee-git.com/hacer-bark/bzip2-turbo/raw/commit/62940aac34f24211a930b…](https://tee-git.com/hacer-bark/bzip2-turbo/raw/commit/62940aac34f24211a930b4e9fc30e9fe416dd3dd/README.md)

> | Library | Lang | `unsafe` | Level 1 | Level 9 | Decode |
>
> — [tee-git.com/hacer-bark/bzip2-turbo/raw/commit/62940aac34f24211a930b…](https://tee-git.com/hacer-bark/bzip2-turbo/raw/commit/62940aac34f24211a930b4e9fc30e9fe416dd3dd/README.md)

> | [libbzip2](https://sourceware.org/bzip2/) | C | — | 19.9 (**37.14%**) | 19.6 (33.67%) | 40.9 |
>
> — [tee-git.com/hacer-bark/bzip2-turbo/raw/commit/62940aac34f24211a930b…](https://tee-git.com/hacer-bark/bzip2-turbo/raw/commit/62940aac34f24211a930b4e9fc30e9fe416dd3dd/README.md)

> | [libbz2-rs-sys](https://crates.io/crates/libbz2-rs-sys) | Rust | yes | 21.6 (**37.14%**) | 21.2 (33.67%) | 44.3 |
>
> — [tee-git.com/hacer-bark/bzip2-turbo/raw/commit/62940aac34f24211a930b…](https://tee-git.com/hacer-bark/bzip2-turbo/raw/commit/62940aac34f24211a930b4e9fc30e9fe416dd3dd/README.md)

> # libbz2-rs-sys, the Rust port of libbzip2.
>
> — [tee-git.com/hacer-bark/bzip2-turbo/raw/commit/62940aac34f24211a930b…](https://tee-git.com/hacer-bark/bzip2-turbo/raw/commit/62940aac34f24211a930b4e9fc30e9fe416dd3dd/Cargo.toml)

> bzip2 = "0.6"
>
> — [tee-git.com/hacer-bark/bzip2-turbo/raw/commit/62940aac34f24211a930b…](https://tee-git.com/hacer-bark/bzip2-turbo/raw/commit/62940aac34f24211a930b4e9fc30e9fe416dd3dd/Cargo.toml)

> # The C libbzip2.
>
> — [tee-git.com/hacer-bark/bzip2-turbo/raw/commit/62940aac34f24211a930b…](https://tee-git.com/hacer-bark/bzip2-turbo/raw/commit/62940aac34f24211a930b4e9fc30e9fe416dd3dd/Cargo.toml)

> bzip2-c = { package = "bzip2", version = "0.5" }
>
> — [tee-git.com/hacer-bark/bzip2-turbo/raw/commit/62940aac34f24211a930b…](https://tee-git.com/hacer-bark/bzip2-turbo/raw/commit/62940aac34f24211a930b4e9fc30e9fe416dd3dd/Cargo.toml)

</details>
