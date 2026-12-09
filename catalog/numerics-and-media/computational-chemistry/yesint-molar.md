# MolAR (molecular dynamics trajectory analysis library)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Computational chemistry and cheminformatics](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `Artistic-2.0` · 🟢 active

> Rust MD-analysis library: 14.5x faster than MDAnalysis on trajectory RMSD and slightly ahead of CPPTRAJ, Gromacs and Pteros.

| | |
|---|---|
| **Beats** | MDAnalysis 2.7 (Python), the most popular MD trajectory-analysis library; also CPPTRAJ, Gromacs tools, MDTraj, VMD and Pteros (C++) |
| **Claimed result** | Large system, MolAR 0.4: RMSD fitting 6.1 s vs MDAnalysis 2.7 88.5 s (14.5x, derived from page data), CPPTRAJ 7.8 s (1.3x, derived from page data), Pteros 6.6 s; centre of mass within 1 nm 6.2 s vs CPPTRAJ 6.5 s, Pteros 152.1 s, MDAnalysis > 600 s (stopped after 10 min); trajectory extraction the same as Gromacs |
| **Workload** | Three trajectory tasks on small and large solvated systems: per-frame protein fit and RMSD; per-frame centre of mass of atoms within 1 nm of a residue or protein; extracting a selection to a new XTC. |
| **Metric** | execution time (mean of 10 runs; library start-up excluded) |
| **Hardware** | AMD Ryzen 7 PRO 6850U laptop (16 logical cores), 32 GB RAM |
| **OS** | Fedora Linux 40 |
| **Toolchain** | MolAR 0.4 built with Rust 1.80.0; Pteros with GCC 14.2.1 or clang 18.1.8 |
| **Measured** | 2024 |
| **Last commit** | 2026-12-03 |
| **Platforms** | Linux (cargo; optional Gromacs linkage); Python bindings |
| **Install** | cargo add molar |
| **Links** | [repository](https://github.com/yesint/molar) · [documentation](https://doi.org/10.1002/jcc.27536) · [benchmark](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11609497/fullTextXML) |

## Verdict

On a large system, MolAR 0.4 aligned and computed RMSD in 6.1 s against 88.5 s for MDAnalysis 2.7 (14.5x), and MDAnalysis did not finish the within-1 nm centre-of-mass task in 10 minutes (MolAR 6.2 s). Against the compiled tools the gap is small: CPPTRAJ 7.8 s and 6.5 s (1.3x and 1.05x) and Pteros 6.6 s on RMSD, with Gromacs tying MolAR on trajectory extraction. 'Outperforming popular libraries' holds in every cell, but the large gains are over the Python libraries.

**Why tier A:** First-party, but the paper states the laptop, OS, Rust and C++ compiler versions, tool versions and averaging over ten runs, and the library is public.

## Use it when

- Custom trajectory analyses that are slow in MDAnalysis or MDTraj
- You want a memory-safe compiled library rather than C++ Pteros

## Skip it when

- A stock CPPTRAJ or Gromacs command already does the analysis: the gain over them is small

## How it is fast

Compiled, bounds-check-free loops over selections with a cell-list distance search for within-queries and direct XTC reading, rather than Python-level iteration over C helpers.

## Problems with the evidence

- Paper measured MolAR 0.4; the library is now at 2.x
- First-party benchmark on a laptop

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> MolAR demonstrates an excellent performance in benchmarks outperforming popular molecular analysis libraries and tools
>
> — [ebi.ac.uk/europepmc/webservices/rest/search?query=EXT_ID:39618095%2…](https://www.ebi.ac.uk/europepmc/webservices/rest/search?query=EXT_ID:39618095%20AND%20SRC:MED&format=json&resultType=core)

> Comparison of different molecular analysis libraries and programs in three real‐world benchmark tasks for a large system.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC11609497/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11609497/fullTextXML)

> MDAnalysis 2.7</td><td align="center" valign="top" rowspan="1" colspan="1">88.5 ± 1.7</td><td align="center" valign="top" rowspan="1" colspan="1">&gt; 600</td><td align="center" valign="top" rowspan="1" colspan="1">7.8 ± 0.05</td>
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC11609497/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11609497/fullTextXML)

> CPPTRAJ 6.18.1</td><td align="center" valign="top" rowspan="1" colspan="1">7.8 ± 0.3</td><td align="center" valign="top" rowspan="1" colspan="1">6.5 ± 0.1</td><td align="center" valign="top" rowspan="1" colspan="1">7.6 ± 0.6</td>
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC11609497/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11609497/fullTextXML)

> Pteros 2.5 clang</td><td align="center" valign="top" rowspan="1" colspan="1">6.6 ± 0.08</td><td align="center" valign="top" rowspan="1" colspan="1">152.1 ± 1.4</td><td align="center" valign="top" rowspan="1" colspan="1">6.6 ± 0.06</td>
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC11609497/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11609497/fullTextXML)

> MolAR 0.4</td><td align="center" valign="top" rowspan="1" colspan="1">6.1 ± 0.1</td><td align="center" valign="top" rowspan="1" colspan="1">6.2 ± 0.2</td><td align="center" valign="top" rowspan="1" colspan="1">6.1 ± 0.1</td>
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC11609497/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11609497/fullTextXML)

> Second task is selecting the atoms within 1 nm from any atoms of a given selection
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC11609497/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11609497/fullTextXML)

> MolAR is consistently faster than all other tested techniques in all tests except the task 3 where its performance is the same as for Gromacs.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC11609497/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11609497/fullTextXML)

> MDAnalysis is again unacceptably slow for tasks 1 and 2 (for task 2 the benchmark job was terminated after 10 min without waiting for completion).
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC11609497/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11609497/fullTextXML)

> The consumer laptop with AMD Ryzen 7 PRO 6850 U CPU (16 logical cores) and 32 gb of RAM running Fedora Linux 40 was used for testing.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC11609497/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11609497/fullTextXML)

> MolAR was compiled with Rust 1.80.0.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC11609497/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11609497/fullTextXML)

</details>
