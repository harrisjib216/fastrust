# BioForge (macromolecular structure preparation: cleaning, repair, protonation, solvation)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Computational chemistry and cheminformatics](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Rust structure preparation library: a median 612x faster than PDBFixer, largely because it skips the OpenMM energy minimization PDBFixer always runs.

| | |
|---|---|
| **Beats** | PDBFixer 1.12.0 (Python on OpenMM 8.5.0), the usual structure-preparation tool before MD; PDB2PQR 3.7.1 (Python) also timed |
| **Claimed result** | Single-threaded, 19 structures both completed: median 612 × faster than PDBFixer (range 148–9567 ×); 3.8M-atom 9MJN in 5.1 s at 1.1 GB vs PDBFixer error at 273 GB |
| **Workload** | Cleaning, template-based missing-atom repair and protonation at pH 7.4 of 22 PDB structures from 1,439 to 3,819,839 atoms; missing-residue insertion off; median of five runs after one warmup. |
| **Metric** | time (wall clock, I/O excluded) and peak memory (VmHWM) |
| **Hardware** | Intel Xeon Platinum 8352Y @ 2.20 GHz, 503 GB RAM; single thread |
| **Toolchain** | BioForge 0.4.1, PDBFixer 1.12.0 (OpenMM 8.5.0), PDB2PQR 3.7.1 (Python 3.13.12) |
| **Measured** | 2026 |
| **Last commit** | 2026-03-27 |
| **Platforms** | Linux, macOS, Windows; WebAssembly (npm bio-forge-wasm) |
| **Install** | cargo install bio-forge (or cargo add bio-forge) |
| **Links** | [repository](https://github.com/TKanX/bio-forge) · [documentation](https://docs.rs/bio-forge) · [benchmark](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13657428/fullTextXML) |

## Verdict

In Bioinformatics, single-threaded on a Xeon Platinum 8352Y with file I/O excluded, BioForge 0.4.1 was a median 612x faster than PDBFixer (range 148-9567x) with a median 28x less memory on the 19 structures both finished, and prepared a 3.8M-atom structure in 5.1 s and 1.1 GB where PDBFixer failed at 273 GB. The two do not do the same work, though: PDBFixer always runs OpenMM energy minimization during heavy-atom and hydrogen placement and this cannot be turned off, while BioForge places atoms by closed-form Kabsch template alignment with no minimization. Much of the 612x is the minimization BioForge skips, so the result is a faster, cruder preparation, not a faster PDBFixer.

**Why tier C:** First-party; versions, hardware, warmup and repeat counts are stated and the version is archived, but the tools differ in what they compute and the Rust toolchain is not given.

## Use it when

- Preparing very large assemblies (millions of atoms) that PDBFixer cannot finish
- Embedding structure cleanup in a Rust or browser (WASM) pipeline

## Skip it when

- You want PDBFixer's minimized placements or missing-residue loop modelling, which BioForge does not do

## How it is fast

Each residue is repaired by one closed-form Kabsch SVD alignment to a template and protonated by pKa thresholds, independently and in parallel with rayon, so cost is linear in atom count; there is no force-field minimization step.

## What it costs

- No energy minimization and no missing-residue insertion

## Problems with the evidence

- First-party benchmark
- PDBFixer's time includes OpenMM energy minimization that cannot be disabled and that BioForge does not perform

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> . On the 19 structures completed by both BioForge and PDBFixer, BioForge is a median
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC13657428/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13657428/fullTextXML)

> 612
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC13657428/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13657428/fullTextXML)

> faster (range 148–
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC13657428/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13657428/fullTextXML)

> 9567
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC13657428/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13657428/fullTextXML)

> for PDB2PQR, completing the 3.8M-atom 9MJN in 5.1 s at 1.1 GB peak (PDBFixer: error, 273 GB); PDB2PQR is limited to fewer than 100 000 atoms.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC13657428/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13657428/fullTextXML)

> BioForge 0.4.1, PDBFixer 1.12.0 (OpenMM 8.5.0), and PDB2PQR 3.7.1 (PROPKA 3.5.1, Python 3.13.12) were benchmarked on 22 PDB structures (
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC13657428/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13657428/fullTextXML)

> All runs were single-threaded on an Intel Xeon Platinum 8352Y (2.20 GHz, 503 GB RAM) to isolate algorithmic efficiency; PDB2PQR provides no multi-threaded mode.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC13657428/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13657428/fullTextXML)

> PDBFixer performs the same logical steps but unconditionally invokes OpenMM energy minimization during both heavy-atom and hydrogen placement; this behaviour is intrinsic to PDBFixer’s design and cannot be disabled.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC13657428/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13657428/fullTextXML)

</details>
