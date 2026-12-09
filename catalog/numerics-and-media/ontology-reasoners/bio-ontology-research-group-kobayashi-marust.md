# Kobayashi-MaRust (KM, agent-written OWL 2 DL reasoner)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [OWL and description-logic reasoners](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (reasoner) with Lean 4 proofs` · `BSD-3-Clause` · 🟢 active

> Agent-written Rust OWL 2 DL reasoner; half Konclude's single-core total time on the ORE 2015 corpus it was tuned on, about 1.2x faster on the held-out half.

| | |
|---|---|
| **Beats** | Konclude v0.7.0 and Konclude-dev (C++), each run on one core from the command line; HermiT 1.4.5 (Java) as a second reference |
| **Claimed result** | ORE 2015 pool, inputs both answer correctly: KM v1.9.2 1,558 s vs Konclude v0.7.0 3,161 s (1,648 inputs) and 1,579 s vs Konclude-dev 3,213 s (1,651 inputs); vs HermiT 978 s vs 21,859 s (1,556 inputs). Held-out 585 ontologies (KM v1.7.0, profile-guided build): mean 1.70 s vs 2.06 s, median 0.141 s vs 0.169 s. README for a later release: 1,776 s vs 3,161 s. Release v1.0.0: mean 5.14 s vs 3.28 s for Konclude |
| **Workload** | Classifying the 1,708 valid ontologies of the ORE 2015 classification corpus (and a 585-ontology held-out half) with a 240 s wall-clock and 20 GiB limit per run, timing whole runs. |
| **Metric** | time (total and per-ontology wall-clock) |
| **Hardware** | One core of an Intel Xeon Gold 6248 cluster node |
| **Measured** | 2026-12 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Linux and macOS (x86-64 and ARM), Windows; Protégé plugin |
| **Install** | Download the km binary from the GitHub releases, or install the Protégé plugin; not published on crates.io |
| **Links** | [repository](https://github.com/bio-ontology-research-group/kobayashi-marust) · [benchmark](https://arxiv.org/html/2612.07506v1) |

## Verdict

On the ORE 2015 inputs both answer correctly, KM v1.9.2 took 1,558 s against 3,161 s for Konclude v0.7.0, the 'about half the time' of the abstract. But KM's routing was developed against that same corpus; on the held-out half, run on the same day and nodes, the gap is smaller (mean 1.70 s vs 2.06 s, median 0.141 s vs 0.169 s, about 1.2x). Every run is pinned to one core, which removes Konclude's parallel mode, about half of KM's Rust is a translation of Konclude, and an earlier release (v1.0.0) was slower than Konclude.

**Why tier C:** First-party paper by KM's maintainer. The CPU, limits and benchmark corpus are stated and the harness and records are in the repository, but no rustc version or build flags are given, and the README gives a different total (1,776 s) for the same comparison.

## Use it when

- Classifying OWL 2 DL ontologies from the command line or Protégé on one core, where its answers can be checked by its Lean-proved checkers

## Skip it when

- You rely on Konclude's multi-core mode, which the benchmark disabled
- You need a reasoner with a long track record: most of KM's roughly 600,000 lines were written by coding agents in six months

## How it is fast

A router sends each ontology to one of three procedures (including a Rust translation of Konclude's saturation and tableau reasoning) and a supervisor publishes the first complete answer; the held-out comparison used a profile-guided build.

## What it costs

- Konclude receives an OWL/XML conversion made outside the timed run, while KM reads the original file

## Problems with the evidence

- First-party benchmark on a single corpus (ORE 2015) that was also used to develop KM's routing
- The held-out half shows a much smaller gap than the headline total
- All runs were pinned to one core, removing Konclude's parallel advantage
- The README and the paper give different KM totals (1,776 s and 1,558 s) for the comparison with Konclude v0.7.0
- Release v1.0.0 was slower than Konclude

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> On the ORE 2015 corpus it classifies all but two of the ontologies that have a reference answer, with no wrong answer, in about half the time of Konclude.
>
> — [arxiv.org/html/2612.07506v1](https://arxiv.org/html/2612.07506v1)

> On these sets KM v1.9.2 needs about half the time of either version of Konclude and less than a twentieth of the time of HermiT
>
> — [arxiv.org/html/2612.07506v1](https://arxiv.org/html/2612.07506v1)

> Table 19: Total time on the pool inputs that both reasoners of a pair answer correctly. First Second Inputs First (s) Second (s) KM v1.9.2 Konclude v0.7.0 1,648 1,558 3,161 KM v1.9.2 Konclude-dev 1,651 1,579 3,213 KM v1.9.2 HermiT v1.4.5 1,556 978 21,859
>
> — [arxiv.org/html/2612.07506v1](https://arxiv.org/html/2612.07506v1)

> Since v1.5.4 the 1,708 ontologies are divided into a design part of 1,123 and a held-out part of 585, called the held-out half below
>
> — [arxiv.org/html/2612.07506v1](https://arxiv.org/html/2612.07506v1)

> The held-out half is excluded from every routing decision and is run once per release candidate, together with Konclude on the same day and nodes.
>
> — [arxiv.org/html/2612.07506v1](https://arxiv.org/html/2612.07506v1)

> Reasoner Solved Mean time (s) Median time (s) Median memory (MiB) KM v1.7.0 579 1.70 0.141 31.2 Konclude 578 2.06 0.169 48.5
>
> — [arxiv.org/html/2612.07506v1](https://arxiv.org/html/2612.07506v1)

> until a run of the released binary gave a mean of 5.14 seconds against 3.28 for Konclude
>
> — [arxiv.org/html/2612.07506v1](https://arxiv.org/html/2612.07506v1)

> All runs use one core of an Intel Xeon Gold 6248 node.
>
> — [arxiv.org/html/2612.07506v1](https://arxiv.org/html/2612.07506v1)

> our protocol removes the advantage of the parallel modes of Konclude and KM
>
> — [arxiv.org/html/2612.07506v1](https://arxiv.org/html/2612.07506v1)

> About half of the Rust code is the translation of Konclude
>
> — [arxiv.org/html/2612.07506v1](https://arxiv.org/html/2612.07506v1)

> On the 1,648 that KM and Konclude both solve correctly, KM needs 1,776 s in total and Konclude 3,161 s.
>
> — [github.com/bio-ontology-research-group/kobayashi-marust/blob/4810fe…](https://github.com/bio-ontology-research-group/kobayashi-marust/blob/4810fe7952300f3504c15b8718c5039dbc70d7ca/README.md)

</details>
