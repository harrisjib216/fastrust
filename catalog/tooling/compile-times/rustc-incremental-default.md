# Incremental compilation (default in dev builds since Rust 1.24)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Compile times](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Ships with Rust · `Rust` · 🟢 active

> rustc reuses cached work from the last build of a crate; a no-change rebuild took 10-22% of a full one in 2016 tests. Default in dev since 1.24, off in CI since 1.99.

| | |
|---|---|
| **Beats** | Non-incremental rustc, which recompiled a whole crate after any change (the dev-profile default before Rust 1.24) |
| **Claimed result** | No-change rebuild of a crate takes about 22% of a full rebuild for syntex-syntax, 16% for regex and less than 10% for futures-rs's all.rs test; only 3% faster for the futures-rs library; first build in incremental mode can be slower than non-incremental |
| **Workload** | Rebuilding a crate when nothing has changed (best case), plus first builds, for syntex-syntax, regex and futures-rs |
| **Metric** | build time |
| **Toolchain** | Nightly rustc with -Zincremental (alpha, 2016) |
| **Measured** | 2016-09 |
| **Platforms** | All targets |
| **Install** | On by default in the dev and test profiles since Rust 1.24 (incremental = true); off in release, and off in CI (CI env var set) since Cargo 1.99; CARGO_INCREMENTAL=0 or 1 overrides |
| **Links** | [documentation](https://doc.rust-lang.org/cargo/reference/profiles.html) · [benchmark](https://blog.rust-lang.org/2016/09/08/incremental/) |

## Verdict

The only rust-lang numbers in text are from the 2016 alpha: a rebuild with nothing changed took 22% of a full build for syntex-syntax, 16% for regex and under 10% for one futures-rs test, but only 3% less for the futures-rs library, and a first incremental build can be slower. The win is on local edit-rebuild cycles; Cargo 1.99 turned it off by default in CI, where builds are closer to from scratch.

**Why tier B:** The rust-lang compiler team measuring its own feature, but on an alpha implementation from 2016, with the per-crate timings in charts and only the percentages in text.

## Use it when

- Local edit-compile cycles on workspace members and path dependencies (the default)
- Release profiles you rebuild often locally, if you accept somewhat slower code

## Skip it when

- CI and other from-scratch builds: the dependency tracking costs time and target-directory space with nothing to reuse (Cargo 1.99 disables it when CI is set)
- Final release builds: incremental splits code into more codegen units, which can make the binary slower
- Registry and git dependencies, which Cargo never compiles incrementally

## How it is fast

rustc records a dependency graph of its queries and saves query results and object files in the target directory. On a rebuild it re-runs only the queries whose inputs changed and reuses object files for code-generation units that did not change, so a small edit skips most type checking, optimization and code generation.

## What it costs

- Larger target directories from the saved query cache
- First (cold) builds can be slower than non-incremental ones
- Slightly less optimized code when used in optimized builds

## Problems with the evidence

- The numbers come from the 2016 alpha and measure the best case, a rebuild with nothing changed; the post says gains depend heavily on what the edit touches
- No newer rust-lang measurement with numbers in text was found; the implementation has changed a great deal since
- Per-crate timings are in chart images; only the percentages are in text

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-08</summary>

> The last column shows the amount of time a rebuild of the crate takes when nothing has actually changed.
>
> — [blog.rust-lang.org/2016/09/08/incremental/](https://blog.rust-lang.org/2016/09/08/incremental/)

> the incremental rebuild only takes about 22% of the time a full rebuild would need for syntex-syntax, only 16% for regex, and less than 10% for the all.rs test case of the futures-rs crate.
>
> — [blog.rust-lang.org/2016/09/08/incremental/](https://blog.rust-lang.org/2016/09/08/incremental/)

> the current version of incremental compilation makes little difference: it's only 3% faster than compiling from scratch.
>
> — [blog.rust-lang.org/2016/09/08/incremental/](https://blog.rust-lang.org/2016/09/08/incremental/)

> compiling a crate for the first time in incremental mode can be slower than compiling it in non-incremental mode. This is because the dependency tracking incurs some additional cost when activated.
>
> — [blog.rust-lang.org/2016/09/08/incremental/](https://blog.rust-lang.org/2016/09/08/incremental/)

> As of Rust 1.24, this is now turned on by default.
>
> — [blog.rust-lang.org/2018/02/15/Rust-1.24/](https://blog.rust-lang.org/2018/02/15/Rust-1.24/)

> Incremental compilation is now disabled by default when running in CI.
>
> — [doc.rust-lang.org/cargo/CHANGELOG.html](https://doc.rust-lang.org/cargo/CHANGELOG.html)

> In environments with CI set, the default if not set is CARGO_BUILD_INCREMENTAL=false.
>
> — [doc.rust-lang.org/cargo/reference/config.html](https://doc.rust-lang.org/cargo/reference/config.html)

> Incremental compilation is only used for workspace members and "path" dependencies.
>
> — [doc.rust-lang.org/cargo/reference/profiles.html](https://doc.rust-lang.org/cargo/reference/profiles.html)

</details>
