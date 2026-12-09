# Veloxity (Rust UAV flight-control firmware for ROSflight)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Embedded and no_std](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (no_std firmware)` · `BSD-3-Clause` · 🟢 active

> Rust rewrite of the ROSflight UAV firmware; same flash size and tracking, with about 24% lower mean command round-trip time but slightly worse minimum and 99th-percentile latency.

| | |
|---|---|
| **Beats** | The ROSflight C/C++ firmware it was modelled on, on the same STM32H743 Pixracer Pro flight controller |
| **Claimed result** | Command-echo round trip at 400 Hz (ms, ROSflight vs Veloxity): mean 0.974 vs 0.738 (approximately 24%), max 5.733 vs 3.415, 95th pct 1.713 vs 1.646, but min 0.162 vs 0.176 and 99th pct 1.814 vs 1.887; 417 duplicate echoes and 5 missing responses for ROSflight vs 0. Raw flash image 415,640 vs 412,352 bytes (0.79% smaller) |
| **Workload** | A Raspberry Pi 5 companion computer publishes 71,999 offboard commands at 400 Hz over USB serial (921,600 baud) for 180 s and times each firmware echo; release-build flash footprint; software-in-the-loop and outdoor waypoint following. |
| **Metric** | latency |
| **Hardware** | Pixracer Pro flight controller (STM32H743) with a Raspberry Pi 5 companion computer |
| **OS** | Bare-metal firmware; ROS 2 on the companion |
| **Measured** | 2026-11 |
| **Last commit** | 2026-10-08 |
| **Platforms** | STM32H743-based flight controllers (Pixracer Pro); software-in-the-loop on Linux |
| **Install** | Build and flash from a clone of the repository |
| **Links** | [repository](https://github.com/byu-magicc/veloxity) · [documentation](https://magicc.byu.edu/veloxity/) · [benchmark](https://arxiv.org/html/2610.41053v2) |

## Verdict

The paper claims functional parity with improved performance. The measured improvement is modest and mixed. On a 400 Hz command-echo test over USB serial, mean round-trip time drops from 0.974 to 0.738 ms (about 24%) and the maximum from 5.733 to 3.415 ms, but the minimum and 99th percentile are slightly higher. ROSflight's worst delays (up to 88 ms) came from 417 duplicate echoes that Veloxity does not produce. The flash image is 0.79% smaller. Flight tracking is comparable to ROSflight and PX4 rather than faster.

**Why tier C:** First-party; hardware and test protocol are stated and the code is public, but there is no toolchain or build-flag detail and only one test run per firmware.

## Use it when

- You run ROSflight/ROScopter research stacks and want memory-safe firmware on the same hardware
- You need the same flash budget as the C/C++ firmware

## Skip it when

- You need PX4 or ArduPilot's feature set
- You expect a control-loop speedup: tracking performance is comparable, not better

## How it is fast

A memory-safe Rust firmware that prioritises high-rate IMU processing and control on the same microcontroller; the latency gain is mostly the absence of ROSflight's duplicate and delayed echoes rather than faster computation.

## What it costs

- Deliberately limited feature set compared with PX4 or ArduPilot

## Problems with the evidence

- First-party evaluation of one 180 s echo run per firmware
- PX4 and ROSflight flight data come from an earlier study, not a side-by-side flight
- Minimum and 99th-percentile latency are slightly worse

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> Veloxity lowers the mean round-trip time from 0.974 ms to 0.738 ms (approximately 24%), and also lowers the maximum and 95th percentiles. Minimum and 99th percentile delays remain slightly higher.
>
> — [arxiv.org/html/2610.41053v2](https://arxiv.org/html/2610.41053v2)

> Firmware Mean Min Max 95th pct. 99th pct. ROSflight 0.974 0.162 5.733 1.713 1.814 Veloxity 0.738 0.176 3.415 1.646 1.887
>
> — [arxiv.org/html/2610.41053v2](https://arxiv.org/html/2610.41053v2)

> The ROSflight firmware failed to echo five commands, and returned 417 duplicate echoes (which all arrived after 7.5 ms). Those duplicates account for the ROSflight firmware's large delays reaching up to 88.059 ms.
>
> — [arxiv.org/html/2610.41053v2](https://arxiv.org/html/2610.41053v2)

> measurement rosflight veloxity published commands 71,999 71,999 missing responses 5 0 duplicate echoes 417 0
>
> — [arxiv.org/html/2610.41053v2](https://arxiv.org/html/2610.41053v2)

> Measurement ROSflight Veloxity Raw flash image 415,640 412,352 Read-only code/data 271,336 396,672 Veloxity's raw flash image is 3,288 bytes (0.79%) smaller than the ROSflight firmware baseline
>
> — [arxiv.org/html/2610.41053v2](https://arxiv.org/html/2610.41053v2)

> We repeat the command-echo test from the ROSflight 2.0 hardware evaluation [ 20 ] with both firmwares running on the same Pixracer Pro and Raspberry Pi 5 hardware. The companion computer publishes offboard commands at 400 Hz through rosflight_io
>
> — [arxiv.org/html/2610.41053v2](https://arxiv.org/html/2610.41053v2)

> These results show that Veloxity brings Rust's memory-safety protections to the flight-control core with tracking performance comparable to the ROSflight firmware counterpart and to PX4.
>
> — [arxiv.org/html/2610.41053v2](https://arxiv.org/html/2610.41053v2)

</details>
