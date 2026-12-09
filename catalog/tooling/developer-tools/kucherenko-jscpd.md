# jscpd v5 (copy/paste detector rewritten in Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> The jscpd copy/paste detector rewritten as a Rust binary; fastest of six detectors in its own benchmark, but the 428x over PMD CPD is mostly 34 JVM launches.

| | |
|---|---|
| **Beats** | PMD CPD (the long-standing JVM copy/paste detector) and Simian; also jscpd-rs and Duplo. jscpd v4, the Node.js engine v5 replaced, is not in the benchmark |
| **Claimed result** | Wall time on fixtures/ (547 files, 21,645 lines): jscpd@5 84ms; jscpd-rs 111ms (1.3× slower); Duplo 162ms (1.9× slower); Fallow dupes 164ms (2.0× slower); Simian 964ms (11.5× slower); PMD CPD 35.980s (428× slower), PMD run once per language for 34 languages and summed |
| **Workload** | Detecting duplicated code across the repository's fixtures/ directory (547 files in 150+ formats) at each tool's default threshold |
| **Metric** | wall-clock time per full scan |
| **Hardware** | Apple Silicon (Darwin arm64; model not stated) |
| **OS** | macOS |
| **Toolchain** | jscpd 5 built with cargo build --release (toolchain pinned to Rust 1.98.1); jscpd-rs 0.1.12 from npm; PMD CPD from Homebrew |
| **Last commit** | 2026-12-09 |
| **Platforms** | Prebuilt binaries for macOS, Linux (glibc and musl) and Windows on x64 and arm64; npm, PyPI, crates.io, Homebrew, Nix, Docker and a GitHub Action |
| **Install** | npx jscpd . (or cargo install jscpd, pip install jscpd, brew install jscpd) |
| **Links** | [repository](https://github.com/kucherenko/jscpd) · [documentation](https://github.com/kucherenko/jscpd/blob/a3fb4a40ee9e4142da1bbf321fc9d50d0687c6a3/docs/rust.md) · [benchmark](https://github.com/kucherenko/jscpd/blob/a3fb4a40ee9e4142da1bbf321fc9d50d0687c6a3/benchmark/BENCHMARK.md) |

## Verdict

On a 547-file, 21,645-line fixture set jscpd v5 took 84 ms against 35.980 s for PMD CPD (428x) and 964 ms for Simian (11.5x). The PMD figure is the sum of 34 separate per-language runs, each paying JVM startup, and PMD looked at 71 files to jscpd's 347, so the 428x mostly measures process launches on a different workload; the like-for-like gaps are small (jscpd-rs 1.3x, Duplo 1.9x). The project publishes no comparison with its own Node.js v4 engine, the default most users are upgrading from.

**Why tier C:** First-party; the benchmark script and fixtures are in the repository, but the machine is given only as Apple Silicon and each tool is timed once by wall clock with no repeats.

## Use it when

- You run copy/paste detection in CI on polyglot repositories and want a single binary with no Node.js or Java runtime
- You already use jscpd: v5 keeps the CLI and report formats

## Skip it when

- You want evidence of the gain over jscpd v4 on your codebase: none is published, so measure it
- You depend on PMD CPD's Java-aware matching and suppression annotations

## How it is fast

Files are tokenized per language (oxc for JavaScript and TypeScript) and token windows are hashed with a rolling Rabin-Karp hash in one native process, with no Node.js or JVM startup. PMD CPD, as benchmarked, was started once per language, so its time is dominated by repeated JVM startup.

## What it costs

- Regex options use Rust regex syntax, which lacks the look-around and backreferences v4's JavaScript regexes allowed
- A native binary per platform instead of one JavaScript package

## Problems with the evidence

- PMD CPD was invoked once per language for 34 languages and the times summed, so JVM startup dominates its 35.980 s
- The tools scanned very different file sets (jscpd 347 files, PMD 71, Fallow 34), so times are not for the same work
- Single wall-clock run per tool, Apple Silicon model not stated, no date
- No comparison with jscpd v4 (Node.js)

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> Six copy/paste detection tools were benchmarked against the `fixtures/` directory (547 files, 21,645 lines across 150+ language formats).
>
> — [github.com/kucherenko/jscpd/blob/a3fb4a40ee9e4142da1bbf321fc9d50d06…](https://github.com/kucherenko/jscpd/blob/a3fb4a40ee9e4142da1bbf321fc9d50d0687c6a3/benchmark/BENCHMARK.md)

> Timing uses external wall-clock measurement (`date +%s%N`), reported in milliseconds. Tools that require per-language invocation (PMD CPD) were run for all 34 supported languages and results summed.
>
> — [github.com/kucherenko/jscpd/blob/a3fb4a40ee9e4142da1bbf321fc9d50d06…](https://github.com/kucherenko/jscpd/blob/a3fb4a40ee9e4142da1bbf321fc9d50d0687c6a3/benchmark/BENCHMARK.md)

> **Hardware:** Apple Silicon (Darwin arm64)
>
> — [github.com/kucherenko/jscpd/blob/a3fb4a40ee9e4142da1bbf321fc9d50d06…](https://github.com/kucherenko/jscpd/blob/a3fb4a40ee9e4142da1bbf321fc9d50d0687c6a3/benchmark/BENCHMARK.md)

> | jscpd@5 | 84ms | 347 | 212 | 9,133 | | jscpd-rs | 111ms | 360 | 222 | 10,317 | | Duplo | 162ms | 319 | 518 | 13,049 | | Fallow dupes | 164ms | 34 | 10 | 3,137 | | Simian | 964ms | 547 | 424 | 15,351 | | PMD CPD | 35.980s | 71 | 56 | 2,267 |
>
> — [github.com/kucherenko/jscpd/blob/a3fb4a40ee9e4142da1bbf321fc9d50d06…](https://github.com/kucherenko/jscpd/blob/a3fb4a40ee9e4142da1bbf321fc9d50d0687c6a3/benchmark/BENCHMARK.md)

> | jscpd-rs | 1.3× slower | +3.7% | +4.7% | +13.0% | | Duplo | 1.9× slower | −8.1% | +144% | +42.9% | | Fallow | 2.0× slower | −90.2% | −95.3% | −65.7% | | Simian | 11.5× slower | +57.6% | +100% | +68.1% | | PMD CPD | 428× slower | −79.5% | −73.6% | −75.2% |
>
> — [github.com/kucherenko/jscpd/blob/a3fb4a40ee9e4142da1bbf321fc9d50d06…](https://github.com/kucherenko/jscpd/blob/a3fb4a40ee9e4142da1bbf321fc9d50d0687c6a3/benchmark/BENCHMARK.md)

> - **jscpd@5** — built from `rust/` via `cargo build --release`; binary at `rust/target/release/jscpd`
>
> — [github.com/kucherenko/jscpd/blob/a3fb4a40ee9e4142da1bbf321fc9d50d06…](https://github.com/kucherenko/jscpd/blob/a3fb4a40ee9e4142da1bbf321fc9d50d0687c6a3/benchmark/BENCHMARK.md)

> jscpd v5 is a Rust engine that ships as a self-contained binary — no runtime required
>
> — [github.com/kucherenko/jscpd/blob/a3fb4a40ee9e4142da1bbf321fc9d50d06…](https://github.com/kucherenko/jscpd/blob/a3fb4a40ee9e4142da1bbf321fc9d50d0687c6a3/README.md)

> channel = "1.98.1"
>
> — [github.com/kucherenko/jscpd/blob/a3fb4a40ee9e4142da1bbf321fc9d50d06…](https://github.com/kucherenko/jscpd/blob/a3fb4a40ee9e4142da1bbf321fc9d50d0687c6a3/rust/rust-toolchain.toml)

</details>
