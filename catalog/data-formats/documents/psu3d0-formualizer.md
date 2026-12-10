# Formualizer (spreadsheet formula engine)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Documents, PDF and office formats](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Rust xlsx formula engine that loads and calculates workbooks in about a fifth of LibreOffice Calc's time, mostly by grouping copied formulas and indexing lookups; slower on sheets of unique formulas.

| | |
|---|---|
| **Beats** | LibreOffice Calc 24.2 run headless over UNO, the usual open-source way to load an xlsx and calculate its formulas from code |
| **Claimed result** | README (Formualizer 0.13.0 vs LibreOffice 24.2, load plus first calculation, median of 3): 0.184× overall (geometric mean), faster in 50 of 52; product lookups 53.2 s vs 0.22 s (244× faster), sales report joins 19.7 s vs 0.33 s (61× faster), Enron cash-flow forecast 1.57 s vs 0.06 s (26× faster), COUNTIFS summary 6.11 s vs 0.22 s (28× faster), SUMIFS revenue rollup 4.46 s vs 0.41 s (11× faster), 100,000-row running balance 525 ms vs 193 ms (2.7× faster), 100,000 copied formulas 550 ms vs 239 ms (2.3× faster); LibreOffice 1.2× and 2.6× faster on the two exceptions. Earlier run of 0.10 (same machine, interleaved): load plus first calculation 0.24 and calculation alone 0.44 of LibreOffice's time (geomean), faster on calculation in 31 of 52; lookup_index_match_dense_50k calculation alone 26,322 → 42 ms; irregular-100000 (every formula unique) LibreOffice 1.47× faster end to end. Million-formula generated model: 0.26 seconds to calculate after a 2.58-second load, 48 ms to recalculate one input edit (first-party, no LibreOffice comparison). |
| **Workload** | Load an xlsx and calculate every formula in a fresh workbook: 23 generated shapes (4k to 100k formulas, such as a formula filled down 100,000 rows or a running balance), 17 synthetic lookup and aggregation workbooks (INDEX/MATCH over a 50,000-row table, COUNTIFS and SUMIFS over 100,000 rows), 2 generated finance and operations models and 10 workbooks from the Enron spreadsheet corpus. Formualizer runs one fresh process per sample; LibreOffice runs headless with a warm listener whose startup is excluded, threaded formula-group calculation on and OpenCL off. Median of 3. |
| **Metric** | time (load plus first full calculation; calculation alone in the 0.10 run) |
| **Hardware** | AMD Ryzen 9 3900XT (12 cores, 24 threads; the page says 24-core), shared with other workloads |
| **OS** | Linux 6.17 |
| **Toolchain** | Formualizer 0.13.0 native release build (README table), 0.10 at 8e31151c (detailed run); LibreOffice Calc 24.2.7.2; Rust compiler version not stated |
| **Measured** | 2026-10-25 |
| **Last commit** | 2026-12-07 |
| **Platforms** | Rust crate; Python wheels (including Pyodide) and a WASM build for browsers, Node and edge runtimes |
| **Install** | cargo add formualizer (or pip install formualizer; npm i formualizer) |
| **Links** | [repository](https://github.com/psu3d0/formualizer) · [documentation](https://docs.rs/formualizer) · [benchmark](https://github.com/psu3d0/formualizer/blob/a8bd12daa24f9dc6b4d7e265ed25d77e09c2c6a5/README.md) |

## Verdict

The README's load-plus-first-calculation table holds up as reported: 0.184x LibreOffice's time across 52 workbooks (geometric mean), faster in 50, with 244x on 20,000 INDEX/MATCH lookups and 2.3x on 100,000 copied formulas. The large ratios come from formula-family grouping and per-run lookup indexes, not a faster interpreter: in the 0.10 run, calculation alone was 0.44x LibreOffice's time and LibreOffice was faster on calculation in 21 of 52 cases, and on workbooks of unique formulas (1.2x to 2.6x in the current README). The banner's 'fastest open-source spreadsheet engine' is not measured: the repository has IronCalc and HyperFormula adapters but publishes no results against them, and the current LibreOffice column is a saved baseline from a month earlier rather than an interleaved run.

**Why tier C:** First-party. The workloads are described, the benchmark harness is in the repository and the 0.10 run names the CPU and kernel, but the LibreOffice driver is not in the repository, no Rust toolchain is stated, the machine was shared with other workloads, and the current README compares a fresh Formualizer run with a saved LibreOffice baseline.

## Use it when

- You recalculate xlsx models from a server, script or agent and currently drive LibreOffice headless or Excel over COM
- Workbooks are dominated by filled-down formulas, INDEX/MATCH or VLOOKUP joins, or SUMIFS/COUNTIFS reports
- You change a few inputs and recalculate repeatedly: incremental recalculation touches only dependent cells

## Skip it when

- Most formulas in the workbook are unique (hand-built financial models): LibreOffice was 1.2x to 2.6x faster on such workbooks, and faster on calculation alone for several Enron models
- You need exact parity with a full office suite's function set, charts or macros rather than a library's 400+ functions

## How it is fast

A formula filled down a column is stored as one template and one dependency node and evaluated in one pass over typed Apache Arrow columns, instead of as 100,000 separate formulas. A column of VLOOKUP, INDEX/MATCH, SUMIFS or COUNTIFS over the same range builds one index for the whole run rather than scanning the table once per row, which is where the 244x and 61x lookup results come from. Dependencies are tracked by region, so an edit recalculates only the cells that read it.

## What it costs

- Formulas that differ only by a literal are not grouped (fanout_100k was 1.18x slower than LibreOffice in the 0.10 run)
- An embedded engine reproduces Excel semantics function by function; in the 0.10 run its values differed from LibreOffice's on 64 cells in 5 Enron workbooks, so check outputs on your own models

## Problems with the evidence

- First-party numbers on a shared desktop machine; the maintainers treat single-workbook ratios within about ±10% as noise
- The README's LibreOffice column is a saved baseline from September 29, 2026, compared with Formualizer runs from October 25, not an interleaved A/B
- Load plus first calculation counts xlsx import on both sides; calculation alone, measured only in the 0.10 run, narrows the gap to 0.44x overall
- LibreOffice's listener startup is excluded while Formualizer is a fresh process per sample, which favours LibreOffice
- The repository has IronCalc and HyperFormula benchmark adapters but publishes no results against them, so 'fastest open-source spreadsheet engine' is unmeasured
- The only outside run, by the author of the competing xlstream evaluator on 2026-05-13 (Intel i9-10910, 128 GB RAM), had formualizer 0.5.6 take 2 h 8 min and 11,322 MB to evaluate a 100,000-row sheet with 30 formula columns, against 31.9 s and 2,081 MB for LibreOffice 26.2; that release is eight minor versions older than the 0.13.0 in the README, so it does not test the current numbers.

## Evidence

<details>
<summary>19 quotes from the sources, checked 2026-12-10</summary>

> **Across all 52 workbooks and workloads, Formualizer takes about a fifth of the time and is faster in 50.** The overall time ratio is 0.184× (geometric mean). Native release measurements are from October 25, 2026; the saved LibreOffice baseline is from September 29.
>
> — [github.com/psu3d0/formualizer/blob/a8bd12daa24f9dc6b4d7e265ed25d77e…](https://github.com/psu3d0/formualizer/blob/a8bd12daa24f9dc6b4d7e265ed25d77e09c2c6a5/README.md)

> Load an `.xlsx` and calculate every formula in a fresh workbook. **Formualizer 0.13.0 versus LibreOffice Calc 24.2**, the usual open-source way to do this, on the same shared 24-thread Linux machine, median of 3 runs.
>
> — [github.com/psu3d0/formualizer/blob/a8bd12daa24f9dc6b4d7e265ed25d77e…](https://github.com/psu3d0/formualizer/blob/a8bd12daa24f9dc6b4d7e265ed25d77e09c2c6a5/README.md)

> | Product lookups <sup>[1]</sup> | 53.2 s | **0.22 s** | **244× faster** | | Sales report joins <sup>[2]</sup> | 19.7 s | **0.33 s** | **61× faster** | | Enron cash-flow forecast <sup>[3]</sup> | 1.57 s | **0.06 s** | **26× faster** | | Multi-criteria summary report <sup>[4]</sup> | 6.11 s | **0.22 s** | **28× faster** | | Revenue rollup <sup>[5]</sup> | 4.46 s | **0.41 s** | **11× faster** |
>
> — [github.com/psu3d0/formualizer/blob/a8bd12daa24f9dc6b4d7e265ed25d77e…](https://github.com/psu3d0/formualizer/blob/a8bd12daa24f9dc6b4d7e265ed25d77e09c2c6a5/README.md)

> | 100,000-row running balance <sup>[8]</sup> | 525 ms | **193 ms** | **2.7× faster** | | 100,000 copied formulas <sup>[9]</sup> | 550 ms | **239 ms** | **2.3× faster** |
>
> — [github.com/psu3d0/formualizer/blob/a8bd12daa24f9dc6b4d7e265ed25d77e…](https://github.com/psu3d0/formualizer/blob/a8bd12daa24f9dc6b4d7e265ed25d77e09c2c6a5/README.md)

> 1. 20,000 query rows, each with two `INDEX`/`MATCH` lookups of a product key in a 50,000-row table.
>
> — [github.com/psu3d0/formualizer/blob/a8bd12daa24f9dc6b4d7e265ed25d77e…](https://github.com/psu3d0/formualizer/blob/a8bd12daa24f9dc6b4d7e265ed25d77e09c2c6a5/README.md)

> The two exceptions are the 100,000-unique-formula witness and one Enron financial model (`Mesa_Model_1_19_01`), where LibreOffice is 1.2× and 2.6× faster, respectively.
>
> — [github.com/psu3d0/formualizer/blob/a8bd12daa24f9dc6b4d7e265ed25d77e…](https://github.com/psu3d0/formualizer/blob/a8bd12daa24f9dc6b4d7e265ed25d77e09c2c6a5/README.md)

> The generated million-formula financial model calculated in 0.26 seconds after a separate 2.58-second load; changing one input and recalculating took 48 ms
>
> — [github.com/psu3d0/formualizer/blob/a8bd12daa24f9dc6b4d7e265ed25d77e…](https://github.com/psu3d0/formualizer/blob/a8bd12daa24f9dc6b4d7e265ed25d77e09c2c6a5/README.md)

> LibreOffice runs headless with threaded calculation and OpenCL off; listener startup is excluded, and import may itself calculate uncached formulas. Filesystem caches are warm. This is a fresh native run against a saved baseline, not a newly interleaved A/B.
>
> — [github.com/psu3d0/formualizer/blob/a8bd12daa24f9dc6b4d7e265ed25d77e…](https://github.com/psu3d0/formualizer/blob/a8bd12daa24f9dc6b4d7e265ed25d77e09c2c6a5/README.md)

> - **Machine:** a shared 24-core AMD Ryzen 9 3900XT under Linux 6.17, with other workloads running.
>
> — [github.com/psu3d0/formualizer/blob/a8bd12daa24f9dc6b4d7e265ed25d77e…](https://github.com/psu3d0/formualizer/blob/a8bd12daa24f9dc6b4d7e265ed25d77e09c2c6a5/benchmarks/0.10-vs-0.9.3.md)

> - **Builds:** release builds of 0.9.3 (`362becff`) and 0.10 (`main` at the Program 3 merge, `8e31151c`).
>
> — [github.com/psu3d0/formualizer/blob/a8bd12daa24f9dc6b4d7e265ed25d77e…](https://github.com/psu3d0/formualizer/blob/a8bd12daa24f9dc6b4d7e265ed25d77e09c2c6a5/benchmarks/0.10-vs-0.9.3.md)

> LibreOffice Calc 24.2.7.2, headless over UNO, threaded formula-group calculation, OpenCL off.
>
> — [github.com/psu3d0/formualizer/blob/a8bd12daa24f9dc6b4d7e265ed25d77e…](https://github.com/psu3d0/formualizer/blob/a8bd12daa24f9dc6b4d7e265ed25d77e09c2c6a5/benchmarks/0.10-vs-0.9.3.md)

> | all (52) | 0.24 | | 0.44 | 48 | 31 |
>
> — [github.com/psu3d0/formualizer/blob/a8bd12daa24f9dc6b4d7e265ed25d77e…](https://github.com/psu3d0/formualizer/blob/a8bd12daa24f9dc6b4d7e265ed25d77e09c2c6a5/benchmarks/0.10-vs-0.9.3.md)

> | `lookup_index_match_dense_50k` | 53,433 → 346 | 26,322 → 42 |
>
> — [github.com/psu3d0/formualizer/blob/a8bd12daa24f9dc6b4d7e265ed25d77e…](https://github.com/psu3d0/formualizer/blob/a8bd12daa24f9dc6b4d7e265ed25d77e09c2c6a5/benchmarks/0.10-vs-0.9.3.md)

> - `irregular-100000` (1.47×) and `irregular-16384` (1.09×): every formula is unique, so nothing is shared, and LibreOffice's compiled token interpreter beats Formualizer's per-cell evaluation. - `fanout_100k` (1.18×): 100k formulas that differ only by a literal, which Formualizer does not group.
>
> — [github.com/psu3d0/formualizer/blob/a8bd12daa24f9dc6b4d7e265ed25d77e…](https://github.com/psu3d0/formualizer/blob/a8bd12daa24f9dc6b4d7e265ed25d77e09c2c6a5/benchmarks/0.10-vs-0.9.3.md)

> runs `core_comparative` across `formualizer_rust_native`, `ironcalc_rust_native`, and `hyperformula_node`
>
> — [github.com/psu3d0/formualizer/blob/a8bd12daa24f9dc6b4d7e265ed25d77e…](https://github.com/psu3d0/formualizer/blob/a8bd12daa24f9dc6b4d7e265ed25d77e09c2c6a5/benchmarks/reporting.md)

> version = "0.17.0"
>
> — [github.com/psu3d0/formualizer/blob/a8bd12daa24f9dc6b4d7e265ed25d77e…](https://github.com/psu3d0/formualizer/blob/a8bd12daa24f9dc6b4d7e265ed25d77e09c2c6a5/crates/formualizer/Cargo.toml)

> Measured 2026-05-13 on 100k rows × 50 cols (20 data + 30 formula). Intel i9-10910, 128 GB RAM.
>
> — [github.com/cilladev/xlstream/blob/6348ada7a02c680d8f0fafa4498996904…](https://github.com/cilladev/xlstream/blob/6348ada7a02c680d8f0fafa44989969043cf84f4/docs/brief.md)

> | LibreOffice | 26.2 | 31.9s | 2,081 MB | Graph |
>
> — [github.com/cilladev/xlstream/blob/6348ada7a02c680d8f0fafa4498996904…](https://github.com/cilladev/xlstream/blob/6348ada7a02c680d8f0fafa44989969043cf84f4/docs/brief.md)

> | formualizer | 0.5.6 | 2h 8m | 11,322 MB | Full dependency graph |
>
> — [github.com/cilladev/xlstream/blob/6348ada7a02c680d8f0fafa4498996904…](https://github.com/cilladev/xlstream/blob/6348ada7a02c680d8f0fafa44989969043cf84f4/docs/brief.md)

</details>
