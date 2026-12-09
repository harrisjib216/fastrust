# Ardent (NSIS script formatter in Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> NSIS formatter in Rust sharing dent's spec; checks a large script in 3 ms against dent's 80 ms, mostly Node.js startup.

| | |
|---|---|
| **Beats** | dent (@nsis/dent-cli), the TypeScript NSIS formatter run on Node.js that Ardent shares its specification with |
| **Claimed result** | ardent check Examples/bigtest.nsi 3.0 ms ± 1.4 ms vs dent check 80.3 ms ± 6.4 ms: 26.65 ± 12.73 times faster |
| **Workload** | Checking the formatting of one NSIS script (Examples/bigtest.nsi) without writing changes |
| **Metric** | wall time (hyperfine mean ± σ; 402 and 36 runs) |
| **Hardware** | Apple M2 Pro, 32 GB RAM |
| **OS** | macOS |
| **Measured** | 2026-08-25 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Any platform Rust targets; distributed through crates.io |
| **Install** | cargo install ardent |
| **Links** | [repository](https://github.com/idleberg/ardent) · [documentation](https://idleberg.github.io/ardent/) · [benchmark](https://github.com/idleberg/ardent/blob/90cdf1edb03d59fb008537e88d9f884c0d74dcbf/README.md) |

## Verdict

One hyperfine run on a large NSIS example puts ardent check at 3.0 ms against dent check's 80.3 ms, 26.65 ± 12.73 times faster. The ratio is credible for what it is, a native binary against a Node.js CLI whose time is mostly runtime startup, and the README is candid that speed is a negligible factor for NSIS files, which are usually short.

**Why tier C:** First-party hyperfine output with the machine stated; no tool versions, Node.js version or input size beyond the example file name, and a single file.

## Use it when

- You format or check NSIS scripts in CI or editor hooks and do not want a Node.js dependency
- Many NSIS files are checked per run, where per-invocation startup adds up

## Skip it when

- You already have Node.js and dent in the toolchain; for typical short NSIS files both finish in well under a second

## How it is fast

A native binary with lookup tables generated at build time from the dent specification, so a check is a single parse and compare with no JavaScript runtime to start.

## What it costs

- The README calls itself an opinionated formatter; output follows the shared dent-spec conformance cases

## Problems with the evidence

- One file, one machine; the ± 12.73 spread comes from ardent's 2.2-22.3 ms range
- The gap is mostly process startup rather than formatting work

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> Speed is a neglectible factor for formatting NSIS files, which are usually relatively short. However, if this is an important factor for you, take note of these benchmarks run on an Apple M2 Pro with 32GB of RAM.
>
> — [github.com/idleberg/ardent/blob/90cdf1edb03d59fb008537e88d9f884c0d7…](https://github.com/idleberg/ardent/blob/90cdf1edb03d59fb008537e88d9f884c0d74dcbf/README.md)

> Benchmark 1: ardent check Examples/bigtest.nsi   Time (mean ± σ):       3.0 ms ±   1.4 ms
>
> — [github.com/idleberg/ardent/blob/90cdf1edb03d59fb008537e88d9f884c0d7…](https://github.com/idleberg/ardent/blob/90cdf1edb03d59fb008537e88d9f884c0d74dcbf/README.md)

> Range (min … max):     2.2 ms …  22.3 ms    402 runs
>
> — [github.com/idleberg/ardent/blob/90cdf1edb03d59fb008537e88d9f884c0d7…](https://github.com/idleberg/ardent/blob/90cdf1edb03d59fb008537e88d9f884c0d74dcbf/README.md)

> Benchmark 2: dent check Examples/bigtest.nsi   Time (mean ± σ):      80.3 ms ±   6.4 ms
>
> — [github.com/idleberg/ardent/blob/90cdf1edb03d59fb008537e88d9f884c0d7…](https://github.com/idleberg/ardent/blob/90cdf1edb03d59fb008537e88d9f884c0d74dcbf/README.md)

> Range (min … max):    76.3 ms … 116.3 ms    36 runs
>
> — [github.com/idleberg/ardent/blob/90cdf1edb03d59fb008537e88d9f884c0d7…](https://github.com/idleberg/ardent/blob/90cdf1edb03d59fb008537e88d9f884c0d74dcbf/README.md)

> 26.65 ± 12.73 times faster than dent check Examples/bigtest.nsi
>
> — [github.com/idleberg/ardent/blob/90cdf1edb03d59fb008537e88d9f884c0d7…](https://github.com/idleberg/ardent/blob/90cdf1edb03d59fb008537e88d9f884c0d74dcbf/README.md)

> [`dent`](https://www.npmjs.org/package/@nsis/dent-cli), the TypeScript implementation
>
> — [github.com/idleberg/ardent/blob/90cdf1edb03d59fb008537e88d9f884c0d7…](https://github.com/idleberg/ardent/blob/90cdf1edb03d59fb008537e88d9f884c0d74dcbf/README.md)

</details>
