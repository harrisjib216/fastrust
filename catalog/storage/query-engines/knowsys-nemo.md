# Nemo (Datalog rule engine)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Dataframes and query engines](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust (CLI nmo, library, Python and WebAssembly bindings)` · `Apache-2.0 OR MIT` · 🟢 active

> Rust in-memory Datalog rule engine; in its 2023 paper it beat VLog on hard reasoning tasks (5.1 s vs timeout, 62 s vs OOM, 12x on GALEN) but was slower on the smallest benchmark.

| | |
|---|---|
| **Beats** | VLog 1.3.6, the C++ columnar Datalog/existential-rule reasoner (Nemo's design draws on its columnar approach) |
| **Claimed result** | Loading + reasoning, seconds, Nemo vs VLog: Doctors-1M 3.2 vs 2.5; Ontology-256 13.4 vs 22.2; LUBM-01k 163.3 vs 199.4; Deep200 5.1 vs timeout (60 min); GALEN EL 3.6 vs 45.2; SNOMED CT 62.1 vs out of memory |
| **Workload** | Materialize Datalog and existential-rule programs (ChaseBench Doctors-1M, Ontology-256, LUBM-01k, Deep200) and an OWL EL reasoning calculus over GALEN and SNOMED CT, timing loading plus reasoning. |
| **Metric** | time |
| **Hardware** | Dell XPS 13 laptop, Intel i7-1165G7 @ 2.80 GHz, 16 GB RAM, 512 GB SSD |
| **OS** | Ubuntu Linux 22.04 |
| **Toolchain** | Nemo v0.2.0, VLog v1.3.6 |
| **Measured** | 2023-08 |
| **Last commit** | 2026-11-04 |
| **Platforms** | Linux, macOS, Windows; browser via WebAssembly |
| **Install** | Download the nmo binary from releases, or cargo install from the repository |
| **Links** | [repository](https://github.com/knowsys/nemo) · [documentation](https://knowsys.github.io/nemo-doc) · [benchmark](https://arxiv.org/html/2308.15897v1) |

## Verdict

Nemo's ICLP 2023 system paper says it 'matched or outperformed VLog in all experiments'. Its own table shows big wins on hard cases (Deep200: 5.1 s vs a 60-minute timeout; SNOMED CT: 62.1 s vs out of memory; GALEN EL 3.6 s vs 45.2 s) and moderate ones on Ontology-256 (13.4 vs 22.2 s) and LUBM-01k (163.3 vs 199.4 s), but VLog was faster on Doctors-1M (2.5 vs 3.2 s). These are 2023 results with Nemo 0.2.0 on a laptop.

**Why tier A:** First-party (Nemo's developers), but the programs and data are published in knowsys/nemo-examples (evaluations/iclp2023), and the system versions and the laptop's CPU, RAM and OS are stated.

## Use it when

- Large or hard materialization tasks (deep existential chases, OWL EL over big ontologies)
- You want a declarative rule engine usable from the CLI, Rust, Python or the browser

## Skip it when

- Small programs where VLog or another engine already finishes in seconds
- You need disk-backed or incremental reasoning over data larger than memory

## How it is fast

Semi-naive materialization over columnar, sorted tables with a leapfrog-triejoin multiway join, and computation planning that makes performance independent of atom and argument order; columns are typed at the lowest level so values of different types stay compact.

## What it costs

- In-memory only
- Datalog dialect differs from other engines, so programs need porting

## Problems with the evidence

- First-party, 2023 results with Nemo 0.2.0 (now 0.10) on a laptop
- Table is a selection ('selected benchmarking results')
- VLog was faster on Doctors-1M despite the paper's 'matched or outperformed' summary

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> Doctors-1M Ontology-256 LUBM-01k Deep200 Galen EL SNOMED CT Inferred facts 792,500 5,674,201 186,742,694 725,457 1,858,810 24,117,991 Nemo (sec) 3.2 13.4 163.3 5.1 3.6 62.1 VLog (sec) 2.5 22.2 199.4 timeout 45.2 oom Table 1: Selected benchmarking results (loading+reasoning); timeout : 60min; oom : out of memory
>
> — [arxiv.org/html/2308.15897v1](https://arxiv.org/html/2308.15897v1)

> We compare runtimes (loading and reasoning) of Nemo (v0.2.0) and VLog (v1.3.6) on established benchmarks and real-world tasks. Times were measured on a notebook (Dell XPS 13; Ubuntu Linux 22.04; Intel i7-1165G7@2.80GHz; 16GB RAM; 512 GB SSD).
>
> — [arxiv.org/html/2308.15897v1](https://arxiv.org/html/2308.15897v1)

> Nemo matched or outperformed VLog in all experiments, with notable advantages on hard cases
>
> — [arxiv.org/html/2308.15897v1](https://arxiv.org/html/2308.15897v1)

> Full details are at https://github.com/knowsys/nemo-examples/ under evaluations/iclp2023 .
>
> — [arxiv.org/html/2308.15897v1](https://arxiv.org/html/2308.15897v1)

> Key to overall performance is a combination of columnar data structures (introduced for Datalog by Urbani et al. [ 13 ] ), a multiway join algorithm based on leapfrog triejoin [ 14 ] , and own new optimisation techniques based on careful computation planning.
>
> — [arxiv.org/html/2308.15897v1](https://arxiv.org/html/2308.15897v1)

> is a datalog-based rule engine for fast and scalable analytic data processing in memory.
>
> — [github.com/knowsys/nemo/blob/7706c48f810249879cee1406b2c58829215843…](https://github.com/knowsys/nemo/blob/7706c48f810249879cee1406b2c5882921584323/README.md)

</details>
