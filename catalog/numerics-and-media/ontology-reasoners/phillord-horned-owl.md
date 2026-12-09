# Horned-OWL (OWL2 ontology library)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [OWL and description-logic reasoners](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust (Python bindings via py-horned-owl)` · `LGPL-3.0` · 🟢 active

> Rust OWL2 library that claims a preliminary 20-40x speedup over the Java OWL API on large ontologies, without published workload numbers.

| | |
|---|---|
| **Beats** | The OWL API (Java), the standard OWL2 library behind Protégé and ROBOT |
| **Claimed result** | potential speedup of 20x-40x validating large ontologies such as the Gene Ontology |
| **Workload** | Validating (parsing) large ontologies such as the Gene Ontology |
| **Metric** | time |
| **Last commit** | 2026-12-08 |
| **Platforms** | Any Rust target |
| **Install** | cargo add horned-owl |
| **Links** | [repository](https://github.com/phillord/horned-owl) · [documentation](https://docs.rs/horned-owl) · [benchmark](https://github.com/phillord/horned-owl/blob/12def7bd849b7a58a0d7ca9c9b43ce8168ba97f9/README.md) |

## Verdict

The only number the project publishes is a 'potential speedup of 20x-40x', described as preliminary, with no workload, hardware or versions; the 2024 TGDK paper reports the CPU comparison only as charts (and says Horned-OWL 'substantially outperforms the OWL API particularly in memory usage'). The direction is credible, the magnitude is not pinned down.

**Why tier D:** A single directional range in the README; the paper's measurements are in figures, not stated numbers.

## Use it when

- Batch processing or validating large biomedical ontologies from Rust or Python
- Memory-constrained environments where the OWL API needs a large heap

## Skip it when

- You need the OWL API's reasoner ecosystem or Manchester-syntax support parity
- You need a measured speedup figure for capacity planning: none is published as text

## How it is fast

Ontologies are plain Rust collections of axioms with pluggable indexes, parsed by streaming readers (rio for RDF, quick-xml for OWL/XML, pest for functional syntax) without the JVM's object and startup overhead.

## What it costs

- LGPL-3.0
- Smaller ecosystem than the OWL API

## Problems with the evidence

- README calls the result preliminary and gives no setup
- The TGDK 2024 paper (doi 10.4230/TGDK.2.2.9) shows timings only as charts
- The README range dates from at least 2024-11 and may not track current releases

## Evidence

<details>
<summary>1 quote from the sources, checked 2026-12-09</summary>

> We test the performance of our crate in validating large ontologies (e.g. the Gene Ontology) against competing implementations based on the OWL API. Preliminary results are encouraging, showing a potential speedup of 20x-40x.
>
> — [github.com/phillord/horned-owl/blob/12def7bd849b7a58a0d7ca9c9b43ce8…](https://github.com/phillord/horned-owl/blob/12def7bd849b7a58a0d7ca9c9b43ce8168ba97f9/README.md)

</details>
