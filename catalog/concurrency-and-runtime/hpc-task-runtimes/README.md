# HPC task runtimes and workflow managers

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md)</sub>

**The default:** Dask (dask/distributed, with Dask-JobQueue), or Slurm/PBS job arrays.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**HyperQueue (task runtime for HPC clusters)**](it4innovations-hyperqueue.md) | Rust task runtime for HPC clusters; in its author's thesis, 13-50x lower makespan than Dask on 100 000 empty tasks and 5.5x on 76.8 ms tasks, but about even for long tasks. | A | ✅ Holds up |
