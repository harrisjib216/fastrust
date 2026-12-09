# hx (Haskell package and project manager in Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Rust front end for Haskell builds: 5.6x faster cold builds than cabal on a base-only project, falling back to cabal for anything with dependencies.

| | |
|---|---|
| **Beats** | cabal-install 3.12.1.0 with GHC 9.8.2, the standard Haskell build tool |
| **Claimed result** | CLI startup 3.2 ms vs 18.9 ms (6.0× faster); cold build 0.52 s vs 2.89 s (5.6× faster); no-op rebuild 3.7 ms vs 17.7 ms (4.8× faster); clean 5.2 ms vs 18.5 ms (3.6× faster) |
| **Workload** | A 3-module executable (Main.hs, Lib.hs, Utils.hs) depending only on base, built with hx build --native and cabal build: cold build with build directories removed before each run, no-op rebuild after warming, --help startup and clean |
| **Metric** | wall time (hyperfine, 8-30 runs) |
| **Hardware** | Apple M4 (10-core) |
| **OS** | macOS |
| **Toolchain** | hx 0.9.2, GHC 9.8.2, Cabal 3.12.1.0, hyperfine 1.20.0 |
| **Measured** | 2026-09-10 |
| **Last commit** | 2026-11-23 |
| **Platforms** | macOS, Linux and Windows |
| **Install** | cargo install hx-cli, brew install arcanist-sh/tap/hx, winget install raskell-io.hx, or the install script |
| **Links** | [repository](https://github.com/arcanist-sh/hx) · [documentation](https://arcanist.sh/hx/) · [benchmark](https://github.com/arcanist-sh/hx/blob/67279cf4ef3b05cacab198d7b7e2be189b9232cc/docs/BENCHMARKS.md) |

## Verdict

The figures are measured honestly but on the one case hx's speed applies to: a three-module executable that depends only on base, which hx builds in its native mode by calling GHC directly. Its own docs say a project with external dependencies, a custom Setup.hs or C FFI falls back to cabal, so for most real projects the 5.6x cold build does not apply. Three of the four rows (startup, no-op rebuild, clean) are 3-19 ms against 18-19 ms, which the page itself attributes to cabal's ~18 ms process startup.

**Why tier A:** First-party, but the page gives hx, GHC and Cabal versions, the machine, hyperfine version and run counts, the test project and the commands to reproduce, and corrects its own earlier overstated figures.

## Use it when

- Small base-only Haskell executables, scripts or teaching projects where cabal's planning overhead dominates
- You want hx's other workflow features (toolchain management, lockfiles, MCP server) and the speed is a bonus

## Skip it when

- Your project has Hackage dependencies, a custom Setup.hs or C FFI: hx falls back to cabal and builds at cabal's speed
- Build time is dominated by GHC compiling large modules, where the per-invocation overhead hx removes is small

## How it is fast

For a single package that depends only on base, hx's native mode builds the module graph and calls GHC directly, skipping cabal's package-database queries and build-plan computation, caches by content hash and compiles modules in parallel. Fingerprints are checked before any subprocess starts, so no-op rebuilds and clean finish in milliseconds, and the CLI itself is a native binary.

## What it costs

- A separate front end with its own manifest handling on top of cabal.project; the fallback path is cabal itself

## Problems with the evidence

- One machine (Apple M4) and one tiny project
- Earlier published figures were overstated and have been withdrawn, per the page
- stack was not measured for this release

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> | **hx version** | 0.9.2 | | **GHC version** | 9.8.2 | | **Cabal version** | 3.12.1.0 |
>
> — [github.com/arcanist-sh/hx/blob/67279cf4ef3b05cacab198d7b7e2be189b92…](https://github.com/arcanist-sh/hx/blob/67279cf4ef3b05cacab198d7b7e2be189b9232cc/docs/BENCHMARKS.md)

> | **Platform** | macOS, Apple M4 (10-core) | | **Tooling** | hyperfine 1.20.0 (8–30 runs, 1–5 warmup) | | **Date** | 2026-09-10 |
>
> — [github.com/arcanist-sh/hx/blob/67279cf4ef3b05cacab198d7b7e2be189b92…](https://github.com/arcanist-sh/hx/blob/67279cf4ef3b05cacab198d7b7e2be189b9232cc/docs/BENCHMARKS.md)

> **Test project:** a simple 3-module executable (`Main.hs`, `Lib.hs`, `Utils.hs`) depending only on `base` — the case hx's native build mode targets.
>
> — [github.com/arcanist-sh/hx/blob/67279cf4ef3b05cacab198d7b7e2be189b92…](https://github.com/arcanist-sh/hx/blob/67279cf4ef3b05cacab198d7b7e2be189b9232cc/docs/BENCHMARKS.md)

> | CLI startup (`--help`) | **3.2 ms** | 18.9 ms | hx **6.0× faster** | | Cold build (clean state) | **0.52 s** | 2.89 s | hx **5.6× faster** | | Incremental (no changes) | **3.7 ms** | 17.7 ms | hx **4.8× faster** | | Clean | **5.2 ms** | 18.5 ms | hx **3.6× faster** |
>
> — [github.com/arcanist-sh/hx/blob/67279cf4ef3b05cacab198d7b7e2be189b92…](https://github.com/arcanist-sh/hx/blob/67279cf4ef3b05cacab198d7b7e2be189b9232cc/docs/BENCHMARKS.md)

> cabal's no-op and clean times are dominated by its own ~18 ms process startup.
>
> — [github.com/arcanist-sh/hx/blob/67279cf4ef3b05cacab198d7b7e2be189b92…](https://github.com/arcanist-sh/hx/blob/67279cf4ef3b05cacab198d7b7e2be189b9232cc/docs/BENCHMARKS.md)

> | Multiple external dependencies | No (falls back to cabal) | | Custom `Setup.hs` | No | | C FFI / foreign libraries | No |
>
> — [github.com/arcanist-sh/hx/blob/67279cf4ef3b05cacab198d7b7e2be189b92…](https://github.com/arcanist-sh/hx/blob/67279cf4ef3b05cacab198d7b7e2be189b9232cc/docs/BENCHMARKS.md)

> **Honesty note:** earlier published figures (cabal "0.39 s" incremental, "180 ms" clean) were overstated.
>
> — [github.com/arcanist-sh/hx/blob/67279cf4ef3b05cacab198d7b7e2be189b92…](https://github.com/arcanist-sh/hx/blob/67279cf4ef3b05cacab198d7b7e2be189b9232cc/docs/BENCHMARKS.md)

> hx 0.9.2 is faster than cabal on all four operations measured: 6.0× on CLI startup, 5.6× on a cold build, 4.8× on a no-op rebuild and 3.6× on clean.
>
> — [arcanist.sh/hx/benchmarks/](https://arcanist.sh/hx/benchmarks/)

> On a three-module project, hx 0.9.2 starts   6.0× faster than cabal, cold-builds 5.6× faster and finishes a no-op rebuild   4.8× faster
>
> — [github.com/arcanist-sh/hx/blob/67279cf4ef3b05cacab198d7b7e2be189b92…](https://github.com/arcanist-sh/hx/blob/67279cf4ef3b05cacab198d7b7e2be189b9232cc/README.md)

</details>
