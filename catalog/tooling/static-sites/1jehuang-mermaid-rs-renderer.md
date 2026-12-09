# mermaid-rs-renderer (mmdr, Mermaid to SVG without a browser)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Static site generators and docs builders](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Mermaid-to-SVG renderer in Rust; 48x to 973x faster than mermaid-cli per diagram, almost all of it by not launching Chromium.

| | |
|---|---|
| **Beats** | mermaid-cli 11.4.2 (mmdc), which renders through Puppeteer and headless Chromium |
| **Claimed result** | Wall time per diagram including process start-up and file I/O, mmdr vs mermaid-cli: flowchart 4.49 ms vs 1,971 ms (439x), class 4.67 vs 1,907 ms (408x), state 3.97 vs 1,968 ms (496x), sequence 2.71 vs 1,906 ms (704x); flowchart with 10 nodes 3.38 vs 1,910 ms (565x), 50 nodes 8.71 vs 2,018 ms (232x), 200 nodes 47.00 vs 2,276 ms (48x); best cases kanban 2.04 vs 1,985 ms (973x) and radar 1.98 vs 1,919 ms (968x). README headline: "100–1400x faster". |
| **Workload** | Render one Mermaid diagram file to SVG per process, for 24 diagram types and three flowchart sizes; mermaid-cli launches headless Chromium on every run. |
| **Metric** | time |
| **Hardware** | Intel Core Ultra 7 265V |
| **OS** | Linux 6.18.7 |
| **Toolchain** | rustc 1.93.0 (2026-01-19), mmdr v0.2.0; Node v25.2.1 with mermaid-cli 11.4.2 |
| **Measured** | 2026-02-07 |
| **Last commit** | 2026-09-06 |
| **Platforms** | Linux, macOS and Windows; installs through cargo, Homebrew, Scoop, AUR and Nix |
| **Install** | cargo install mermaid-rs-renderer |
| **Links** | [repository](https://github.com/1jehuang/mermaid-rs-renderer) · [documentation](https://docs.rs/mermaid-rs-renderer) · [benchmark](https://github.com/1jehuang/mermaid-rs-renderer/blob/3726ccbffe0e8032361eb9668694b24f77858060/docs/benchmarks.md) |

## Verdict

The per-diagram timings hold up as end-to-end CLI runs: about 2 to 9 ms for mmdr on typical diagrams (47 ms at 200 nodes) against 1.9 to 2.3 s for mermaid-cli. But nearly all of mermaid-cli's time is launching Chromium, which the project's notes say its numbers include, so the ratio measures start-up rather than rendering; at 200 nodes it falls to 48x, below the headline's "100–1400x", and the README says output does not yet match mermaid-cli in all cases.

**Why tier A:** First-party, but the comparison script (scripts/bench_compare.py) and fixtures are in the repository, and the benchmark doc states the date, version, rustc 1.93.0, Node 25.2.1, mermaid-cli version and CPU.

## Use it when

- Rendering many Mermaid diagrams in CI or a docs build, where each mermaid-cli call costs about two seconds of browser start-up
- Environments where installing Chromium and Node.js is not possible or wanted
- Live previews in editors, where a 2 to 8 ms render is interactive

## Skip it when

- Pixel-for-pixel parity with mermaid.js output matters: the README says visual output may not yet match mermaid-cli
- Large diagrams in a long-running process that already hosts mermaid.js, where browser start-up is paid once and the gap narrows (48x at 200 nodes even with start-up)

## How it is fast

It parses Mermaid syntax and lays out and draws SVG natively, so a render is one small process with no Node.js, Puppeteer or browser. mermaid-cli starts a headless Chromium for each diagram, which costs about two seconds before any layout happens; mmdr also caches font metrics between runs, and --fastText skips the font database.

## What it costs

- A reimplementation of Mermaid layout and rendering, so new Mermaid features and edge cases lag mermaid.js

## Problems with the evidence

- Every mermaid-cli run includes launching headless Chromium; rendering many diagrams in one browser session was not measured
- The headline "100–1400x" range is wider than the tables: the 200-node flowchart is 48x and the fastest default-mode case 973x
- Output quality is not compared; the README calls the project early-stage
- First-party; one laptop; no independent benchmark found

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-08</summary>

> Date: February 7, 2026 (v0.2.0)
>
> — [github.com/1jehuang/mermaid-rs-renderer/blob/3726ccbffe0e8032361eb9…](https://github.com/1jehuang/mermaid-rs-renderer/blob/3726ccbffe0e8032361eb9668694b24f77858060/docs/benchmarks.md)

> - Rust: `rustc 1.93.0 (254b59607 2026-01-19)` - Node: `v25.2.1` - Mermaid CLI: `mermaid-cli 11.4.2 via Puppeteer/Chromium` - CPU: Intel Core Ultra 7 265V
>
> — [github.com/1jehuang/mermaid-rs-renderer/blob/3726ccbffe0e8032361eb9…](https://github.com/1jehuang/mermaid-rs-renderer/blob/3726ccbffe0e8032361eb9668694b24f77858060/docs/benchmarks.md)

> | Flowchart | 4.49 ms | 1,971 ms | **439x** | | Class | 4.67 ms | 1,907 ms | **408x** | | State | 3.97 ms | 1,968 ms | **496x** | | Sequence | 2.71 ms | 1,906 ms | **704x** |
>
> — [github.com/1jehuang/mermaid-rs-renderer/blob/3726ccbffe0e8032361eb9…](https://github.com/1jehuang/mermaid-rs-renderer/blob/3726ccbffe0e8032361eb9668694b24f77858060/docs/benchmarks.md)

> | Flowchart (small) | 3.38 ms | 1,910 ms | 565x | | Flowchart (medium) | 8.71 ms | 2,018 ms | 232x | | Flowchart (large) | 47.00 ms | 2,276 ms | 48x |
>
> — [github.com/1jehuang/mermaid-rs-renderer/blob/3726ccbffe0e8032361eb9…](https://github.com/1jehuang/mermaid-rs-renderer/blob/3726ccbffe0e8032361eb9668694b24f77858060/docs/benchmarks.md)

> | Kanban | 2.04 ms | 1,985 ms | 973x |
>
> — [github.com/1jehuang/mermaid-rs-renderer/blob/3726ccbffe0e8032361eb9…](https://github.com/1jehuang/mermaid-rs-renderer/blob/3726ccbffe0e8032361eb9668694b24f77858060/docs/benchmarks.md)

> | Radar | 1.98 ms | 1,919 ms | 968x |
>
> — [github.com/1jehuang/mermaid-rs-renderer/blob/3726ccbffe0e8032361eb9…](https://github.com/1jehuang/mermaid-rs-renderer/blob/3726ccbffe0e8032361eb9668694b24f77858060/docs/benchmarks.md)

> - These runs include process startup and file I/O. - Mermaid CLI time includes headless Chromium launch.
>
> — [github.com/1jehuang/mermaid-rs-renderer/blob/3726ccbffe0e8032361eb9…](https://github.com/1jehuang/mermaid-rs-renderer/blob/3726ccbffe0e8032361eb9668694b24f77858060/docs/benchmarks.md)

> > **Note:** This library is under active early development. Visual output quality is improving rapidly but may not yet match mermaid-cli in all cases. Bug reports and PRs are welcome.
>
> — [github.com/1jehuang/mermaid-rs-renderer/blob/3726ccbffe0e8032361eb9…](https://github.com/1jehuang/mermaid-rs-renderer/blob/3726ccbffe0e8032361eb9668694b24f77858060/README.md)

> mmdr renders diagrams **100–1400x faster** than mermaid-cli by eliminating browser overhead.
>
> — [github.com/1jehuang/mermaid-rs-renderer/blob/3726ccbffe0e8032361eb9…](https://github.com/1jehuang/mermaid-rs-renderer/blob/3726ccbffe0e8032361eb9668694b24f77858060/README.md)

> <sub>Tested on Intel Core Ultra 7 265V, Linux 6.18.7 | mermaid-cli 11.4.2 via Puppeteer/Chromium</sub>
>
> — [github.com/1jehuang/mermaid-rs-renderer/blob/3726ccbffe0e8032361eb9…](https://github.com/1jehuang/mermaid-rs-renderer/blob/3726ccbffe0e8032361eb9668694b24f77858060/README.md)

> | Diagram | Nodes | mmdr | mermaid-cli | Speedup | |:--------|------:|-----:|------------:|--------:| | flowchart (small) | 10 | 3.38 ms | 1,910 ms | 565x | | flowchart (medium) | 50 | 8.71 ms | 2,018 ms | 232x | | flowchart (large) | 200 | 47.00 ms | 2,276 ms | 48x |
>
> — [github.com/1jehuang/mermaid-rs-renderer/blob/3726ccbffe0e8032361eb9…](https://github.com/1jehuang/mermaid-rs-renderer/blob/3726ccbffe0e8032361eb9668694b24f77858060/README.md)

> The speedup advantage decreases for very large diagrams as actual layout computation becomes more significant relative to browser startup overhead. The 200-node case above is still **48x faster** in this measurement.
>
> — [github.com/1jehuang/mermaid-rs-renderer/blob/3726ccbffe0e8032361eb9…](https://github.com/1jehuang/mermaid-rs-renderer/blob/3726ccbffe0e8032361eb9668694b24f77858060/README.md)

> The official `mermaid-cli` spawns a **headless Chromium browser** for every diagram, adding 2-3 seconds of startup overhead.
>
> — [github.com/1jehuang/mermaid-rs-renderer/blob/3726ccbffe0e8032361eb9…](https://github.com/1jehuang/mermaid-rs-renderer/blob/3726ccbffe0e8032361eb9668694b24f77858060/README.md)

</details>
