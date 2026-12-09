# uLTRA 0.3 (Rust port, long-read splice alignment)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `GPL-3.0-only` · 🟢 active

> uLTRA 0.3 replaces the Python long-read splice aligner with a Rust port that is 1.4-2.9x faster end to end with flat memory across threads.

| | |
|---|---|
| **Beats** | uLTRA 0.2, the original Python implementation |
| **Claimed result** | 1.4–2.9x faster depending on the annotation; droso-200k at --t 8: 72.1 s vs 40.0 s (1.8x); sirv-10k --disable_mm2 at --t 8: 4.3 s vs 1.5 s (2.9x); peak memory 3.8 GB vs 10.4 GB at --t 8 |
| **Workload** | Full uLTRA align (including minimap2 and namfinder) on SIRV and Drosophila long-read corpora at 3 and 8 threads |
| **Metric** | Wall time and peak RSS |
| **Hardware** | 16-core machine (12 performance + 4 efficiency cores) |
| **Last commit** | 2026-10-08 |
| **Platforms** | Linux, macOS (Bioconda) |
| **Install** | conda install -c bioconda ultra_bioinformatics |
| **Links** | [repository](https://github.com/ksahlin/ultra) · [benchmark](https://github.com/ksahlin/ultra/blob/084bc7a7b3e977f0313bbb7638d18af9e1863d94/RUST-PORT.md) |

## Verdict

End-to-end uLTRA align timings give 1.4x to 2.9x across corpora and thread counts, with the same minimap2 and namfinder steps in both, and the author explicitly recommends quoting the range; 200,000 Drosophila reads take 40.0 s vs 72.1 s. The document is candid that an earlier "about 2x" claim was wrong for Drosophila.

**Why tier C:** First-party table with an equivalence and bench harness in the repo, but the machine is only described as 16-core (12 performance + 4 efficiency) and toolchains are not given.

## Use it when

- You already run uLTRA and want the same outputs faster with less memory

## Skip it when

- Tiny runs, where index loading dominates and the gain shrinks toward 1.4x

## How it is fast

One process shares an immutable index across threads instead of one Python process per core reloading it, and the chaining and alignment steps run as compiled code; minimap2 and namfinder are unchanged.

## Problems with the evidence

- minimap2 and namfinder time is shared and dilutes the ratio
- A few alignments differ where the Python choice was arbitrary
- First-party benchmark, hardware loosely described

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> the only dependency. **1.4–2.9x faster** depending on the annotation, and peak memory no longer grows with `--t` — 3.8 GB against the Python implementation's 10.4 GB on 200 000 Drosophila reads at `--t 8`.
>
> — [github.com/ksahlin/ultra/blob/084bc7a7b3e977f0313bbb7638d18af9e1863…](https://github.com/ksahlin/ultra/blob/084bc7a7b3e977f0313bbb7638d18af9e1863d94/README.md)

> Full `uLTRA align` including the minimap2 and namfinder steps, on a 16-core machine (12 performance + 4 efficiency).
>
> — [github.com/ksahlin/ultra/blob/084bc7a7b3e977f0313bbb7638d18af9e1863…](https://github.com/ksahlin/ultra/blob/084bc7a7b3e977f0313bbb7638d18af9e1863d94/RUST-PORT.md)

> | sirv-10k | `--disable_mm2` | 8 | 4.3 s | **1.5 s** | 2.9x |
>
> — [github.com/ksahlin/ultra/blob/084bc7a7b3e977f0313bbb7638d18af9e1863…](https://github.com/ksahlin/ultra/blob/084bc7a7b3e977f0313bbb7638d18af9e1863d94/RUST-PORT.md)

> | droso-200k | minimap2 | 8 | 72.1 s | **40.0 s** | **1.8x** |
>
> — [github.com/ksahlin/ultra/blob/084bc7a7b3e977f0313bbb7638d18af9e1863…](https://github.com/ksahlin/ultra/blob/084bc7a7b3e977f0313bbb7638d18af9e1863d94/RUST-PORT.md)

</details>
