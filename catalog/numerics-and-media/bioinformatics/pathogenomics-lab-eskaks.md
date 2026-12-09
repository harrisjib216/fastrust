# eskaks (dN/dS estimation)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `GPL-3.0-only` · 🟢 active

> Rust dN/dS calculator using precomputed codon lookup tables; about 860x faster than KaKs_Calculator single-threaded on 500 sequences, with matching Li-model values.

| | |
|---|---|
| **Beats** | KaKs_Calculator (C++) NG and LPB models; also PAML yn00 and Biopython's NG86 |
| **Claimed result** | Pairwise dN/dS, wall time: 500 seq x 3 kb: eskaks Nei 227 ms (1 thread) and 74 ms (4 threads) vs KaKs_Calculator NG 195,456 ms (2,641× at 4 threads); Li 235 ms vs KaKs_Calculator LPB 271,807 ms. 100 seq x 3 kb: 12 ms (1 thread) vs 7,703 ms for KaKs_Calculator NG and 697 ms for PAML yn00. |
| **Workload** | All-pairs synonymous/non-synonymous substitution rates over synthetic codon-aligned sequence sets (20 x 300 bp, 100 x 3 kb, 500 x 3 kb). |
| **Metric** | time |
| **Toolchain** | Release profile opt-level 3, fat LTO, codegen-units 1, panic = abort; compiler version not stated |
| **Last commit** | 2026-11-30 |
| **Platforms** | Linux and macOS (bioconda) |
| **Install** | conda install -c bioconda eskaks |
| **Links** | [repository](https://github.com/PathoGenOmics-Lab/eskaks) · [documentation](https://pathogenomics-lab.github.io/eskaks/) · [benchmark](https://github.com/PathoGenOmics-Lab/eskaks/blob/8349f59bc269239431fb6bd0f9b969ce50477b73/benchmarks/README.md) |

## Verdict

On 500 synthetic 3 kb sequences (124,750 pairs), eskaks computed Nei-Gojobori dN/dS in 227 ms on one thread against 195,456 ms for KaKs_Calculator, and matched KaKs_Calculator's Li/LPB values with R² = 1.0. The 2,641x headline divides a 4-thread eskaks run by single-threaded KaKs_Calculator; on one thread the gap is about 860x (derived from page data). The data are synthetic, and the machine is not stated.

**Why tier C:** First-party. Scripts, synthetic-data generator and raw JSON results are in the repository and the release profile is stated (fat LTO, one codegen unit), but the machine, OS and compiler version are not.

## Use it when

- You compute pairwise dN/dS for many sequences with the Nei-Gojobori or Li models
- You want pN/pS from VCFs or a JSON pipeline output, which KaKs_Calculator lacks

## Skip it when

- You need maximum-likelihood or Yang-Nielsen estimates: PAML's methods are different models, and yn00 was already within 58x on the medium set
- You need exact Nei-Gojobori agreement with KaKs_Calculator: dS R² is 0.995 there

## How it is fast

The Nei-Gojobori and Li (LPB93) substitution models are implemented with precomputed lookup tables, so each codon pair is a table lookup rather than an enumeration of mutational pathways; pairs are spread across worker threads with deterministic output.

## What it costs

- Implements only the classical counting models, not codon-model likelihood methods

## Problems with the evidence

- The 2,641× and 1,280× headlines use eskaks with 4 threads against single-threaded tools
- Synthetic sequences only; hardware not stated
- First-party; no independent benchmark found

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> | Dataset | eskaks Nei (1t) | eskaks Nei (4t) | eskaks Li (1t) | eskaks Li (4t) | KaKs_Calc NG | KaKs_Calc LPB | yn00 | BioPython |
>
> — [github.com/PathoGenOmics-Lab/eskaks/blob/8349f59bc269239431fb6bd0f9…](https://github.com/PathoGenOmics-Lab/eskaks/blob/8349f59bc269239431fb6bd0f9b969ce50477b73/benchmarks/README.md)

> | 100 seq × 3 kb | 12 | 6 | 17 | 10 | 7,703 | 10,860 | 697 | 111,619 |
>
> — [github.com/PathoGenOmics-Lab/eskaks/blob/8349f59bc269239431fb6bd0f9…](https://github.com/PathoGenOmics-Lab/eskaks/blob/8349f59bc269239431fb6bd0f9b969ce50477b73/benchmarks/README.md)

> | 500 seq × 3 kb | 227 | 74 | 235 | 88 | 195,456 | 271,807 | — | — |
>
> — [github.com/PathoGenOmics-Lab/eskaks/blob/8349f59bc269239431fb6bd0f9…](https://github.com/PathoGenOmics-Lab/eskaks/blob/8349f59bc269239431fb6bd0f9b969ce50477b73/benchmarks/README.md)

> All benchmarks were run on a single machine; eskaks timings include both single-threaded (1t) and multi-threaded (4t) runs.
>
> — [github.com/PathoGenOmics-Lab/eskaks/blob/8349f59bc269239431fb6bd0f9…](https://github.com/PathoGenOmics-Lab/eskaks/blob/8349f59bc269239431fb6bd0f9b969ce50477b73/benchmarks/README.md)

> The Li model achieves **exact agreement** (R² = 1.0) with KaKs_Calculator LPB.
>
> — [github.com/PathoGenOmics-Lab/eskaks/blob/8349f59bc269239431fb6bd0f9…](https://github.com/PathoGenOmics-Lab/eskaks/blob/8349f59bc269239431fb6bd0f9b969ce50477b73/benchmarks/README.md)

> | dS | 184 | 0.001146 | 0.003315 | 0.995155 |
>
> — [github.com/PathoGenOmics-Lab/eskaks/blob/8349f59bc269239431fb6bd0f9…](https://github.com/PathoGenOmics-Lab/eskaks/blob/8349f59bc269239431fb6bd0f9b969ce50477b73/benchmarks/README.md)

> On the large dataset (500 sequences, 124,750 pairs), eskaks finishes in under 100 ms.
>
> — [github.com/PathoGenOmics-Lab/eskaks/blob/8349f59bc269239431fb6bd0f9…](https://github.com/PathoGenOmics-Lab/eskaks/blob/8349f59bc269239431fb6bd0f9b969ce50477b73/benchmarks/README.md)

> **2,641× faster** than KaKs_Calculator (R² = 1.0 on the Li model).
>
> — [github.com/PathoGenOmics-Lab/eskaks/blob/8349f59bc269239431fb6bd0f9…](https://github.com/PathoGenOmics-Lab/eskaks/blob/8349f59bc269239431fb6bd0f9b969ce50477b73/README.md)

> Nei-Gojobori (1986) and Li (1993)/LPB93, via precomputed lookup tables
>
> — [github.com/PathoGenOmics-Lab/eskaks/blob/8349f59bc269239431fb6bd0f9…](https://github.com/PathoGenOmics-Lab/eskaks/blob/8349f59bc269239431fb6bd0f9b969ce50477b73/README.md)

> 500 seq × 3 kb 74 ms 195,456 ms - - 2,641×
>
> — [pathogenomics-lab.github.io/eskaks/performance/](https://pathogenomics-lab.github.io/eskaks/performance/)

> lto            = "fat"
>
> — [github.com/PathoGenOmics-Lab/eskaks/blob/8349f59bc269239431fb6bd0f9…](https://github.com/PathoGenOmics-Lab/eskaks/blob/8349f59bc269239431fb6bd0f9b969ce50477b73/Cargo.toml)

</details>
