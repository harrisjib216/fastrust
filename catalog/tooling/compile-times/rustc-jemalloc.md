# jemalloc as the allocator of the official rustc builds (Linux and macOS)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Compile times](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Ships with Rust · `C` · 🟢 active

> rustc and its LLVM run on jemalloc in the official Linux and macOS builds; tuning that jemalloc moves compile times by about 1%, but the gain over glibc malloc was last measured in 2016.

| | |
|---|---|
| **Beats** | The system allocator (glibc malloc on Linux, the macOS libc allocator), which is bootstrap's default build.allocator when rustc is built from source |
| **Claimed result** | Against the system allocator: 6% compile-time improvement on a specific workload when LLVM inside rustc started using jemalloc (Rust 1.8, 2016). jemalloc-to-jemalloc changes since (mean instructions over rustc-perf primary benchmarks unless noted): newer jemalloc through tikv-jemallocator (2021), ~20% less memory on release builds and 5% on check builds, instructions up to -5.4%; jemalloc 5.3 (2022), -0.9% (up to -6.2%, max-rss 1% to 6% lower); LTO for C/C++ code such as jemalloc in x86_64 Linux dist builds (Rust 1.85), -0.7% (up to -5.5%); losing jemalloc's -flto in a cc-rs update (2025), +0.7%; a cc update that broke jemalloc's PGO (December 2026), +1.1% (up to 3.8%). |
| **Workload** | For 2016, an unnamed compile workload. Since 2021, rustc-perf's compile-time suite (real-world crates in check, debug, opt and doc builds), each change's merge commit against its parent. |
| **Metric** | compile time; instructions:u and max-rss per compilation |
| **OS** | Linux (rustc-perf); the official builds also link jemalloc on macOS |
| **Toolchain** | Official rustc dist builds configured with build.allocator=jemalloc (x86_64, i686, aarch64 and loongarch64 Linux; x86_64 and aarch64 macOS) at rust-lang/rust 3839a756; triage comparisons on x86_64 Linux nightlies |
| **Measured** | 2016-04 |
| **Platforms** | Official rustc for Linux and macOS; rustc built from source uses the system allocator unless build.allocator = "jemalloc" is set |
| **Install** | Nothing to do with rustup toolchains on Linux and macOS; when building rustc from source, set build.allocator = "jemalloc" (formerly rust.jemalloc = true) in bootstrap.toml |
| **Links** | [repository](https://github.com/rust-lang/rust) · [documentation](https://github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2e0e4/bootstrap.example.toml) · [benchmark](https://github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2e0e4/RELEASES.md) |

## Verdict

Official rustc and LLVM on Linux and macOS have been linked against jemalloc since at least Rust 1.8, but the only published comparison with the system allocator is the 1.8 release note's 6% compile-time gain on one unnamed workload from 2016. Every later measurement compares one jemalloc build with another: a newer jemalloc in 2021 cut memory about 20% on release builds with instruction gains up to 5.4% but little wall time, jemalloc 5.3 took 0.9% off instructions on average, and build-flag accidents that apparently dropped its LTO (2025) and broke its PGO (2026) cost 0.7% and 1.1%. Those show the allocator path matters to rustc, not how far jemalloc is ahead of a current glibc.

**Why tier C:** First-party: release notes and the rustc-perf triage reports (instruction counts and max-rss from the public suite, hardware not stated); the single comparison with the system allocator names neither workload nor machine.

## Use it when

- You build rustc from source for Linux or macOS (a distribution package or a custom toolchain) and want the allocator the official builds use: set build.allocator = "jemalloc"

## Skip it when

- You use rustup toolchains on Linux or macOS: it is already on
- You build for a host where the option is untested; bootstrap's docs say it is only tested on Linux and macOS

## How it is fast

rustc and LLVM allocate heavily: interned types, arenas, query results and LLVM IR. jemalloc keeps per-thread caches and size-class arenas, so small allocations and frees rarely take locks and memory is returned to size classes rather than fragmenting, which lowers both time in malloc and peak RSS. Because jemalloc's symbols override malloc for the whole process, LLVM's C++ allocations go through it too. The official builds also compile jemalloc with LTO and PGO, which the triage reports show is worth about 1% of instructions.

## What it costs

- Adds a C dependency and its build flags (LTO, PGO) to the compiler build; cc-rs updates have twice disturbed those flags (one probably, one confirmed) and cost 0.7-1.1% until reverted

## Problems with the evidence

- The only jemalloc-versus-system number is from 2016, with LLVM and glibc versions long superseded, and names no workload
- The later gains are jemalloc against older or less optimized jemalloc builds, measured in instruction counts; the 2021 triage notes the instruction gains did little for wall time
- Distribution-built rustc packages may use the system allocator, so their compile times can differ from rustup's

## Evidence

<details>
<summary>28 quotes from the sources, checked 2026-12-08</summary>

> Version 1.8.0 (2016-04-14)
>
> — [github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2…](https://github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2e0e4/RELEASES.md)

> * When using jemalloc, its symbols are [unprefixed so that it   overrides the libc malloc implementation][1.8h]. This means that for   rustc, LLVM is now using jemalloc, which results in a 6%   compile-time improvement on a specific workload.
>
> — [github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2…](https://github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2e0e4/RELEASES.md)

> - [The default allocator has changed from jemalloc to the default allocator on   your system.][55238] The compiler itself on Linux & macOS will still use   jemalloc, but programs compiled with it will use the system allocator.
>
> — [github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2…](https://github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2e0e4/RELEASES.md)

> We chose to use jemalloc instead of the system allocator, because it often improved performance over the default system one.
>
> — [blog.rust-lang.org/2019/01/17/Rust-1.32.0/](https://blog.rust-lang.org/2019/01/17/Rust-1.32.0/)

> Finally, while jemalloc usually has great performance, that's not always the case.
>
> — [blog.rust-lang.org/2019/01/17/Rust-1.32.0/](https://blog.rust-lang.org/2019/01/17/Rust-1.32.0/)

> # Link the compiler and LLVM against the specified allocator instead of the default libc allocator. # This option is only tested on Linux and OSX.
>
> — [github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2…](https://github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2e0e4/bootstrap.example.toml)

> # Possible options: "system" (default), "jemalloc"
>
> — [github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2…](https://github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2e0e4/bootstrap.example.toml)

> --set build.allocator=jemalloc \
>
> — [github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2…](https://github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2e0e4/src/ci/docker/host-x86_64/dist-x86_64-linux/Dockerfile)

> - name: dist-aarch64-apple
>
> — [github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2…](https://github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2e0e4/src/ci/github-actions/jobs.yml)

> --set build.allocator=jemalloc
>
> — [github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2…](https://github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2e0e4/src/ci/github-actions/jobs.yml)

> with an average of ~20% gains on memory usage for release builds, and 5% on check builds, due to an update in the default allocator used (to a more recent jemalloc).
>
> — [github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc9…](https://github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc90bbc153499/triage/2021-04-06.md)

> Use tikv-jemallocator in rustc/rustdoc in addition to jemalloc-sys when enabled. [#83152]
>
> — [github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc9…](https://github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc90bbc153499/triage/2021-04-06.md)

> (up to -5.4% on `incr-unchanged` builds of `deep-vector-check`) - Pretty nice improvements to instruction counts, though not a major contributor   to wall times it seems.
>
> — [github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc9…](https://github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc90bbc153499/triage/2021-04-06.md)

> Update jemalloc to v5.3 [#96790]
>
> — [github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc9…](https://github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc90bbc153499/triage/2022-05-31.md)

> | All 😿🎉 (primary) | -0.9% | -6.2% | 212   |
>
> — [github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc9…](https://github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc90bbc153499/triage/2022-05-31.md)

> the max-rss was improved in several primary   benchmarks (by 1% to 6%)
>
> — [github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc9…](https://github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc90bbc153499/triage/2022-05-31.md)

> - [Build `x86_64-unknown-linux-gnu` with LTO for C/C++ code (e.g., `jemalloc`)](https://github.com/rust-lang/rust/pull/134690)
>
> — [github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2…](https://github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2e0e4/RELEASES.md)

> CI: Add LTO support to clang in dist-x86_64-linux [#134690]
>
> — [github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc9…](https://github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc90bbc153499/triage/2024-12-30.md)

> | All ❌✅ (primary)                 | -0.7% | [-5.5%, -0.3%] | 275   |
>
> — [github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc9…](https://github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc90bbc153499/triage/2024-12-30.md)

> Unexpected regression from updating cc-rs, perhaps because it stopped passing `-flto` to `jemalloc`.
>
> — [github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc9…](https://github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc90bbc153499/triage/2025/2025-11-03.md)

> | All ❌✅ (primary)                 | 0.7% | [0.3%, 3.7%] | 259   |
>
> — [github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc9…](https://github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc90bbc153499/triage/2025/2025-11-03.md)

> | All ❌✅ (primary)                 | 1.1% | [0.4%, 3.8%] | 360   |
>
> — [github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc9…](https://github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc90bbc153499/triage/2026/2026-12-07.md)

> The cc dependency upgrade broke PGO for the jemalloc memory allocator that we use in rustc.
>
> — [github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc9…](https://github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc90bbc153499/triage/2026/2026-12-07.md)

> # 2021-04-06 Triage Log
>
> — [github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc9…](https://github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc90bbc153499/triage/2021-04-06.md)

> # 2022-05-31 Triage Log
>
> — [github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc9…](https://github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc90bbc153499/triage/2022-05-31.md)

> Version 1.85.0 (2025-02-20)
>
> — [github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2…](https://github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2e0e4/RELEASES.md)

> # 2025-11-03 Triage Log
>
> — [github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc9…](https://github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc90bbc153499/triage/2025/2025-11-03.md)

> # 2026-12-07 Triage Log
>
> — [github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc9…](https://github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc90bbc153499/triage/2026/2026-12-07.md)

</details>
