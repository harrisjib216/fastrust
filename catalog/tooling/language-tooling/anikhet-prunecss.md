# prunecss (Rust unused-CSS remover with PurgeCSS-compatible options)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> A Rust PurgeCSS alternative that prunes stylesheets 5-24x faster than the PurgeCSS CLI (2-6x faster than its warm API) without false removals on its corpora.

| | |
|---|---|
| **Beats** | PurgeCSS 9.1.0 (the standard JS tool for removing unused CSS), as a CLI and through its JS API in a warm process |
| **Claimed result** | CLI wall time, 4-vCPU Xeon VM: Bootstrap 17.63 ms vs 237 ms (13.5×), Tailwind 156 ms vs 851 ms (5.4×), synthetic-small 6.02 ms vs 147 ms (24.4×), synthetic-huge 631 ms vs 4421 ms (7.0×); median 9.0×. Against PurgeCSS's warm JS API: 2.3–5.7× (median 3.9×) |
| **Workload** | Pruning Bootstrap, Bulma and Tailwind stylesheets plus synthetic corpora against their content pages |
| **Metric** | hyperfine mean wall time (10 runs after 3 warm-ups); tinybench for the in-process API; peak RSS |
| **Hardware** | Intel Xeon @ 2.10GHz, 4 logical CPUs (KVM VM), 15.7 GiB |
| **OS** | Ubuntu 24.04.5 LTS |
| **Toolchain** | rustc 1.97.0; Node v22.23.5; PurgeCSS 9.1.0; hyperfine 2.0.0; tinybench 6.2.5 |
| **Measured** | 2026-11-26 |
| **Last commit** | 2026-11-28 |
| **Platforms** | Native CLI via npm prebuilt binaries (e.g. @prunecss/linux-x64-gnu) and cargo |
| **Install** | npm install --save-dev @prunecss/cli |
| **Links** | [repository](https://github.com/Anikhet/prunecss) · [documentation](https://www.npmjs.com/package/@prunecss/cli) · [benchmark](https://github.com/Anikhet/prunecss/blob/ef647b1bb945b3b37666e9dedc3bc54855f1e807/BENCHMARKS.md) |

## Verdict

A careful benchmark. Against the PurgeCSS CLI, prunecss is 5.4x to 24.4x faster on 7 corpora (Bootstrap 17.63 ms against 237 ms; Tailwind 156 ms against 851 ms). The top ratios are on small inputs, where Node start-up and require('purgecss') (about 64 ms) dominate. Against PurgeCSS's JS API, preloaded and warm, it is still 2.3x to 5.7x faster even though prunecss's figure includes process start and file I/O. It also reports correctness: no false removals against a static-DOM oracle, though its output is slightly larger.

**Why tier A:** Harness, pinned corpora and raw JSON committed with make -C bench; CPU, OS, Node v22.23.5, rustc 1.97.0, hyperfine and tinybench settings, and git commit recorded. First-party, on a shared cloud VM the authors flag as indicative.

## Use it when

- PurgeCSS runs on every build and its time or memory shows
- You want a conservative pruner that keeps tag and attribute selectors

## Skip it when

- Smallest output matters more than safety: PurgeCSS removes slightly more

## How it is fast

The stylesheet is parsed once in native code and content files are scanned for a bag of class/id names in parallel, with no Node start-up, PostCSS AST or per-selector JS matching.

## What it costs

- Output a few kB larger after compression than PurgeCSS's
- Not a PostCSS plugin

## Problems with the evidence

- Shared cloud VM, indicative numbers
- Top ratios on tiny inputs mostly reflect Node start-up

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> | Wall time | **5.4–24.4× faster** (median 9.0×) | | vs PurgeCSS's JS API in a warm process | 2.3–5.7× faster (median 3.9×), for prunecss's whole CLI run |
>
> — [github.com/Anikhet/prunecss/blob/ef647b1bb945b3b37666e9dedc3bc54855…](https://github.com/Anikhet/prunecss/blob/ef647b1bb945b3b37666e9dedc3bc54855f1e807/BENCHMARKS.md)

> | bootstrap | prunecss | 17.63 ms ± 1.80 ms | 17.08 ms | 16.13 ms … 22.06 ms | 23.94 ms | 1.0× | | bootstrap | purgecss | 237 ms ± 11.38 ms | 234 ms | 228 ms … 268 ms | 443 ms | 13.5× ± 1.5 |
>
> — [github.com/Anikhet/prunecss/blob/ef647b1bb945b3b37666e9dedc3bc54855…](https://github.com/Anikhet/prunecss/blob/ef647b1bb945b3b37666e9dedc3bc54855f1e807/bench/results/2026-11-26-vm.md)

> | tailwind | prunecss | 156 ms ± 7.56 ms | 154 ms | 145 ms … 169 ms | 162 ms | 1.0× | | tailwind | purgecss | 851 ms ± 44.93 ms | 843 ms | 798 ms … 950 ms | 1430 ms | 5.4× ± 0.4 |
>
> — [github.com/Anikhet/prunecss/blob/ef647b1bb945b3b37666e9dedc3bc54855…](https://github.com/Anikhet/prunecss/blob/ef647b1bb945b3b37666e9dedc3bc54855f1e807/bench/results/2026-11-26-vm.md)

> | synthetic-small | prunecss | 6.02 ms ± 0.34 ms | 5.92 ms | 5.52 ms … 6.66 ms | 7.13 ms | 1.0× | | synthetic-small | purgecss | 147 ms ± 4.47 ms | 145 ms | 143 ms … 159 ms | 216 ms | 24.4× ± 1.6 |
>
> — [github.com/Anikhet/prunecss/blob/ef647b1bb945b3b37666e9dedc3bc54855…](https://github.com/Anikhet/prunecss/blob/ef647b1bb945b3b37666e9dedc3bc54855f1e807/bench/results/2026-11-26-vm.md)

> | synthetic-huge | prunecss | 631 ms ± 33.56 ms | 628 ms | 588 ms … 681 ms | 920 ms | 1.0× | | synthetic-huge | purgecss | 4421 ms ± 239 ms | 4275 ms | 4199 ms … 4807 ms | 6164 ms | 7.0× ± 0.5 |
>
> — [github.com/Anikhet/prunecss/blob/ef647b1bb945b3b37666e9dedc3bc54855…](https://github.com/Anikhet/prunecss/blob/ef647b1bb945b3b37666e9dedc3bc54855f1e807/bench/results/2026-11-26-vm.md)

> | `node -e "require('purgecss')"` | 63.75 ms ± 4.48 ms |
>
> — [github.com/Anikhet/prunecss/blob/ef647b1bb945b3b37666e9dedc3bc54855…](https://github.com/Anikhet/prunecss/blob/ef647b1bb945b3b37666e9dedc3bc54855f1e807/bench/results/2026-11-26-vm.md)

> | CPU | Intel(R) Xeon(R) Processor @ 2.10GHz, 4 logical CPUs (VM: KVM) |
>
> — [github.com/Anikhet/prunecss/blob/ef647b1bb945b3b37666e9dedc3bc54855…](https://github.com/Anikhet/prunecss/blob/ef647b1bb945b3b37666e9dedc3bc54855f1e807/bench/results/2026-11-26-vm.md)

> | purgecss | 9.1.0 | | node | v22.23.5 | | rustc | rustc 1.97.0 (2d8144b78 2026-07-07) |
>
> — [github.com/Anikhet/prunecss/blob/ef647b1bb945b3b37666e9dedc3bc54855…](https://github.com/Anikhet/prunecss/blob/ef647b1bb945b3b37666e9dedc3bc54855f1e807/bench/results/2026-11-26-vm.md)

> license = "MIT OR Apache-2.0"
>
> — [github.com/Anikhet/prunecss/blob/ef647b1bb945b3b37666e9dedc3bc54855…](https://github.com/Anikhet/prunecss/blob/ef647b1bb945b3b37666e9dedc3bc54855f1e807/Cargo.toml)

</details>
