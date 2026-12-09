# grfmite-rs (Generic Repeat Finder MITE detection)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `GPL-3.0` · 🟢 active

> Rust port of Generic Repeat Finder's MITE mode with byte-identical output; 44-54x faster single-threaded on repeat-dense fragments.

| | |
|---|---|
| **Beats** | Generic Repeat Finder (genericrepeatfinder 1.0.2, C++) grf-main -c 1 MITE mode plus grf-filter, as used by TIR-Learner |
| **Claimed result** | Single-threaded, 512 kbp fragments: NC_081189.1 30.7 s vs 0.7 s (43.9×), NC_081190.1 40.6 s vs 0.9 s (45.1×), NC_081234.1 92.5 s vs 1.7 s (54.4×). Whole ~2 Gbp genome: worst straggler chunk 95 s → 14 s with -t 20. |
| **Workload** | Detection of terminal-inverted-repeat (MITE) candidates in genome fragments, the GRF mode TIR-Learner invokes; output compared byte for byte with stock GRF detection plus grf-filter. |
| **Metric** | time |
| **Hardware** | WSL2 development workstation (CPU not stated) |
| **OS** | WSL2 |
| **Last commit** | 2026-06-10 |
| **Platforms** | Linux (bioconda) |
| **Install** | conda install -c bioconda grfmite-rs |
| **Links** | [repository](https://github.com/KGerhardt/grfmite-rs) · [benchmark](https://github.com/KGerhardt/grfmite-rs/blob/2c90e8e668e9a4c86fdac54a4efa329d8c83f1ea/README.md) |

## Verdict

On three bundled 512 kbp fragments, with output byte-identical to GRF, it ran 43.9-54.4x faster single-threaded (92.5 s to 1.7 s on the densest). The gain is algorithmic (exact 2-bit seed codes, an indexed seed join, an O(n) complexity filter), but it was measured on three fragments on one WSL2 workstation, and only GRF's MITE path is implemented.

**Why tier C:** First-party. A byte-identity test script and a documented change log against GRF are in the repository, but the machine is only described as a WSL2 development workstation and no build settings are given.

## Use it when

- You run TIR-Learner or GRF MITE detection on large or repeat-rich genomes
- A few satellite-rich chunks dominate your pipeline's wall time

## Skip it when

- You need GRF modes other than -c 1: they are not implemented

## How it is fast

Seed matching uses precomputed 2-bit codes per window and a popcount test instead of a weak skew filter plus cache-hostile byte comparisons; a CSR index joins matching seed codes instead of scanning every position for every spacer length; and the LZ76 complexity filter uses an O(n) suffix automaton instead of O(n^2) substring search. Work-stealing threads are added to pathological chunks.

## What it costs

- Covers only the MITE path of GRF

## Problems with the evidence

- Three fragments on one unnamed workstation; first-party
- Byte identity holds only in --rle-cigar mode

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> Single-threaded, grfmite-rs vs stock GRF (`genericrepeatfinder` 1.0.2), on the bundled 512 kbp fragments. grfmite-rs runs in `--rle-cigar` mode so its output is **byte-identical** to stock GRF detection + `grf-filter`.
>
> — [github.com/KGerhardt/grfmite-rs/blob/2c90e8e668e9a4c86fdac54a4efa32…](https://github.com/KGerhardt/grfmite-rs/blob/2c90e8e668e9a4c86fdac54a4efa329d8c83f1ea/README.md)

> | NC_081189.1 | 6,125 | 30.7 s | 0.7 s | 43.9× | ✓ |
>
> — [github.com/KGerhardt/grfmite-rs/blob/2c90e8e668e9a4c86fdac54a4efa32…](https://github.com/KGerhardt/grfmite-rs/blob/2c90e8e668e9a4c86fdac54a4efa329d8c83f1ea/README.md)

> | NC_081190.1 | 6,583 | 40.6 s | 0.9 s | 45.1× | ✓ |
>
> — [github.com/KGerhardt/grfmite-rs/blob/2c90e8e668e9a4c86fdac54a4efa32…](https://github.com/KGerhardt/grfmite-rs/blob/2c90e8e668e9a4c86fdac54a4efa329d8c83f1ea/README.md)

> | NC_081234.1 | 12,684 | 92.5 s | 1.7 s | 54.4× | ✓ |
>
> — [github.com/KGerhardt/grfmite-rs/blob/2c90e8e668e9a4c86fdac54a4efa32…](https://github.com/KGerhardt/grfmite-rs/blob/2c90e8e668e9a4c86fdac54a4efa329d8c83f1ea/README.md)

> (Single-thread, WSL2 dev workstation; absolute times are machine-dependent — the ratio and byte-identity are the claims.)
>
> — [github.com/KGerhardt/grfmite-rs/blob/2c90e8e668e9a4c86fdac54a4efa32…](https://github.com/KGerhardt/grfmite-rs/blob/2c90e8e668e9a4c86fdac54a4efa329d8c83f1ea/README.md)

> Measured on a ~2 Gbp genome (411 × ~5 Mbp chunks):
>
> — [github.com/KGerhardt/grfmite-rs/blob/2c90e8e668e9a4c86fdac54a4efa32…](https://github.com/KGerhardt/grfmite-rs/blob/2c90e8e668e9a4c86fdac54a4efa329d8c83f1ea/README.md)

> Worst straggler chunk, with intra-chunk work-stealing (`-t 20`): **95 s → 14 s**
>
> — [github.com/KGerhardt/grfmite-rs/blob/2c90e8e668e9a4c86fdac54a4efa32…](https://github.com/KGerhardt/grfmite-rs/blob/2c90e8e668e9a4c86fdac54a4efa329d8c83f1ea/README.md)

> only the MITE path (`grf-main -c 1`) — the one GRF mode TIR-Learner invokes — is implemented.
>
> — [github.com/KGerhardt/grfmite-rs/blob/2c90e8e668e9a4c86fdac54a4efa32…](https://github.com/KGerhardt/grfmite-rs/blob/2c90e8e668e9a4c86fdac54a4efa329d8c83f1ea/README.md)

> Precompute a 2-bit code per seed window
>
> — [github.com/KGerhardt/grfmite-rs/blob/2c90e8e668e9a4c86fdac54a4efa32…](https://github.com/KGerhardt/grfmite-rs/blob/2c90e8e668e9a4c86fdac54a4efa329d8c83f1ea/docs/CHANGES_FROM_C.md)

> Build a CSR index mapping each 2-bit seed code → its ascending start positions.
>
> — [github.com/KGerhardt/grfmite-rs/blob/2c90e8e668e9a4c86fdac54a4efa32…](https://github.com/KGerhardt/grfmite-rs/blob/2c90e8e668e9a4c86fdac54a4efa329d8c83f1ea/docs/CHANGES_FROM_C.md)

> ### 3. `seqComplexity` (LZ76) — O(n²) `find()` → O(n) suffix automaton
>
> — [github.com/KGerhardt/grfmite-rs/blob/2c90e8e668e9a4c86fdac54a4efa32…](https://github.com/KGerhardt/grfmite-rs/blob/2c90e8e668e9a4c86fdac54a4efa329d8c83f1ea/docs/CHANGES_FROM_C.md)

</details>
