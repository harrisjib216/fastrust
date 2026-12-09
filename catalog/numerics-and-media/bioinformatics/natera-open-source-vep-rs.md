# vep-rs (Rust reimplementation of Ensembl VEP)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Drop-in Rust Ensembl VEP: 361-488x faster than VEP 116.3 with --fork 16 on population VCFs, matching its consequence calls.

| | |
|---|---|
| **Beats** | Ensembl VEP 116.3 (Perl), the reference variant-effect annotator, run offline with a cache and --fork 16; fastVEP v0.6.2 as the other Rust reimplementation |
| **Claimed result** | v1.1.0 vs Ensembl VEP 116.3, four population datasets: 771 s vs 376,416 s on ARM (488x), 1,098 s vs 395,753 s on x86 (361x); up to 637x on gnomAD v4.1 with compressed output; vs fastVEP v0.6.2 12.0x (ARM) and 9.8x (x86); preprint (v0.1.0): 101×-284× on ARM and 78.3×-192× on x86 |
| **Workload** | Annotating gnomAD v4.1, gnomAD v2.1.1, 1000 Genomes Phase 3 and 1000 Genomes high-coverage (sites-only, 1,179,639,224 variants) plus two ClinVar releases with the Ensembl cache. |
| **Metric** | wall time (sum of per-chromosome medians of 5 machines for vep-rs; one reference run per chromosome for VEP) |
| **Hardware** | AWS c9gd.8xlarge (Graviton5, 32 vCPU) and c8id.8xlarge (8th-gen Intel, 32 vCPU); VEP on 12xlarge for gnomAD v4.1 chr1-3 |
| **Toolchain** | vep-rs v1.1.0 release binaries; Ensembl VEP 116.3; fastVEP v0.6.2 |
| **Measured** | 2026 |
| **Last commit** | 2026-12-02 |
| **Platforms** | Linux x86_64/aarch64, macOS (binaries, Bioconda, Docker) |
| **Install** | conda install -c conda-forge -c bioconda vep-rs (or release binaries) |
| **Links** | [repository](https://github.com/natera-open-source/vep-rs) · [documentation](https://doi.org/10.64898/2026.09.22.753614) · [benchmark](https://github.com/natera-open-source/vep-rs/blob/c0067b64d51f326bafb3cee7b86061ae0160b626/docs/benchmarks/current-release.md) |

## Verdict

On four population datasets totalling 1.18 billion variants, vep-rs v1.1.0 took 771 s against 376,416 s for Ensembl VEP 116.3 on ARM Graviton5 (488x) and 1,098 s against 395,753 s on x86 (361x), with adjusted F1 1.0 against VEP's own output. The harness gives VEP the same --fork 16 on the same instance class (and a larger one where it ran out of memory), so this is not a threads trick; the gain comes from replacing per-variant Perl with compiled code. VEP was timed once per chromosome against medians of five machines for vep-rs. The preprint, on v0.1.0, reported 78.3-284x. Against fastVEP the gain is 12.0x (ARM) and 9.8x (x86) over the population sets but only 1.6-3.2x on ClinVar.

**Why tier A:** First-party, but instance types, versions, flags, protocol, per-chromosome records and the measurement scripts are in the repository; the Rust toolchain of the timed binaries is not stated.

## Use it when

- Annotating biobank- or population-scale VCFs with VEP-compatible output
- Pipelines keyed on VEP consequence terms that need to run in minutes rather than days

## Skip it when

- You rely on a VEP plugin outside the 31 it supports

## How it is fast

Compiled consequence and HGVS logic over a preloaded transcript cache with multi-threaded chunking, replacing VEP's per-variant Perl object handling and forked workers.

## Problems with the evidence

- First-party benchmark
- VEP timed once per chromosome, vep-rs as the median of 5 machines
- Gains over fastVEP are small on ClinVar

## Evidence

<details>
<summary>16 quotes from the sources, checked 2026-12-09</summary>

> Timed on 20 independent machines per engine and architecture, vep-rs is faster than VEP by 101×-284× on ARM (geometric mean 176×) and 78.3×-192× on x86 (geometric mean 135×).
>
> — [ebi.ac.uk/europepmc/webservices/rest/search?query=EXT_ID:PPR1330849…](https://www.ebi.ac.uk/europepmc/webservices/rest/search?query=EXT_ID:PPR1330849%20AND%20SRC:PPR&format=json&resultType=core)

> (release v0.1.0, archived at
>
> — [ebi.ac.uk/europepmc/webservices/rest/search?query=EXT_ID:PPR1330849…](https://www.ebi.ac.uk/europepmc/webservices/rest/search?query=EXT_ID:PPR1330849%20AND%20SRC:PPR&format=json&resultType=core)

> The population datasets hold 1,179,639,224 variants in all.
>
> — [github.com/natera-open-source/vep-rs/blob/c0067b64d51f326bafb3cee7b…](https://github.com/natera-open-source/vep-rs/blob/c0067b64d51f326bafb3cee7b86061ae0160b626/docs/benchmarks/current-release.md)

> | Dataset | vep-rs v1.1.0 (s) | Ensembl VEP 116.3 (s) | Times faster |
>
> — [github.com/natera-open-source/vep-rs/blob/c0067b64d51f326bafb3cee7b…](https://github.com/natera-open-source/vep-rs/blob/c0067b64d51f326bafb3cee7b86061ae0160b626/docs/benchmarks/current-release.md)

> | Dataset | vep-rs v1.1.0 (s) | fastVEP v0.6.2 (s) | Times faster |
>
> — [github.com/natera-open-source/vep-rs/blob/c0067b64d51f326bafb3cee7b…](https://github.com/natera-open-source/vep-rs/blob/c0067b64d51f326bafb3cee7b86061ae0160b626/docs/benchmarks/current-release.md)

> ### ARM (c9gd.8xlarge)
>
> — [github.com/natera-open-source/vep-rs/blob/c0067b64d51f326bafb3cee7b…](https://github.com/natera-open-source/vep-rs/blob/c0067b64d51f326bafb3cee7b86061ae0160b626/docs/benchmarks/current-release.md)

> | All four population datasets | 771 | 376,416 | 488 |
>
> — [github.com/natera-open-source/vep-rs/blob/c0067b64d51f326bafb3cee7b…](https://github.com/natera-open-source/vep-rs/blob/c0067b64d51f326bafb3cee7b86061ae0160b626/docs/benchmarks/current-release.md)

> | All four population datasets | 771 | 9,281 | 12.0 |
>
> — [github.com/natera-open-source/vep-rs/blob/c0067b64d51f326bafb3cee7b…](https://github.com/natera-open-source/vep-rs/blob/c0067b64d51f326bafb3cee7b86061ae0160b626/docs/benchmarks/current-release.md)

> ### x86 (c8id.8xlarge)
>
> — [github.com/natera-open-source/vep-rs/blob/c0067b64d51f326bafb3cee7b…](https://github.com/natera-open-source/vep-rs/blob/c0067b64d51f326bafb3cee7b86061ae0160b626/docs/benchmarks/current-release.md)

> | All four population datasets | 1,098 | 395,753 | 361 |
>
> — [github.com/natera-open-source/vep-rs/blob/c0067b64d51f326bafb3cee7b…](https://github.com/natera-open-source/vep-rs/blob/c0067b64d51f326bafb3cee7b86061ae0160b626/docs/benchmarks/current-release.md)

> | All four population datasets | 1,098 | 10,783 | 9.8 |
>
> — [github.com/natera-open-source/vep-rs/blob/c0067b64d51f326bafb3cee7b…](https://github.com/natera-open-source/vep-rs/blob/c0067b64d51f326bafb3cee7b86061ae0160b626/docs/benchmarks/current-release.md)

> | ClinVar (GRCh38) | 8.25 | 12.99 | 1.6 |
>
> — [github.com/natera-open-source/vep-rs/blob/c0067b64d51f326bafb3cee7b…](https://github.com/natera-open-source/vep-rs/blob/c0067b64d51f326bafb3cee7b86061ae0160b626/docs/benchmarks/current-release.md)

> Up to 637x faster on gnomAD v4.1 with compressed output on ARM (Graviton5)
>
> — [github.com/natera-open-source/vep-rs/blob/c0067b64d51f326bafb3cee7b…](https://github.com/natera-open-source/vep-rs/blob/c0067b64d51f326bafb3cee7b86061ae0160b626/README.md)

> For vep-rs and fastVEP, the median of 5 independent machine measurements per cell on both architectures, with `--fork 16` on sites-only inputs.
>
> — [github.com/natera-open-source/vep-rs/blob/c0067b64d51f326bafb3cee7b…](https://github.com/natera-open-source/vep-rs/blob/c0067b64d51f326bafb3cee7b86061ae0160b626/docs/benchmarks/method.md)

> Ensembl VEP 116.3's figures are its single reference run per chromosome of the same inputs under the same protocol.
>
> — [github.com/natera-open-source/vep-rs/blob/c0067b64d51f326bafb3cee7b…](https://github.com/natera-open-source/vep-rs/blob/c0067b64d51f326bafb3cee7b86061ae0160b626/docs/benchmarks/method.md)

> --buffer_size 5000 --fork 16 --fasta /work/ref.fa
>
> — [github.com/natera-open-source/vep-rs/blob/c0067b64d51f326bafb3cee7b…](https://github.com/natera-open-source/vep-rs/blob/c0067b64d51f326bafb3cee7b86061ae0160b626/scripts/concordance/run_clone_measurement.sh)

</details>
