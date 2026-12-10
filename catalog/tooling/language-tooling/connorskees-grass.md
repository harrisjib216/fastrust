# grass (Sass compiler)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> Sass compiler in Rust; 1.5x to 2.3x faster than sassc and mostly 1.5x to 3x faster than dart-sass 1.57, but 3.8x slower than dart-sass on a module-heavy library.

| | |
|---|---|
| **Beats** | dart-sass 1.57.1 (the reference Sass implementation, standalone Linux release), with sassc on libsass as a second reference |
| **Claimed result** | README: ~2x faster than dart-sass and ~1.7x faster than sassc. hyperfine runs: bootstrap 2.12 ± 0.06 times faster than sassc and 4.22 ± 5.67 than dart-sass; bulma 1.77 ± 0.08 (sassc) and 2.85 ± 3.03 (dart-sass); large-bootstrap 1.79 ± 0.02 (dart-sass) and 2.01 ± 0.02 (sassc); a11ycolor 1.64 ± 0.03 (sassc) and 1.82 ± 0.02 (dart-sass); duomo: dart-sass 3.79 ± 0.03 times faster than grass. |
| **Workload** | hyperfine runs (10 warm-ups) of each compiler's command line on Bootstrap 4.1.3, Bulma, a11ycolor, duomo and generated @extend and plain-CSS stress files, adapted from dart-sass's own benchmark suite |
| **Metric** | wall time per compile, including process start-up (ratio) |
| **Toolchain** | grass from cargo install (latest in March 2023); dart-sass 1.57.1 Linux x64 release; sassc built from libsass master |
| **Measured** | 2023-03 |
| **Last commit** | 2025-07-24 |
| **Platforms** | Any Rust target; CLI and library (grass, grass_compiler) |
| **Install** | cargo install grass (CLI) or cargo add grass |
| **Links** | [repository](https://github.com/connorskees/grass) · [documentation](https://docs.rs/grass) · [benchmark](https://github.com/connorskees/sass-perf/blob/7a9312a2062d3083239be386a7a7cb7a5e083016/README.md) |

## Verdict

grass was 1.5x to 2.3x faster than sassc on all eleven files it could compile, and 1.5x to 3.2x faster than dart-sass on the files where dart-sass's timings were stable. On duomo, which leans on the module system, many imports and maps, dart-sass was 3.79x faster, and the README's "~2x" summary leaves that out.

**Why tier B:** First-party hyperfine runs with public scripts but no hardware; independently, a competing compiler's README (sasso, 2026, arm64 macOS) measured grass well ahead of the current dart-sass binary on whole-process compiles, though it names neither the files nor the exact dart-sass version used for timing.

## Use it when

- You compile classic @import-style Sass (Bootstrap 4, Bulma) from a Rust build or tool and want to drop the Node or Dart dependency
- Builds compile many small stylesheets, where process start-up dominates

## Skip it when

- Your stylesheets lean on the module system (@use/@forward) or heavy map use, where dart-sass was 3.79x faster
- You need full, current Sass language compatibility: dart-sass is the reference and grass is not a drop-in replacement for libsass

## How it is fast

Native code with no VM start-up, string interning for identifiers and units, and a heavily optimized @extend implementation, which the author credits for most of the gain.

## What it costs

- Maps are arrays of pairs, so map insertion and lookup are O(n) and construction O(n^2), per the benchmark write-up
- Import caching is less robust than dart-sass's

## Problems with the evidence

- dart-sass's timings were very noisy in several runs (4.22 ± 5.67, 17.56 ± 91.83), so the larger dart-sass ratios are unreliable
- Each timing is a whole process, so start-up cost counts; that favours native binaries on small files
- Measured in March 2023 against dart-sass 1.57.1; dart-sass has had many releases since and grass has had few commits since 2024
- No hardware or OS stated
- Independently, the README of sasso 0.22.1 (a competing Rust Sass compiler, November 2026) measured grass on arm64 macOS against the dart-sass binary: a cold compile of one large file took 26.5 ms against 354 ms (about 13x) and a 40-file batch in one process 136 ms against 916 ms (about 6.7x, both derived from page data), a wider margin than grass's own ~2x largely because dart-sass's 139 ms startup counts; the files are not named, and sasso itself was 2.3-2.9x faster than grass.

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-10</summary>

> `grass` is benchmarked against `dart-sass` and `sassc` (`libsass`) [here](https://github.com/connorskees/sass-perf). In general, `grass` appears to be ~2x faster than `dart-sass` and ~1.7x faster than `sassc`.
>
> — [github.com/connorskees/grass/blob/a58f10afc59f7881779c609b256e9bda2…](https://github.com/connorskees/grass/blob/a58f10afc59f7881779c609b256e9bda2db4cb5d/README.md)

> 'grass bootstrap/scss/bootstrap.scss ' ran     2.12 ± 0.06 times faster than './sassc/bin/sassc bootstrap/scss/bootstrap.scss '     4.22 ± 5.67 times faster than './dart-sass/sass bootstrap/scss/bootstrap.scss '
>
> — [github.com/connorskees/sass-perf/blob/7a9312a2062d3083239be386a7a7c…](https://github.com/connorskees/sass-perf/blob/7a9312a2062d3083239be386a7a7cb7a5e083016/README.md)

> 'grass bulma/bulma.sass ' ran     1.77 ± 0.08 times faster than './sassc/bin/sassc bulma/bulma.sass '     2.85 ± 3.03 times faster than './dart-sass/sass bulma/bulma.sass '
>
> — [github.com/connorskees/sass-perf/blob/7a9312a2062d3083239be386a7a7c…](https://github.com/connorskees/sass-perf/blob/7a9312a2062d3083239be386a7a7cb7a5e083016/README.md)

> 17.56 ± 91.83 times faster than './dart-sass/sass small-plain.scss '
>
> — [github.com/connorskees/sass-perf/blob/7a9312a2062d3083239be386a7a7c…](https://github.com/connorskees/sass-perf/blob/7a9312a2062d3083239be386a7a7cb7a5e083016/README.md)

> 'grass large-bootstrap.scss ' ran     1.79 ± 0.02 times faster than './dart-sass/sass large-bootstrap.scss '     2.01 ± 0.02 times faster than './sassc/bin/sassc large-bootstrap.scss '
>
> — [github.com/connorskees/sass-perf/blob/7a9312a2062d3083239be386a7a7c…](https://github.com/connorskees/sass-perf/blob/7a9312a2062d3083239be386a7a7cb7a5e083016/README.md)

> 'grass a11ycolor.scss ' ran     1.64 ± 0.03 times faster than './sassc/bin/sassc a11ycolor.scss '     1.82 ± 0.02 times faster than './dart-sass/sass a11ycolor.scss '
>
> — [github.com/connorskees/sass-perf/blob/7a9312a2062d3083239be386a7a7c…](https://github.com/connorskees/sass-perf/blob/7a9312a2062d3083239be386a7a7cb7a5e083016/README.md)

> './dart-sass/sass duomo.scss ' ran     3.79 ± 0.03 times faster than 'grass duomo.scss '
>
> — [github.com/connorskees/sass-perf/blob/7a9312a2062d3083239be386a7a7c…](https://github.com/connorskees/sass-perf/blob/7a9312a2062d3083239be386a7a7cb7a5e083016/README.md)

> Map insertion and lookup are `O(n)` in `grass`, and map construction is `O(n^2)`.
>
> — [github.com/connorskees/sass-perf/blob/7a9312a2062d3083239be386a7a7c…](https://github.com/connorskees/sass-perf/blob/7a9312a2062d3083239be386a7a7cb7a5e083016/README.md)

> wget https://github.com/sass/dart-sass/releases/download/1.57.1/dart-sass-1.57.1-linux-x64.tar.gz
>
> — [github.com/connorskees/sass-perf/blob/7a9312a2062d3083239be386a7a7c…](https://github.com/connorskees/sass-perf/blob/7a9312a2062d3083239be386a7a7cb7a5e083016/install.sh)

> hyperfine "./dart-sass/sass $1 $2" "grass $1 $2" "./sassc/bin/sassc $1 $2" --warmup 10
>
> — [github.com/connorskees/sass-perf/blob/7a9312a2062d3083239be386a7a7c…](https://github.com/connorskees/sass-perf/blob/7a9312a2062d3083239be386a7a7cb7a5e083016/bench.sh)

> On arm64 macOS it is the **fastest** of the three engines measured, beating dart-sass by 19–30× end-to-end and leading `grass` (the incumbent Rust compiler) by ~2.3–2.9×:
>
> — [docs.rs/crate/sasso/0.22.1/source/README.md](https://docs.rs/crate/sasso/0.22.1/source/README.md)

> | Startup² | **1.8 ms** | 1.8 ms | 139 ms | 495 ms |
>
> — [docs.rs/crate/sasso/0.22.1/source/README.md](https://docs.rs/crate/sasso/0.22.1/source/README.md)

> | Cold single large file | **11.7 ms** | 26.5 ms | 354 ms | 710 ms |
>
> — [docs.rs/crate/sasso/0.22.1/source/README.md](https://docs.rs/crate/sasso/0.22.1/source/README.md)

> | Batch (40 files, 1 process) | **49.0 ms** | 136 ms | 916 ms | — |
>
> — [docs.rs/crate/sasso/0.22.1/source/README.md](https://docs.rs/crate/sasso/0.22.1/source/README.md)

> | Pure compile (startup removed) | **7.4 ms** | 21.3 ms | ~216 ms¹ | — |
>
> — [docs.rs/crate/sasso/0.22.1/source/README.md](https://docs.rs/crate/sasso/0.22.1/source/README.md)

</details>
