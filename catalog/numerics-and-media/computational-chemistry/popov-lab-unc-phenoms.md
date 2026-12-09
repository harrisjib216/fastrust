# PHENOMS (Rust Baker-Hubbard hydrogen-bond kernel)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Computational chemistry and cheminformatics](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Python with a Rust (PyO3) extension` · `MIT` · 🟢 active

> Python HDX-MS hydrogen-bond analysis package whose Rust kernel detects backbone H-bonds about 17x faster than MDTraj and 24x faster than MDAnalysis.

| | |
|---|---|
| **Beats** | MDTraj baker_hubbard and MDAnalysis HydrogenBondAnalysis, the usual Python MD-analysis packages for hydrogen-bond detection |
| **Claimed result** | 3x250 frames, 2,722 atoms, 4 CPUs: Rust 0.047 s vs MDTraj 0.803 s (~17x) vs MDAnalysis 1.126 s (~24x); preprint: average 16-fold speedup (up to 100-fold) over Python MD analysis packages |
| **Workload** | Backbone hydrogen-bond detection (Baker-Hubbard criterion) over three 250-frame trajectory replicates of a 2,722-atom protein system |
| **Metric** | Kernel wall time |
| **Hardware** | Docker container capped at 4 CPUs (host not stated) |
| **OS** | Linux container (python:3.12-bookworm) |
| **Toolchain** | rustup stable at image build time, maturin develop --release |
| **Measured** | 2026 |
| **Last commit** | 2026-10-26 |
| **Platforms** | Python 3 on Linux, macOS and Windows; the Rust kernel needs a Rust toolchain when building from source |
| **Install** | pip install phenoms |
| **Links** | [repository](https://github.com/Popov-Lab-UNC/PHENOMS) · [documentation](https://popov-lab-unc.github.io/PHENOMS/) · [benchmark](https://github.com/Popov-Lab-UNC/PHENOMS/blob/e7da266130dae0297849c58a01f02f59a0309ee3/README.md) |

## Verdict

The repository's containerized kernel benchmark has the multithreaded Rust Baker-Hubbard kernel at 0.047 s against 0.803 s for MDTraj and 1.126 s for MDAnalysis on 3 x 250 frames of a 2,722-atom system (about 17x and 24x), in line with the preprint's average 16-fold (up to 100-fold) speedup. The docs say the three paths are not identical hydrogen-bond definitions and that the MDAnalysis figure includes multiprocessing start-up, so treat the ratios as indicative.

**Why tier C:** First-party; the benchmark script and Dockerfile are public and pinned to a 4-CPU container, but the host CPU and the Rust version (rustup stable at build time) are not stated, and the preprint's per-case numbers are not on a quotable page.

## Use it when

- Per-frame hydrogen-bond occupancy over many replicates or long trajectories
- You want individual H-bond resolution for HDX-MS interpretation without waiting on MDAnalysis

## Skip it when

- You need MDAnalysis's exact hydrogen-bond definition or its selection options
- A single short trajectory where the analysis already takes seconds

## How it is fast

The Baker-Hubbard donor-hydrogen-acceptor search runs as a compiled PyO3 extension, with frames split across a rayon thread pool, instead of NumPy-vectorized MDTraj code or MDAnalysis's per-frame Python analysis loop with multiprocessing workers.

## What it costs

- Building from source needs a Rust toolchain; without one PHENOMS falls back to MDTraj for detection

## Problems with the evidence

- The three code paths do not use identical hydrogen-bond definitions, per the benchmark docs
- The MDAnalysis timing includes multiprocessing start-up, which the docs say varies by OS
- Authors' own benchmark on one small system; the preprint (October 2026) is not peer reviewed

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> Kernel timing (Docker, 4 CPUs, 3×250 frames, 2,722 atoms): Rust **0.047 s** vs MDTraj **0.803 s** (~17×) vs MDAnalysis **1.126 s** (~24×).
>
> — [github.com/Popov-Lab-UNC/PHENOMS/blob/e7da266130dae0297849c58a01f02…](https://github.com/Popov-Lab-UNC/PHENOMS/blob/e7da266130dae0297849c58a01f02f59a0309ee3/README.md)

> PHENOMS employs a multithreaded, Rust-accelerated computational engine that achieved an average 16-fold speedup (up to 100-fold) over widely used Python-based MD analysis packages in our benchmarks
>
> — [ebi.ac.uk/europepmc/webservices/rest/search?query=EXT_ID:PPR1354124…](https://www.ebi.ac.uk/europepmc/webservices/rest/search?query=EXT_ID:PPR1354124%20AND%20SRC:PPR&format=json&resultType=core)

> for semantics of the three paths (they are not identical chemistry definitions).
>
> — [github.com/Popov-Lab-UNC/PHENOMS/blob/e7da266130dae0297849c58a01f02…](https://github.com/Popov-Lab-UNC/PHENOMS/blob/e7da266130dae0297849c58a01f02f59a0309ee3/docker/README.md)

> The MDAnalysis comparison uses `HydrogenBondAnalysis(..., backend="multiprocessing")`, whose per-call startup cost depends on the OS process-start method
>
> — [github.com/Popov-Lab-UNC/PHENOMS/blob/e7da266130dae0297849c58a01f02…](https://github.com/Popov-Lab-UNC/PHENOMS/blob/e7da266130dae0297849c58a01f02f59a0309ee3/docker/README.md)

> RUN curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y --default-toolchain stable
>
> — [github.com/Popov-Lab-UNC/PHENOMS/blob/e7da266130dae0297849c58a01f02…](https://github.com/Popov-Lab-UNC/PHENOMS/blob/e7da266130dae0297849c58a01f02f59a0309ee3/docker/benchmark-one-cpu.Dockerfile)

</details>
