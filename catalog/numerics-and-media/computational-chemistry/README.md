# Computational chemistry and cheminformatics

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md)</sub>

**The default:** RDKit (C++/Python) or the reference implementation of each method.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**gorder (lipid order parameters from Gromacs trajectories)**](ladme-gorder.md) | Rust tool for lipid order parameters from Gromacs runs; 2.5x faster than gmx order on one thread and 6.9x on eight for an atomistic membrane, 4x-120x faster than other scripts. | A | ✅ Holds up |
| [**MolAR (molecular dynamics trajectory analysis library)**](yesint-molar.md) | Rust MD-analysis library: 14.5x faster than MDAnalysis on trajectory RMSD and slightly ahead of CPPTRAJ, Gromacs and Pteros. | A | ✅ Holds up |
| [**assembly-theory (molecular assembly index calculation)**](daymudelab-assembly-theory.md) | Rust library for molecular assembly indices; the same branch-and-bound as assembly_go runs 6.5-120x faster in Rust, and up to 410x with new bounds (1.48 h vs 13 s on 55 natural products). | C | ✅ Holds up |
| [**PHENOMS (Rust Baker-Hubbard hydrogen-bond kernel)**](popov-lab-unc-phenoms.md) | Python HDX-MS hydrogen-bond analysis package whose Rust kernel detects backbone H-bonds about 17x faster than MDTraj and 24x faster than MDAnalysis. | C | ✅ Holds up |
| [**XRD-Rust (Rust-accelerated pymatgen powder XRD calculator)**](bracerino-xrd-rust.md) | Drop-in Rust replacement for pymatgen's powder XRD calculator: about 10.8x median serial speedup on 33k MC3D structures and 10.7x on 515k COD structures, up to 19.5x with 8 threads. | C | ✅ Holds up |
| [**moyo (crystal symmetry finder in Rust; Python binding moyopy)**](spglib-moyo.md) | A Rust crystal symmetry finder from the Spglib organisation that is about 4x faster than Spglib in total over the Materials Project set, with 98% space-group agreement. | D | ✅ Holds up |
| [**BioForge (macromolecular structure preparation: cleaning, repair, protonation, solvation)**](tkanx-bio-forge.md) | Rust structure preparation library: a median 612x faster than PDBFixer, largely because it skips the OpenMM energy minimization PDBFixer always runs. | C | 🟡 Holds up in part |
| [**fastatomstruct (structural analysis of atomic simulations)**](zivgitlab-uni-muenster-de-ag-salinga-fastatomstruct.md) | Rust atomic-structure analysis library for Python; about 20x faster than MDAnalysis for an RDF, but using 36 cores against MDAnalysis's single-threaded code. | C | 🟡 Holds up in part |
| [**molly (xtc trajectory reader and writer)**](git-sr-ht-ma3ke-molly.md) | Pure Rust reader and writer for Gromacs xtc trajectories; its author estimates about 2x faster than the Gromacs xdrf C code, without published measurements. | D | 🟡 Holds up in part |
