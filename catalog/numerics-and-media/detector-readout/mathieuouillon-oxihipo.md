# oxihipo (Rust reader for CLAS12 HIPO files, with Python bindings)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Detector readout and raw-data verification](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (PyO3 bindings, NumPy/Awkward/Arrow outputs)` · `MIT` · 🟢 active

> A Rust HIPO reader that matches the C++ and Java readers per event, avoids Java's cold-start cost, and pulls ahead with its columnar API on many cores.

| | |
|---|---|
| **Beats** | The experiment's own HIPO readers: the C++ hipo4 library and the Java jnp-hipo4 reader |
| **Claimed result** | 200k events, LZ4, warm ms: iterate only 6.0 vs C++ 16.3 / Java 6.7; two columns 15.8 vs 17.3 / 9.7 (Java faster); all 8 columns 33.0 vs 19.9 / 16.4 (slower); cold two columns 17.2 vs 18.3 / 40.0; columnar all 8 columns 16.9 (1 thread), 7.1 (all cores) |
| **Workload** | Reading REC::Particle bank columns from a 200k-event LZ4-compressed CLAS12 HIPO file |
| **Metric** | ms per pass over 200k events: warm = best of 10 in-process passes, cold = first pass in a fresh process |
| **Hardware** | Apple Silicon (Apple M4 Pro for the Python vs Rust run) |
| **OS** | macOS |
| **Toolchain** | C++ hipo4 and Java jnp-hipo4 4.3-SNAPSHOT readers built per the harness README |
| **Last commit** | 2026-07-31 |
| **Platforms** | Wheels for Linux, macOS, Windows (CPython 3.10+) |
| **Install** | pip install oxihipo |
| **Links** | [repository](https://github.com/mathieuouillon/oxihipo) · [documentation](https://pypi.org/project/oxihipo/) · [benchmark](https://github.com/mathieuouillon/oxihipo/blob/fb074ee809c4c4c22d95a8587e4b249ff1c96664/benches/cross-impl/README.md) |

## Verdict

An unusually honest cross-implementation table with a checksum gate. Event by event on one thread, Rust wins only when no bank is read (6.0 ms vs C++ 16.3, Java 6.7); warm Java wins one- and two-column reads (10.1 and 9.7 ms vs Rust 13.0 and 15.8), and C++ beats Rust 1.7x on all 8 columns (19.9 vs 33.0 ms). Java's advantage disappears on a cold pass (40.0 ms vs Rust 17.2 for two columns), which is what short batch jobs pay. Rust's columnar API reads all 8 columns in 16.9 ms on one thread (vs C++ 19.9, warm Java 16.4) and 7.1 ms on all cores. The committed results file matches the README.

**Why tier A:** First-party, with a public cross-language harness, a checksum validity gate, warm (best of 10) and cold numbers, committed raw results and build instructions for each reader; the hardware is given only as Apple Silicon (M4 Pro for the Python run) and the harness is not run in CI.

## Use it when

- You analyse CLAS12 HIPO data from Python and want NumPy/Awkward arrays at near-native speed
- Short or per-file batch jobs where the JVM's cold start dominates

## Skip it when

- You loop event by event over many columns: C++ and warm Java are faster there

## How it is fast

Columnar reads decode whole columns per record in Rust behind a released GIL and hand them to NumPy without copying, optionally across all cores.

## What it costs

- Columnar API rather than event loops for best speed

## Problems with the evidence

- Per-event API is 1.7x slower than C++ when reading all columns
- Hardware only described as Apple Silicon; not run in CI

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> | iterate only, no bank | **6.0** | 16.3 | 6.7 | | one column (`pid`) | 13.0 | 16.9 | **10.1** | | two columns (`pid,px`) | 15.8 | 17.3 | **9.7** | | all 8 columns | 33.0 | **19.9** | 16.4 | | *cold, two columns* | **17.2** | 18.3 | 40.0 |
>
> — [github.com/mathieuouillon/oxihipo/blob/fb074ee809c4c4c22d95a8587e4b…](https://github.com/mathieuouillon/oxihipo/blob/fb074ee809c4c4c22d95a8587e4b249ff1c96664/README.md)

> | Rust, all 8 columns | 16.9 | **7.1** | | Python, all 8 columns | 14.8 | 7.3 |
>
> — [github.com/mathieuouillon/oxihipo/blob/fb074ee809c4c4c22d95a8587e4b…](https://github.com/mathieuouillon/oxihipo/blob/fb074ee809c4c4c22d95a8587e4b249ff1c96664/README.md)

> Same file, same work, each using its own documented fast path; every implementation prints a checksum and the run is only valid if they all agree. 200k events, LZ4, Apple Silicon.
>
> — [github.com/mathieuouillon/oxihipo/blob/fb074ee809c4c4c22d95a8587e4b…](https://github.com/mathieuouillon/oxihipo/blob/fb074ee809c4c4c22d95a8587e4b249ff1c96664/README.md)

> CLAS12 file (598,738 events, 4.7 M particles; Apple M4 Pro, all cores, warm cache):
>
> — [github.com/mathieuouillon/oxihipo/blob/fb074ee809c4c4c22d95a8587e4b…](https://github.com/mathieuouillon/oxihipo/blob/fb074ee809c4c4c22d95a8587e4b249ff1c96664/README.md)

> Apple Silicon, macOS, LZ4 unless stated. `warm` = best of 10 in-process passes; `cold` = the first pass in a fresh process. Serial (`threads=1`) unless stated.
>
> — [github.com/mathieuouillon/oxihipo/blob/fb074ee809c4c4c22d95a8587e4b…](https://github.com/mathieuouillon/oxihipo/blob/fb074ee809c4c4c22d95a8587e4b249ff1c96664/benches/cross-impl/README.md)

> perevent	rust	wide	0.03523	0.03302	200000	2170341596.656 perevent	cpp	wide	0.02074	0.01993	200000	2170341596.656
>
> — [github.com/mathieuouillon/oxihipo/blob/fb074ee809c4c4c22d95a8587e4b…](https://github.com/mathieuouillon/oxihipo/blob/fb074ee809c4c4c22d95a8587e4b249ff1c96664/benches/cross-impl/results.tsv)

> JAR=/path/to/jnp-hipo4-4.3-SNAPSHOT-all.jar
>
> — [github.com/mathieuouillon/oxihipo/blob/fb074ee809c4c4c22d95a8587e4b…](https://github.com/mathieuouillon/oxihipo/blob/fb074ee809c4c4c22d95a8587e4b249ff1c96664/benches/cross-impl/README.md)

</details>
