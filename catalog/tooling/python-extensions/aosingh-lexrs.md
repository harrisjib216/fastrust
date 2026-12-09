# lexrs / pylexrs (Trie and DAWG in Rust, successor to lexpy)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (PyO3 bindings)` · `MIT` · 🟢 active

> Rust Trie/DAWG with a lexpy-compatible Python API; its own benchmark shows 1.6-4x over lexpy from Python for builds and lookups, not the 10-100x the README promises.

| | |
|---|---|
| **Beats** | lexpy (the same author's pure-Python Trie and DAWG) |
| **Claimed result** | README: '10–100× faster insertion and search'. Genome benchmark, lexpy vs pylexrs vs lexrs (direct Rust): Trie build 9.07 s / 2.29 s / 471.9 ms; DAWG build 11.91 s / 7.18 s / 2.10 s; Read classification 305.8 ms / 193.0 ms / 124.3 ms; Error correct d=1 1.45 s / 53.7 ms / 38.6 ms; Full pipeline 28.18 s / 12.96 s / 4.51 s |
| **Workload** | k-mer indexing (k=31, about 208,000 unique k-mers from 5,000 simulated 150 bp reads) and queries: prefix lookup, membership, Levenshtein-distance search, wildcard search, full enumeration |
| **Metric** | Wall-clock time per scenario |
| **Hardware** | Apple Silicon Mac |
| **OS** | macOS |
| **Toolchain** | Python 3.12 |
| **Measured** | 2026-06-13 |
| **Last commit** | 2026-06-21 |
| **Platforms** | CPython wheels (pylexrs); Rust crate |
| **Install** | pip install pylexrs |
| **Links** | [repository](https://github.com/aosingh/lexrs) · [documentation](https://aosingh.github.io/lexrs/) · [benchmark](https://github.com/aosingh/lexrs/blob/1fc61f2678c90fc2e13f8e7997c881ec126b9413/BENCHMARK.md) |

## Verdict

The README promises 10-100x faster insertion and search, but the author's own genome benchmark shows that range only for the Rust library called directly. Through the Python binding (pylexrs) the gains over lexpy are 4.0x for Trie build, 1.7x for DAWG build, 1.6x for read classification and 2.2x for the full pipeline (derived from page data), with the largest, about 27x, on fuzzy error-correction search; the benchmark page itself puts the PyO3 boundary cost at 6-11x per call.

**Why tier C:** First-party benchmark scripts in the repository and the Python version stated, but the machine is only 'Apple Silicon Mac' and no rustc version is given.

## Use it when

- Fuzzy (edit-distance) search over a large lexicon from Python, the case with the largest gain
- Rust programs that want a Trie or DAWG with wildcard and edit-distance search

## Skip it when

- Many tiny calls from Python without the batch APIs: the boundary cost can make pylexrs slower than lexpy
- DAWG-heavy builds, where the gain is under 2x from Python

## How it is fast

Nodes live in compact Rust structures instead of a Python dict per node, and traversals such as the Levenshtein search run their DP inner loop natively; batch_* methods cross the PyO3 boundary once per list and use rayon.

## What it costs

- Binary wheel dependency
- Per-call PyO3 overhead the author measures at 6-11x

## Problems with the evidence

- The 10-100x headline matches the direct Rust numbers, not the Python package
- The page's note says the table reflects the sequential API while its analysis cites batch-API numbers
- Machine only described as an Apple Silicon Mac

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> It exposes the same API while delivering 10–100× faster insertion and search by moving the core data structures to Rust.
>
> — [github.com/aosingh/lexrs/blob/1fc61f2678c90fc2e13f8e7997c881ec126b9…](https://github.com/aosingh/lexrs/blob/1fc61f2678c90fc2e13f8e7997c881ec126b9413/README.md)

> Trie build                9.07 s      2.29 s      471.9 ms        19.2x          4.9x
>
> — [github.com/aosingh/lexrs/blob/1fc61f2678c90fc2e13f8e7997c881ec126b9…](https://github.com/aosingh/lexrs/blob/1fc61f2678c90fc2e13f8e7997c881ec126b9413/BENCHMARK.md)

> DAWG build               11.91 s      7.18 s        2.10 s         5.7x          3.4x
>
> — [github.com/aosingh/lexrs/blob/1fc61f2678c90fc2e13f8e7997c881ec126b9…](https://github.com/aosingh/lexrs/blob/1fc61f2678c90fc2e13f8e7997c881ec126b9413/BENCHMARK.md)

> Read classification     305.8 ms    193.0 ms      124.3 ms         2.5x          1.6x
>
> — [github.com/aosingh/lexrs/blob/1fc61f2678c90fc2e13f8e7997c881ec126b9…](https://github.com/aosingh/lexrs/blob/1fc61f2678c90fc2e13f8e7997c881ec126b9413/BENCHMARK.md)

> Error correct  d=1        1.45 s     53.7 ms       38.6 ms        37.6x          1.4x
>
> — [github.com/aosingh/lexrs/blob/1fc61f2678c90fc2e13f8e7997c881ec126b9…](https://github.com/aosingh/lexrs/blob/1fc61f2678c90fc2e13f8e7997c881ec126b9413/BENCHMARK.md)

> Full pipeline            28.18 s     12.96 s        4.51 s         6.2x          2.9x
>
> — [github.com/aosingh/lexrs/blob/1fc61f2678c90fc2e13f8e7997c881ec126b9…](https://github.com/aosingh/lexrs/blob/1fc61f2678c90fc2e13f8e7997c881ec126b9413/BENCHMARK.md)

> | Platform | Apple Silicon Mac, Python 3.12 |
>
> — [github.com/aosingh/lexrs/blob/1fc61f2678c90fc2e13f8e7997c881ec126b9…](https://github.com/aosingh/lexrs/blob/1fc61f2678c90fc2e13f8e7997c881ec126b9413/BENCHMARK.md)

> **The PyO3 tax is 6–11x per call.**
>
> — [github.com/aosingh/lexrs/blob/1fc61f2678c90fc2e13f8e7997c881ec126b9…](https://github.com/aosingh/lexrs/blob/1fc61f2678c90fc2e13f8e7997c881ec126b9413/BENCHMARK.md)

</details>
