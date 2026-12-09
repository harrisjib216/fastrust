# Univo (local duplicate-record detection for Python, Rust core)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (PyO3 bindings)` · `MIT` · 🟢 active

> Rust-backed duplicate finder for Python: deduplicates 100,000 names in 4.5 s vs 8 s for SemHash, with exact rather than approximate search and less memory.

| | |
|---|---|
| **Beats** | SemHash 0.5.0 (MinishLab's Python semantic deduplication over an approximate usearch index), run with the same static embedding model |
| **Claimed result** | Semantic deduplication of synthetic company names vs SemHash 0.5.0: 100,000 names 4.4–4.6 s and 197 MiB vs 7.8–8.3 s and 489 MiB; 10,000 names 0.09 s vs 1.01–1.03 s (wall time including import and model load) |
| **Workload** | benchmarks/comparison/scale.py: deduplicate synthetic company names in one partition (one in ten repeats an earlier name with a typo) at each tool's default threshold, on every core, wall time including import and model load |
| **Metric** | wall time and peak memory |
| **Hardware** | Apple M2 (4 performance + 4 efficiency cores), 16 GiB |
| **OS** | macOS 27.0 |
| **Toolchain** | CPython 3.14.7 (Univo 1.0.2 code) and 3.12.14 (SemHash 0.5.0), release wheels |
| **Measured** | 2026-11 |
| **Last commit** | 2026-11-25 |
| **Platforms** | Python wheels |
| **Install** | pip install univo |
| **Links** | [repository](https://github.com/leopoldch/univo) · [documentation](https://leopoldch.github.io/univo/) · [benchmark](https://github.com/leopoldch/univo/blob/e3153688e02be27c33297fee4c208cd3920bfd23/docs/benchmarks.md) |

## Verdict

Deduplicating 100,000 synthetic company names took 4.4-4.6 s and 197 MiB against SemHash's 7.8-8.3 s and 489 MiB, even though Univo's search is exhaustive and SemHash's approximate; at 10,000 names it was 0.09 s against about 1 s, a gap that is mostly import and model loading. The two tools use different thresholds and remove different numbers of records, so the comparison is of cost, not quality, as the page says.

**Why tier A:** First-party, but scripts and raw JSONL results are in the repository, and the machine, OS, CPython versions, alternating A B B A run order and two runs per size are stated.

## Use it when

- Checking records for duplicates in-process, one at a time or in batches, without a server
- Small installs: 4 MiB in one package

## Skip it when

- Datasets too large for an exhaustive all-pairs scan within one partition
- You need automatic merging: on names alone neither tool is precise enough

## How it is fast

Embeds records with a static int8 model run by its own Rust tokenizer and encoder (0.92 us per name), then scans all pairs in native code across cores; the lexical mode uses trigram candidates and no model.

## What it costs

- Exact search cost grows with the partition size

## Problems with the evidence

- First-party
- Different thresholds; the tools remove different numbers of records
- Different CPython versions for the two tools

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> **Machine.** Apple M2 (4 performance and 4 efficiency cores), 16 GiB, macOS 27.0, CPython 3.14.7 for Univo and 3.12.14 for SemHash, release wheels installed outside the source tree.
>
> — [github.com/leopoldch/univo/blob/e3153688e02be27c33297fee4c208cd3920…](https://github.com/leopoldch/univo/blob/e3153688e02be27c33297fee4c208cd3920bfd23/docs/benchmarks.md)

> Wall time includes importing the tool and loading the model.
>
> — [github.com/leopoldch/univo/blob/e3153688e02be27c33297fee4c208cd3920…](https://github.com/leopoldch/univo/blob/e3153688e02be27c33297fee4c208cd3920bfd23/docs/benchmarks.md)

> | 10,000 | **0.09 s**, 66 MiB | 0.19 s, 155 MiB | 1.01–1.03 s, 156 MiB |
>
> — [github.com/leopoldch/univo/blob/e3153688e02be27c33297fee4c208cd3920…](https://github.com/leopoldch/univo/blob/e3153688e02be27c33297fee4c208cd3920bfd23/docs/benchmarks.md)

> | 100,000 | **4.4–4.6 s**, 197 MiB | 4.9–5.0 s, 263 MiB | 7.8–8.3 s, 489 MiB |
>
> — [github.com/leopoldch/univo/blob/e3153688e02be27c33297fee4c208cd3920…](https://github.com/leopoldch/univo/blob/e3153688e02be27c33297fee4c208cd3920bfd23/docs/benchmarks.md)

> Univo's search is exhaustive and returns every pair above the threshold. SemHash uses an approximate usearch index.
>
> — [github.com/leopoldch/univo/blob/e3153688e02be27c33297fee4c208cd3920…](https://github.com/leopoldch/univo/blob/e3153688e02be27c33297fee4c208cd3920bfd23/docs/benchmarks.md)

> They remove different numbers of records (6,305 and 4,122 at 100,000), so this compares cost, not quality.
>
> — [github.com/leopoldch/univo/blob/e3153688e02be27c33297fee4c208cd3920…](https://github.com/leopoldch/univo/blob/e3153688e02be27c33297fee4c208cd3920bfd23/docs/benchmarks.md)

</details>
