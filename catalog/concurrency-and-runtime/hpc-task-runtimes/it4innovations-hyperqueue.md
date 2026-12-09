# HyperQueue (task runtime for HPC clusters)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [HPC task runtimes and workflow managers](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (server, worker and CLI) with a Python API` · `MIT` · 🟢 active

> Rust task runtime for HPC clusters; in its author's thesis, 13-50x lower makespan than Dask on 100 000 empty tasks and 5.5x on 76.8 ms tasks, but about even for long tasks.

| | |
|---|---|
| **Beats** | Dask (dask/distributed 2024.7.0 on CPython 3.10.8), tuned in three worker layouts per node |
| **Claimed result** | Makespan in seconds on 1/2/4 nodes, 100 000 empty tasks: Dask (1p/128t) 120.9/92.4/109.6, Dask (8p/16t) 129.1/121.1/119.4, Dask (128p/1t) 129.7/121.8/144.5, HyperQueue 9.1/4.4/2.2, HyperQueue zero-worker mode 1.1/0.6/0.6. On 1/2/4/8 nodes, 50 000 tasks of 0.0768s: Dask (1p/128t) 82.6/44.3/28.1/21.6, HyperQueue 30.7/15.4/7.8/3.9; 1000 tasks of 3.84s: Dask (1p/128t) 31.7/16.8/8.8/4.4, HyperQueue 30.7/15.4/7.7/3.9. Ratios 1.1x-50x (derived from page data) |
| **Workload** | Run task graphs without dependencies (sleep tasks sized for a 30 s single-node makespan, or empty tasks) on 1-8 Karolina CPU nodes; HyperQueue spawns a process per task, Dask runs Python functions in 1, 8 or 128 worker processes per node. |
| **Metric** | time |
| **Hardware** | Karolina CPU nodes: 2x AMD EPYC 7H12 (128 cores, SMT off), 256 GiB DDR4 |
| **OS** | Rocky Linux 8 (kernel 4.18.0) |
| **Toolchain** | dask/distributed 2024.7.0 on CPython 3.10.8 |
| **Measured** | 2024 |
| **Last commit** | 2026-12-01 |
| **Platforms** | Linux clusters, with or without Slurm/PBS; single static binary |
| **Install** | Download the hq binary from the GitHub releases (Python API: pip install hyperqueue) |
| **Links** | [repository](https://github.com/It4innovations/hyperqueue) · [documentation](https://it4innovations.github.io/hyperqueue/) · [benchmark](https://kobzol.github.io/phd/) |

## Verdict

The PhD thesis of a HyperQueue author benchmarks it against Dask on the Karolina supercomputer. With 100 000 empty tasks, HyperQueue's makespan is 9.1/4.4/2.2 s on 1/2/4 nodes against at least 120.9/92.4/109.6 s for the best Dask layout (13x-50x), and Dask gets slower as nodes are added. With 50 000 tasks of 76.8 ms on 8 nodes it is 3.9 s vs 21.6 s at best (5.5x). With 1000 multi-second tasks the two are close (3.9 s vs 4.4 s on 8 nodes). The thesis notes this is a best case for Dask, whose tasks are in-process Python functions, while HyperQueue spawns a process per task. The advantage holds for large, fine-grained task graphs.

**Why tier A:** Written by a HyperQueue author (first-party), but the experiment scripts are in the repository's benchmarks directory, and the hardware, OS, Dask and Python versions and the method are stated.

## Use it when

- You run tens of thousands of short tasks (seconds or less) across HPC nodes
- Your tasks are programs rather than Python functions, or need resource requirements such as GPUs or fractional resources

## Skip it when

- Your workflow is Python functions passing in-memory data between tasks: Dask moves outputs directly between workers and HyperQueue does not
- A few hundred long tasks, where Dask was within about 13% on 8 nodes

## How it is fast

One Rust server schedules for all nodes with a lightweight work-stealing scheduler and a compact protocol, and each worker manages all cores of its node, so per-task overhead stays near a millisecond and does not grow with worker count. Dask's Python scheduler pays per-task and per-worker overhead in the interpreter, which grows as workers are added.

## What it costs

- A separate server and workers to deploy, not a Python library
- No direct task-to-task data transfer

## Problems with the evidence

- First-party measurements by a HyperQueue author, each run only once
- Series values are read from figure data labels in the HTML rendering of the thesis; the legend order gives the mapping
- Dask runs Python functions in-process while HyperQueue starts a process per task, which the thesis calls a best case for Dask

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> We have evaluated dask/distributed 2024.7.0 running under CPython 3.10.8
>
> — [kobzol.github.io/phd/](https://kobzol.github.io/phd/)

> of Karolina has two AMD EPYC™ 7H12 2.6 GHz 64 core CPUs, for a total of 128 cores
>
> — [kobzol.github.io/phd/](https://kobzol.github.io/phd/)

> 120.992.4109.6129.1121.1119.4129.7121.8144.59.14.42.21.10.60.6100 000 tasksScalability of Dask vs HyperQueue (empty task)Task runtimeDask (1p/128t)Dask (8p/16t)Dask (128p/1t)HQHQ (zero worker)
>
> — [kobzol.github.io/phd/](https://kobzol.github.io/phd/)

> 82.644.328.121.644.429.622.924.343.236.937.236.530.715.47.83.950 000 tasks, task duration 0.0768sScalability of Dask vs HyperQueue (target makespan 30s)Task runtimeDask (1p/128t)Dask (8p/16t)Dask (128p/1t)HyperQueue
>
> — [kobzol.github.io/phd/](https://kobzol.github.io/phd/)

> 31.716.88.84.431.316.78.24.431.516.410.46.930.715.47.73.91000 tasks, task duration 3.84s
>
> — [kobzol.github.io/phd/](https://kobzol.github.io/phd/)

> Dask is able to scale relatively well in all three conﬁgurations, although it is still slightly slower
>
> — [kobzol.github.io/phd/](https://kobzol.github.io/phd/)

> Note that this benchmark actually presents a sort of a best-case scenario for Dask.
>
> — [kobzol.github.io/phd/](https://kobzol.github.io/phd/)

> Here we can observe a large diﬀerence betweenthe inner overhead of HyperQueue and Dask, which struggles to keep up with large amounts ofvery short tasks.
>
> — [kobzol.github.io/phd/](https://kobzol.github.io/phd/)

> One of HyperQueue's authors has written a [PhD thesis](https://kobzol.github.io/phd) titled `Ergonomics and efficiency of workflows on HPC clusters`
>
> — [github.com/It4innovations/hyperqueue/blob/1d383664996fde0fcf27a06dc…](https://github.com/It4innovations/hyperqueue/blob/1d383664996fde0fcf27a06dc6218f491186565c/docs/other-tools.md)

</details>
