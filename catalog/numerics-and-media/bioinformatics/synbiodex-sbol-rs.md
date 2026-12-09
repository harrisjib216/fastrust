# sbol-rs (SBOL 2/3 SDK and sbol CLI)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Rust SDK and CLI for the Synthetic Biology Open Language that parses SBOL3 about 5.6x faster than libSBOLj3 and 25x faster than pySBOL3.

| | |
|---|---|
| **Beats** | libSBOLj3 1.0.5.2 and libSBOLj 2.4.0 (Java), pySBOL3 1.2 (Python) and sboljs 3.0.2, the established SBOL libraries |
| **Claimed result** | Parse, SBOL3 toggle_switch_v2 RDF/XML (median us): sbol-rs 387 vs libSBOLj3 2,176 vs pySBOL3 9,807 (5.6x and 25x, derived from page data); SBOL2 BBa_F2620 RDF/XML: sbol-rs 988 vs libSBOLj 2.4.0 1,688 (1.7x, derived from page data). Validation (ms): 0.337 vs 2.590 (libSBOLj3) vs 49.606 (pySBOL3) on toggle_switch_v2; paper: validates SBOL3 7.7x to 35.3x faster than libSBOLj3 |
| **Workload** | In-process parse of SBOL3 (toggle_switch_v2, ~30 KB) and SBOL2 (BBa_F2620, ~79 KB) documents in four RDF serializations, and SBOL3 validation of four fixtures, each implementation in its own pinned Docker image |
| **Metric** | Median time per operation over 100 measured iterations (20 warmup) |
| **Hardware** | MacBook Pro, Apple M4 Max (12 performance + 4 efficiency cores), 128 GB RAM |
| **OS** | macOS 26.6, Docker Desktop 29.4.3 (Linux/arm64 VM) |
| **Toolchain** | rust:1.93-slim-bookworm builder image, cargo --release (sbol-rs 1.0.0); eclipse-temurin 17 for Java; Python 3.12 |
| **Measured** | 2026-10-09 |
| **Last commit** | 2026-10-18 |
| **Platforms** | Any Rust target; standalone sbol CLI |
| **Install** | cargo add sbol, or cargo install sbol-cli |
| **Links** | [repository](https://github.com/SynBioDex/sbol-rs) · [documentation](https://docs.rs/sbol) · [benchmark](https://github.com/SynBioDex/sbol-rs/blob/9b5ab7d6a419af4cf1a409aac59789d5847d3456/benches/cross-impl/README.md) |

## Verdict

The README's parse table has sbol-rs reading a 30 KB SBOL3 RDF/XML file in 387 us against 2,176 us for libSBOLj3 and 9,807 us for pySBOL3 (5.6x and 25x, derived from page data), and SBOL2 RDF/XML in 988 us against 1,688 us for libSBOLj 2.4.0 (1.7x, derived from page data). The corrected validation run has Rust at 0.337 ms against 2.590 ms (libSBOLj3) and 49.606 ms (pySBOL3) on the same fixture, consistent with the paper's 7.7x to 35.3x over libSBOLj3. The benchmark docs say outright that the validators enforce different rule sets, so validation is an API-cost comparison rather than equal work.

**Why tier A:** First-party, but the cross-implementation harness is in the repository with pinned Docker images for every implementation (Rust 1.93 builder image), 20 warmup and 100 measured iterations, and the machine, OS and Docker version stated.

## Use it when

- Batch validation or conversion of many SBOL documents in pipelines or registries
- You need SBOL2 and SBOL3 support plus FASTA/GenBank import in one dependency-light binary

## Skip it when

- Your design tools already depend on pySBOL3 or libSBOLj object APIs and SBOL parsing is not a bottleneck
- You need byte-identical validation diagnostics to libSBOLj3 or pySBOL3: the rule sets differ

## How it is fast

Documents are parsed into a compiled, typed data model over an RDF triple store in one native process, and validation rules are generated ahead of time from a rules catalog into Rust code, instead of JVM object graphs or pySBOL3's RDFLib parsing plus SHACL validation.

## What it costs

- Newer and less widely adopted than libSBOLj and pySBOL3

## Problems with the evidence

- Authors' own benchmark, run in Docker on a Mac
- Validators enforce different rule sets, so validation times compare API costs rather than equal rule coverage, as the benchmark README states
- An earlier captured run (sbol-rs 0.2.1) is kept in the repository as superseded; only the corrected 2026-10-09 run is used here

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> It validates SBOL3 7.7× to 35.3× faster than libSBOLj3 and uses 59-71% less peak memory than other libraries to rewrite a 50 MB document.
>
> — [ebi.ac.uk/europepmc/webservices/rest/search?query=EXT_ID:43124345%2…](https://www.ebi.ac.uk/europepmc/webservices/rest/search?query=EXT_ID:43124345%20AND%20SRC:MED&format=json&resultType=core)

> | sbol-rs           |    373 |    387 |    799 |      404 | | libSBOLj3 1.0.5.2 |  1,908 |  2,176 |  4,437 |    2,062 | | sboljs 3.0.2      |    n/a |  2,459 |    n/a |      n/a | | pySBOL3 1.2       |  7,435 |  9,807 |  6,501 |    6,906 |
>
> — [github.com/SynBioDex/sbol-rs/blob/9b5ab7d6a419af4cf1a409aac59789d58…](https://github.com/SynBioDex/sbol-rs/blob/9b5ab7d6a419af4cf1a409aac59789d5847d3456/README.md)

> | sbol-rs        |    955 |    988 |  2,027 |    1,029 | | libSBOLj 2.4.0 |    n/a |  1,688 |    n/a |      n/a |
>
> — [github.com/SynBioDex/sbol-rs/blob/9b5ab7d6a419af4cf1a409aac59789d58…](https://github.com/SynBioDex/sbol-rs/blob/9b5ab7d6a419af4cf1a409aac59789d5847d3456/README.md)

> Apple M4 Max (12 performance and 4 efficiency cores), 128 GB RAM, macOS 26.6, Docker Desktop 29.4.3.
>
> — [github.com/SynBioDex/sbol-rs/blob/9b5ab7d6a419af4cf1a409aac59789d58…](https://github.com/SynBioDex/sbol-rs/blob/9b5ab7d6a419af4cf1a409aac59789d5847d3456/README.md)

> | `toggle_switch_v2` | 0.337 | 2.590 | 49.606 |
>
> — [github.com/SynBioDex/sbol-rs/blob/9b5ab7d6a419af4cf1a409aac59789d58…](https://github.com/SynBioDex/sbol-rs/blob/9b5ab7d6a419af4cf1a409aac59789d5847d3456/benches/cross-impl/README.md)

> The validators do not enforce identical rules.
>
> — [github.com/SynBioDex/sbol-rs/blob/9b5ab7d6a419af4cf1a409aac59789d58…](https://github.com/SynBioDex/sbol-rs/blob/9b5ab7d6a419af4cf1a409aac59789d5847d3456/benches/cross-impl/README.md)

> The results characterize validation API costs, not a speedup for equal rule coverage.
>
> — [github.com/SynBioDex/sbol-rs/blob/9b5ab7d6a419af4cf1a409aac59789d58…](https://github.com/SynBioDex/sbol-rs/blob/9b5ab7d6a419af4cf1a409aac59789d5847d3456/benches/cross-impl/README.md)

> FROM rust:1.93-slim-bookworm AS builder
>
> — [github.com/SynBioDex/sbol-rs/blob/9b5ab7d6a419af4cf1a409aac59789d58…](https://github.com/SynBioDex/sbol-rs/blob/9b5ab7d6a419af4cf1a409aac59789d5847d3456/benches/cross-impl/sbol-rs/Dockerfile)

</details>
