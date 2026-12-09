# crabrl (XBRL parser, against Arelle)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Parsers and CSV](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `AGPL-3.0` · 🟡 stale

> Fast XBRL fact parser whose 50-150x over Arelle includes Python start-up; the marginal parsing gap is about 45x for a parser that does far less than Arelle.

| | |
|---|---|
| **Beats** | Arelle 2.17.4, the Python XBRL processor, loading the instance through its ModelManager |
| **Claimed result** | Synthetic files, whole-process time: 10 facts 1.1 ms vs 164 ms (150x); 1K facts 1.7 ms vs 184 ms (108x); 100K facts 57 ms vs 2,672 ms (47x) |
| **Workload** | Parsing synthetic XBRL instance documents of 10 to 100,000 facts, each run as a separate process |
| **Metric** | wall time of a subprocess (median of 5) |
| **Measured** | 2025-08 |
| **Last commit** | 2025-08-17 |
| **Platforms** | Any Rust target; CLI and library |
| **Install** | cargo install crabrl |
| **Links** | [repository](https://github.com/stefanoamorelli/crabrl) · [documentation](https://docs.rs/crabrl) · [benchmark](https://github.com/stefanoamorelli/crabrl/blob/93dda40e145d6c8fb98505fcb70e46f7fbbecdcf/README.md) |

## Verdict

The 50-150x figures time each tool as a fresh process: Arelle's 164 ms for a 10-fact file is Python start-up, Arelle import and controller set-up, which is why the ratio falls from 150x to 47x as files grow. Subtracting that fixed cost, going from 10 to 100,000 facts costs Arelle about 2,508 ms and crabrl about 56 ms, still roughly 45x (derived from page data). Arelle also builds a full XBRL model where crabrl only parses facts, contexts and units, and the comparison uses synthetic files.

**Why tier C:** First-party; the Python comparison script is public, but no hardware is stated, inputs are synthetic and both sides are timed as whole processes including start-up.

## Use it when

- Bulk extraction of facts from many SEC filings where Arelle's validation is not needed

## Skip it when

- You need taxonomy loading, calculation or formula validation (Arelle)
- AGPL-3.0 is not acceptable

## How it is fast

A native binary using quick-xml with borrowed string slices, memory-mapped input, ahash maps, mimalloc and optional rayon parallelism, extracting facts, contexts and units without loading taxonomies or building Arelle's full DTS model.

## What it costs

- Partial XBRL support compared with a full processor

## Problems with the evidence

- Whole-process timings include Python start-up
- Synthetic inputs; no hardware stated
- Crabrl does much less work than Arelle

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> Performance comparison with [Arelle](https://arelle.org/) v2.17.4 (Python-based XBRL processor with full specification support):
>
> — [github.com/stefanoamorelli/crabrl/blob/93dda40e145d6c8fb98505fcb70e…](https://github.com/stefanoamorelli/crabrl/blob/93dda40e145d6c8fb98505fcb70e46f7fbbecdcf/README.md)

> | Tiny      | 10    | 1.1 ms | 164 ms | 150x | | Small     | 100   | 1.4 ms | 168 ms | 119x | | Medium    | 1K    | 1.7 ms | 184 ms | 108x | | Large     | 10K   | 6.1 ms | 351 ms | 58x  | | Huge      | 100K  | 57 ms  | 2,672 ms | 47x |
>
> — [github.com/stefanoamorelli/crabrl/blob/93dda40e145d6c8fb98505fcb70e…](https://github.com/stefanoamorelli/crabrl/blob/93dda40e145d6c8fb98505fcb70e46f7fbbecdcf/README.md)

> # Run Arelle in subprocess to isolate memory         result = subprocess.run([             sys.executable, "-c",
>
> — [github.com/stefanoamorelli/crabrl/blob/93dda40e145d6c8fb98505fcb70e…](https://github.com/stefanoamorelli/crabrl/blob/93dda40e145d6c8fb98505fcb70e46f7fbbecdcf/benchmarks/compare_performance.py)

> controller = Cntlr.Cntlr(logFileName=None) controller.webCache.workOffline = True modelManager = ModelManager.initialize(controller)
>
> — [github.com/stefanoamorelli/crabrl/blob/93dda40e145d6c8fb98505fcb70e…](https://github.com/stefanoamorelli/crabrl/blob/93dda40e145d6c8fb98505fcb70e46f7fbbecdcf/benchmarks/compare_performance.py)

> "../target/release/examples/benchmark_single",
>
> — [github.com/stefanoamorelli/crabrl/blob/93dda40e145d6c8fb98505fcb70e…](https://github.com/stefanoamorelli/crabrl/blob/93dda40e145d6c8fb98505fcb70e46f7fbbecdcf/benchmarks/compare_performance.py)

</details>
