# Faint Light (plate solver)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Computer vision and OCR](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Rust plate solver serving astrometry.net's Nova API from the same index files; 32x faster than astrometry.net as installed, about 6x faster than its solver alone.

| | |
|---|---|
| **Beats** | astrometry.net's offline solver behind its local Nova API, plus ASTAP, ansvr and PlateSolve 3 |
| **Claimed result** | "10-100× faster using the same index files". Median wall time per blind solve over 256 real frames: Faint Light 0.32 s, offline astrometry.net (modified by us) 1.91 s, ansvr 7.11 s, PlateSolve 3 7.22 s, offline astrometry.net 10.1 s, ASTAP 19.9 s; "about 6× faster than the next solver and about 32× faster than an offline astrometry.net as installed". |
| **Workload** | Blind plate solves of 256 real frames (ZTF science quadrants at 0.87 degrees, TESS full-frame crops at 5.8 and 11.7 degrees), every solver reading byte-identical astrometry.net index files; warm-start and the in-memory index cache were off. |
| **Metric** | median wall time per solve; solve rate |
| **Hardware** | AMD Ryzen 9 9950X3D, 64 GB DDR5 |
| **Measured** | 2026-09 |
| **Last commit** | 2026-09-10 |
| **Platforms** | Linux, macOS and Windows (prebuilt releases; optional desktop GUI) |
| **Install** | Prebuilt release binaries, or cargo run --release -p fl-server from the repository |
| **Links** | [repository](https://github.com/fschuindt/faint_light) · [benchmark](https://nightsky.observer/faint-light/) |

## Verdict

Blind solves took a median 0.32 s against 10.1 s for astrometry.net as installed (about 32x), but about 8 s of that is astrometry.net's job queue: with the queue bypassed it took 1.91 s, so the solver-to-solver gap is about 6x. The 100x end of '10-100x' rests on ASTAP and PlateSolve 3, which solved only about a third of the blind frames, and on the widest fields Faint Light's centre sat about 2.5x further from the consensus.

**Why tier C:** First-party; benchmark scripts are in the repository and the machine is stated, but no rustc version or build flags, only medians are reported, and the author modified one of the baselines.

## Use it when

- NINA or other software that speaks the nova.astrometry.net API, especially polar alignment with many solves
- You already have astrometry.net index files and want faster blind solves

## Skip it when

- Very wide, strongly distorted fields where centre accuracy matters
- You need a mature solver: it is beta and failed 2 of the 256 blind solves

## How it is fast

Memory-maps the stock astrometry.net index files and walks their libkd kd-trees directly in Rust, with no job queue or per-solve process launch; outside the benchmark it can warm-start from recent solutions and keep relevant indexes in a RAM cache.

## What it costs

- Less accurate field centres on 11.7-degree fields than the other solvers

## Problems with the evidence

- Most of the 32x is astrometry.net's job queue; against its solver called directly the gap is about 6x
- The slowest baselines, ASTAP and PlateSolve 3, solved only about a third of the blind frames
- One machine and medians only
- With field size and position known, ASTAP's labelled time was level with Faint Light's

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-08</summary>

> Solves 10-100× faster using the same index files.
>
> — [github.com/fschuindt/faint_light/blob/e6224bb06bb407b98275227a128b0…](https://github.com/fschuindt/faint_light/blob/e6224bb06bb407b98275227a128b0dec87f198ae/README.md)

> Median wall time per blind solve over 256 real ZTF and TESS frames: Faint Light 0.32 s, offline astrometry.net (modified by us) 1.91 s, ansvr 7.11 s, PlateSolve 3 7.22 s, offline astrometry.net 10.1 s, ASTAP 19.9 s
>
> — [github.com/fschuindt/faint_light/blob/e6224bb06bb407b98275227a128b0…](https://github.com/fschuindt/faint_light/blob/e6224bb06bb407b98275227a128b0dec87f198ae/README.md)

> Faint Light is about 6× faster than the next solver and about 32× faster than an offline astrometry.net as installed.
>
> — [nightsky.observer/faint-light/](https://nightsky.observer/faint-light/)

> Benchmark machine: AMD Ryzen 9 9950X3D, 64 GB DDR5.
>
> — [nightsky.observer/faint-light/](https://nightsky.observer/faint-light/)

> The unmodified version of offline astrometry.net adds roughly 8 seconds of delay due to its job queue system.
>
> — [nightsky.observer/faint-light/](https://nightsky.observer/faint-light/)

> its field-centre solution sits about 2.5× further from the solver consensus
>
> — [nightsky.observer/faint-light/](https://nightsky.observer/faint-light/)

> PlateSolve 3 7.22 s 33.2% solved
>
> — [nightsky.observer/faint-light/](https://nightsky.observer/faint-light/)

> ASTAP 19.9 s 32.4% solved
>
> — [nightsky.observer/faint-light/](https://nightsky.observer/faint-light/)

</details>
