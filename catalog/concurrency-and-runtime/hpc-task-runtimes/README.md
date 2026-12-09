# HPC task runtimes and workflow managers

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md)</sub>

**The default:** Dask (dask/distributed, with Dask-JobQueue), or Slurm/PBS job arrays.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**HyperQueue (task runtime for HPC clusters)**](it4innovations-hyperqueue.md) | Rust task runtime for HPC clusters; in its author's thesis, 13-50x lower makespan than Dask on 100 000 empty tasks and 5.5x on 76.8 ms tasks, but about even for long tasks. | A | ✅ Holds up |
| [**RSDS (Rust reimplementation of the Dask distributed server and scheduler)**](it4innovations-rsds.md) | Rust drop-in for Dask's central server: 1.28x geomean speedup on one node and 1.66x on seven in 2020, but it is no longer developed and needs a patched Dask. | A | 🟡 Holds up in part |
| [**DRust (ownership-based distributed shared memory for Rust programs)**](uclasystem-drust.md) | Research distributed shared memory that runs Rust programs across servers; 2.0x GAM and 9.5x Grappa on average in its OSDI 2024 paper, on InfiniBand only. | C | 🟡 Holds up in part |
