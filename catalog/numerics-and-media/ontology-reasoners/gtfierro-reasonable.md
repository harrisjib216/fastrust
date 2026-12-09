# reasonable (OWL 2 RL reasoner in Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [OWL and description-logic reasoners](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `BSD-3-Clause` · 🟢 active

> Rust OWL 2 RL materializer for Brick models, claimed about 7x faster than Allegro and 38x faster than Python OWL-RL in a 2020 chart.

| | |
|---|---|
| **Beats** | OWL-RL (the RDFLib Python reasoner) and AllegroGraph's materializer |
| **Claimed result** | 'about 7x faster than Allegro and 38x faster than OWLRL' on Brick model materialization |
| **Workload** | Load Brick ontology plus building models of different sizes and compute the OWL 2 RL materialization |
| **Metric** | Time to produce the materialization (whole process) |
| **Measured** | 2020-02 |
| **Last commit** | 2026-11-23 |
| **Platforms** | Any Rust target; Python bindings on PyPI |
| **Install** | cargo add reasonable, or pip install reasonable |
| **Links** | [repository](https://github.com/gtfierro/reasonable) · [documentation](https://docs.rs/reasonable) · [benchmark](https://github.com/gtfierro/reasonable/blob/7cc8a44a71b22c844249c46d9304574af6b62c2e/README.md) |

## Verdict

The README claims about 7x over Allegro and 38x over OWLRL for materializing Brick building models, but the only data is a chart image from February 2020; the bench script that produced it times whole processes, including RDF parsing, with date stamps. A compiled Datalog-style forward chainer beating the pure-Python OWL-RL is very plausible. However, the README also lists RDF/RDFS entailment rules still to implement and partial datatype semantics, so it may be computing less than OWL-RL. No hardware or versions are given.

**Why tier D:** One sentence plus a chart; a runnable comparison script exists but no table of results, hardware or versions.

## Use it when

- You materialize Brick or similar OWL 2 RL ontologies from Python and OWL-RL is too slow

## Skip it when

- You need full RDFS/OWL 2 RL coverage including datatype reasoning
- You need a DL reasoner (HermiT, Konclude) rather than rule-based RL

## How it is fast

Encodes the OWL 2 RL rules as a Datalog program evaluated incrementally (semi-naive) over integer-interned triples in Rust, instead of OWL-RL's repeated full passes over an RDFLib graph in Python.

## What it costs

- Rule-based OWL 2 RL only

## Problems with the evidence

- Numbers exist only as a 2020 chart image
- Some RDFS entailment rules and datatype semantics are not implemented, so outputs may differ from OWL-RL
- Timings include parsing and process startup on both sides

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> Evaluation consisted of loading Brick models of different sizes into the respective reasoning engine and timing how long it took to produce the materialization. `reasonable` is about 7x faster than Allegro and 38x faster than OWLRL on this workload.
>
> — [github.com/gtfierro/reasonable/blob/7cc8a44a71b22c844249c46d9304574…](https://github.com/gtfierro/reasonable/blob/7cc8a44a71b22c844249c46d9304574af6b62c2e/README.md)

> **TODO**: implement remaining RDF/RDFS entailment semantics as described
>
> — [github.com/gtfierro/reasonable/blob/7cc8a44a71b22c844249c46d9304574…](https://github.com/gtfierro/reasonable/blob/7cc8a44a71b22c844249c46d9304574af6b62c2e/README.md)

> owlrl.DeductiveClosure(owlrl.OWLRL_Semantics).expand(g)
>
> — [github.com/gtfierro/reasonable/blob/7cc8a44a71b22c844249c46d9304574…](https://github.com/gtfierro/reasonable/blob/7cc8a44a71b22c844249c46d9304574af6b62c2e/scripts/reason_owlrl.py)

> OWLRL_START=$(date +%s.%N) ./scripts/reason_owlrl.py $ontologies
>
> — [github.com/gtfierro/reasonable/blob/7cc8a44a71b22c844249c46d9304574…](https://github.com/gtfierro/reasonable/blob/7cc8a44a71b22c844249c46d9304574af6b62c2e/scripts/bench_examples.sh)

</details>
