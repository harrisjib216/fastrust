# AirScout-RS (Rust port of the AirScout aircraft-scatter predictor)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Domain scientific simulators (ecology, neuroscience, particle transport)](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `GPL-3.0-only` · 🟢 active

> A Rust port of the C# AirScout ham-radio app whose UI starts 35x sooner but whose propagation and elevation core runs 2.4-16x slower than .NET 8.

| | |
|---|---|
| **Beats** | The C# AirScout 1.4.5.1 on .NET 8 and .NET Framework 4.8 |
| **Claimed result** | Rust vs .NET 8 medians: propagation_horizon 6669 ms vs 423 ms (15.78×); elevation_tilegen 63616 ms vs 6497 ms (9.79×); propagation_path 536 ms vs 126 ms (4.27×); adsb_decoder 89.0 µs vs 875 µs (0.10×); startup_ready 393 ms vs 13.6 s (0.03×) |
| **Workload** | Six compute functions over golden test cases, plus app startup, CPU and memory under simulated plane load |
| **Metric** | Median time per pass (ratio is Rust / C#; lower is better for Rust) |
| **Hardware** | Windows 10 22H2 VM, 4 vCPU (Xeon E3-1220), 4 GB RAM |
| **OS** | Windows 10 22H2 |
| **Toolchain** | Rust stable release build (crates/as-bench); C# Release builds on .NET 8.0.34 and .NET Framework 4.8 |
| **Measured** | 2026-12 |
| **Last commit** | 2026-12-04 |
| **Platforms** | Windows, macOS, Linux |
| **Install** | Build from source with cargo (release binaries on GitHub) |
| **Links** | [repository](https://github.com/HamRadioOnline/AirScout-RS) · [benchmark](https://github.com/HamRadioOnline/AirScout-RS/blob/657045cfaf3e0d959a82ea43fb59c8925422c931/docs/benchmarks/results.md) |

## Verdict

A pre-registered benchmark on one Windows VM shows the Rust port's app is lighter (window ready in 393 ms vs 13.6 s, CPU under load 0.36-0.43x, peak working set 0.37x), but its compute core is slower than .NET 8 on most functions: propagation_horizon 6669 ms vs 423 ms (15.78x) and elevation_tilegen 63616 ms vs 6497 ms (9.79x); only the ADS-B decoder is clearly faster (89.0 µs vs 875 µs). A Rust rewrite is not automatically faster than JIT-compiled C#.

**Why tier A:** Pre-registered protocol with hash, raw CSVs, harnesses for both runtimes in the repo, warm-up and 30 samples per case, golden-output checks before timing; first-party.

## Use it when

- You want AirScout on macOS or Linux, or a faster-starting, lower-CPU client

## Skip it when

- You want faster path and horizon computations than the C# original

## How it is fast

Native startup and a lighter UI loop cut window-ready time and CPU use; the numerical core, a line-by-line port, did not get faster and is mostly slower than the JIT-compiled C#.

## What it costs

- Private memory is 1.2x-1.6x of the original and the download is 1.4x larger

## Problems with the evidence

- One 4-vCPU VM
- Rust run with rayon default threads and with one thread; both slower on the heavy functions

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> Windows 10 VM (4 vCPU, 4 GB RAM), with a pre-registered protocol and all runs
>
> — [github.com/HamRadioOnline/AirScout-RS/blob/657045cfaf3e0d959a82ea43…](https://github.com/HamRadioOnline/AirScout-RS/blob/657045cfaf3e0d959a82ea43fb59c8925422c931/README.md)

> - Worse: the propagation and elevation core is 2.4x to 16x slower than the C#
>
> — [github.com/HamRadioOnline/AirScout-RS/blob/657045cfaf3e0d959a82ea43…](https://github.com/HamRadioOnline/AirScout-RS/blob/657045cfaf3e0d959a82ea43fb59c8925422c931/README.md)

> | compute / propagation_horizon | 770 ms (IQR 767–774, 763–793, n=30) | 423 ms (IQR 420–425, 418–436, n=30) | 6669 ms (IQR 6653–6700, 6634–6789, n=30) | 4962 ms (IQR 4954–4969, 4932–5064, n=30) | 0/0/0/0 | 8.66× | 15.78× | 6.44× | 11.74× |
>
> — [github.com/HamRadioOnline/AirScout-RS/blob/657045cfaf3e0d959a82ea43…](https://github.com/HamRadioOnline/AirScout-RS/blob/657045cfaf3e0d959a82ea43fb59c8925422c931/docs/benchmarks/results.md)

> | compute / elevation_tilegen | 9830 ms (IQR 9574–10225, 9095–11026, n=10) | 6497 ms (IQR 6250–6677, 6190–8021, n=10) | 63616 ms (IQR 63190–66298, 62087–69068, n=10) | 61912 ms (IQR 61403–63277, 60937–64577, n=10) | 0/0/0/0 | 6.47× | 9.79× | 6.30× | 9.53× |
>
> — [github.com/HamRadioOnline/AirScout-RS/blob/657045cfaf3e0d959a82ea43…](https://github.com/HamRadioOnline/AirScout-RS/blob/657045cfaf3e0d959a82ea43fb59c8925422c931/docs/benchmarks/results.md)

> | compute / propagation_path | 220 ms (IQR 219–221, 219–229, n=30) | 126 ms (IQR 125–126, 125–160, n=30) | 536 ms (IQR 535–541, 530–553, n=30) | 527 ms (IQR 526–531, 522–553, n=30) | 0/0/0/0 | 2.44× | 4.27× | 2.40× | 4.20× |
>
> — [github.com/HamRadioOnline/AirScout-RS/blob/657045cfaf3e0d959a82ea43…](https://github.com/HamRadioOnline/AirScout-RS/blob/657045cfaf3e0d959a82ea43fb59c8925422c931/docs/benchmarks/results.md)

> | compute / adsb_decoder | 1.36 ms (IQR 1.36–1.37, 1.34–1.40, n=30) | 875 µs (IQR 871–882, 864–901, n=30) | 89.0 µs (IQR 88.8–89.7, 88.5–91.4, n=30) | 88.6 µs (IQR 88.4–89.5, 88.1–91.9, n=30) | 0/0/0/0 | 0.07× | 0.10× | 0.07× | 0.10× |
>
> — [github.com/HamRadioOnline/AirScout-RS/blob/657045cfaf3e0d959a82ea43…](https://github.com/HamRadioOnline/AirScout-RS/blob/657045cfaf3e0d959a82ea43fb59c8925422c931/docs/benchmarks/results.md)

> | startup_ready | 13.6 s (IQR 13.2–15.2, 12.6–18.2, n=20) | – | 393 ms (IQR 385–437, 377–819, n=20) | – | 0/0/0/0 | 0.03× | – | – | – |
>
> — [github.com/HamRadioOnline/AirScout-RS/blob/657045cfaf3e0d959a82ea43…](https://github.com/HamRadioOnline/AirScout-RS/blob/657045cfaf3e0d959a82ea43fb59c8925422c931/docs/benchmarks/results.md)

> - Machine: Windows 10 22H2 VM, 4 vCPU (Xeon E3-1220), 4 GB RAM, 1920x1080.
>
> — [github.com/HamRadioOnline/AirScout-RS/blob/657045cfaf3e0d959a82ea43…](https://github.com/HamRadioOnline/AirScout-RS/blob/657045cfaf3e0d959a82ea43fb59c8925422c931/docs/benchmarks/results.md)

> Runtimes: C# on .NET Framework 4.8 (`net48`) and .NET 8 (`net8`), both Release builds of   `tools/bench-harness`; Rust release build of `crates/as-bench`, run twice: default (`rust`)   and with `RAYON_NUM_THREADS=1` (`rust-1t`).
>
> — [github.com/HamRadioOnline/AirScout-RS/blob/657045cfaf3e0d959a82ea43…](https://github.com/HamRadioOnline/AirScout-RS/blob/657045cfaf3e0d959a82ea43fb59c8925422c931/docs/benchmarks/protocol.md)

</details>
