# sccache (shared compilation cache)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Test runners and build caching](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Compiler-output cache that wraps rustc; helps clean CI builds of dependencies but cannot cache binaries, proc macros or incremental crates.

| | |
|---|---|
| **Beats** | cargo build with no shared cache: every machine or CI job recompiles every dependency |
| **Claimed result** | No published numbers; the README says it avoids compilation when possible |
| **Workload** | None published: rebuilding Rust crates with a shared cache |
| **Metric** | build time |
| **Adoption** | 7.9k stars |
| **Last commit** | 2026-10-26 |
| **Platforms** | Linux, macOS and Windows; local disk or several cloud storage backends |
| **Install** | cargo install sccache (or a prebuilt binary); set RUSTC_WRAPPER=sccache |
| **Links** | [repository](https://github.com/mozilla/sccache) · [documentation](https://github.com/mozilla/sccache/blob/main/docs/Rust.md) · [benchmark](https://github.com/mozilla/sccache/blob/90c1afaa5f3e41994208d844c60c550923c268e1/README.md) |

## Verdict

sccache can skip recompiling crates it has seen before, but it publishes no Rust timing numbers, and its own docs exclude much of a Rust build from caching: crates that invoke the linker (bin, dylib, cdylib, proc-macro) and, unless SCCACHE_ALLOW_INCREMENTAL=cache is set, anything compiled incrementally. Expect gains on clean CI builds of dependencies, not on local incremental rebuilds.

**Why tier B:** The project publishes no benchmark numbers, but two independent tests exist: a single-machine clean-build test (NeoSmart, 2024) that found only slowdowns, and a shared-cache CI test on Zed (Depot, 2025) that found 11.5% faster warm and 16.8% slower cold.

## Use it when

- Ephemeral CI runners that rebuild the same dependencies on every job
- Teams sharing a cache backend across machines

## Skip it when

- Local incremental dev builds: incrementally compiled crates are not cached by default (SCCACHE_ALLOW_INCREMENTAL=cache opts in, with no published numbers)
- Workspaces dominated by bin, cdylib or proc-macro crates
- Slow network links to the cache backend

## How it is fast

sccache sits between Cargo and rustc as a compiler wrapper. When an invocation matches one it has seen, it returns the stored output instead of compiling; a shared backend lets CI jobs and developers reuse each other's dependency builds.

## What it costs

- Incrementally compiled crates are only cached with SCCACHE_ALLOW_INCREMENTAL=cache; by default sccache errors when CARGO_INCREMENTAL=1
- Storage and network cost for shared backends

## Problems with the evidence

- The project publishes no Rust numbers; independent tests found slowdowns on a single machine and a modest warm-cache gain in CI
- Hit rates depend on identical flags, paths and toolchains
- An independent single-machine benchmark (NeoSmart, July 2024, 16-core Threadripper 1950X, rustc 1.81 nightly) found sccache slowed clean builds by 23% to 153% and never sped one up; it did not test a shared CI cache
- In the shared-cache CI case, an independent test by Depot (August 2025; a cache vendor whose backend it used, not an sccache author) building and testing Zed on Depot's GitHub Actions runners found a cold sccache run 16.8% slower than the 26m 51s baseline (33m 23s) and a warm one 11.5% faster (25m 18s), with the build step itself only 7.4% faster warm (10m 48s); the warm run also kept the earlier cargo-cache and nightly-flag changes, which alone gave 8.0%.

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-09</summary>

> It is used as a compiler wrapper and avoids compilation when possible
>
> — [github.com/mozilla/sccache/blob/90c1afaa5f3e41994208d844c60c550923c…](https://github.com/mozilla/sccache/blob/90c1afaa5f3e41994208d844c60c550923c268e1/README.md)

> Crates that invoke the system linker cannot be cached. This includes `bin`, `dylib`, `cdylib`, and `proc-macro` crates.
>
> — [github.com/mozilla/sccache/blob/90c1afaa5f3e41994208d844c60c550923c…](https://github.com/mozilla/sccache/blob/90c1afaa5f3e41994208d844c60c550923c268e1/README.md)

> Incrementally compiled crates are not cached by default.
>
> — [github.com/mozilla/sccache/blob/90c1afaa5f3e41994208d844c60c550923c…](https://github.com/mozilla/sccache/blob/90c1afaa5f3e41994208d844c60c550923c268e1/README.md)

> `SCCACHE_ALLOW_INCREMENTAL=cache` caches them too.
>
> — [github.com/mozilla/sccache/blob/90c1afaa5f3e41994208d844c60c550923c…](https://github.com/mozilla/sccache/blob/90c1afaa5f3e41994208d844c60c550923c268e1/README.md)

> using sccache slowed down the clean build by anywhere from 23% (in the case of no -Zthreads ) to 153% (in the case of -Zthreads set to 8 or 16)
>
> — [neosmart.net/blog/benchmarking-rust-compilation-speedups-and-slowdo…](https://neosmart.net/blog/benchmarking-rust-compilation-speedups-and-slowdowns-from-sccache-and-zthreads/)

> Shockingly enough, there was not a single configuration where the usage of sccache ended up speeding up compilation over the baseline without it
>
> — [neosmart.net/blog/benchmarking-rust-compilation-speedups-and-slowdo…](https://neosmart.net/blog/benchmarking-rust-compilation-speedups-and-slowdowns-from-sccache-and-zthreads/)

> We'll be building the Zed project, a code editor written in Rust.
>
> — [depot.dev/blog/guide-to-faster-rust-builds-in-ci](https://depot.dev/blog/guide-to-faster-rust-builds-in-ci)

> Depot’s 26m 51s baseline
>
> — [depot.dev/blog/guide-to-faster-rust-builds-in-ci](https://depot.dev/blog/guide-to-faster-rust-builds-in-ci)

> The cargo caching workflow with nightly completed in 26m 18s - 8.0% faster than baseline
>
> — [depot.dev/blog/guide-to-faster-rust-builds-in-ci](https://depot.dev/blog/guide-to-faster-rust-builds-in-ci)

> Cold cache : 33m 23s (16.8% slower than baseline, 26.8% slower than previous optimization)
>
> — [depot.dev/blog/guide-to-faster-rust-builds-in-ci](https://depot.dev/blog/guide-to-faster-rust-builds-in-ci)

> Build time: 14m 54s (27.7% slower)
>
> — [depot.dev/blog/guide-to-faster-rust-builds-in-ci](https://depot.dev/blog/guide-to-faster-rust-builds-in-ci)

> Warm cache : 25m 18s (11.5% faster than baseline, 4.0% faster than previous optimization)
>
> — [depot.dev/blog/guide-to-faster-rust-builds-in-ci](https://depot.dev/blog/guide-to-faster-rust-builds-in-ci)

> Build time: 10m 48s (7.4% faster)
>
> — [depot.dev/blog/guide-to-faster-rust-builds-in-ci](https://depot.dev/blog/guide-to-faster-rust-builds-in-ci)

</details>
