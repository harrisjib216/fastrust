# Toggle Audio (switch the Windows default playback device)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Native exe that flips the Windows default audio device in 40 ms, 22x the PowerShell script it replaced; any native language gets the same.

| | |
|---|---|
| **Beats** | A PowerShell script using the AudioDeviceCmdlets module, packaged with ps2exe (the original Switch-Audio.exe it replaces), and the same job rewritten in PowerShell, C, C#, Go and Zig |
| **Claimed result** | Toggle (three real SetDefaultEndpoint calls), median: toggle-audio.exe 40.05 ms vs original Switch-Audio.exe 887.38 ms (about 22 times faster); powershell.exe -File ta.ps1 289.10 ms; C reference 41.59 ms; Go 41.56 ms; Zig 40.81 ms. List devices 19.43 ms vs ps2exe 546.25 ms. About 7.2x faster than the rewritten PowerShell script (derived from page data) |
| **Workload** | Switching the Windows default playback device between two HDMI outputs (three SetDefaultEndpoint calls), listing devices, and a no-op set, each as a fresh process |
| **Metric** | wall time from CreateProcess to exit (hyperfine median; native rows 600 runs, toggle rows 20, PowerShell rows 60) |
| **Hardware** | AMD Ryzen 9 7950X (16 cores / 32 threads), 128 GB RAM |
| **OS** | Windows 11 Pro for Workstations 26H2 build 10.0.26300.9550, Defender real-time protection on |
| **Toolchain** | rustc 1.99.0 with windows 0.62.2; MSVC 14.44; .NET 9 NativeAOT; Go 1.27.0; Zig 0.17.0; ps2exe 1.0.17 on Windows PowerShell 5.1; PowerShell 7.6.6; AudioDeviceCmdlets 3.1.0.2; hyperfine 1.20.0 |
| **Measured** | 2026-10-04 |
| **Last commit** | 2026-11-01 |
| **Platforms** | Windows x64 |
| **Install** | MSI installer or portable zip from the GitHub releases |
| **Links** | [repository](https://github.com/hotdogee/toggle-audio) · [documentation](https://github.com/hotdogee/toggle-audio#readme) · [benchmark](https://github.com/hotdogee/toggle-audio/blob/94aaf0f352e2845d4696af1853f0cff281e009a3/bench/RESULTS.md) |

## Verdict

A real toggle takes 40.05 ms median against 887.38 ms for the original ps2exe script, the README's about 22 times, in a careful hyperfine harness. Two qualifications come from the project's own data: a tidier PowerShell script doing the same three calls takes 289.10 ms, so against PowerShell done well the gain is about 7.2x (derived from page data); and every native implementation (C, Rust, C# NativeAOT, Go, Zig) lands within a few milliseconds of 40 ms, so the speed comes from not starting PowerShell, not from Rust, as the README says itself.

**Why tier A:** First-party, but the harness, every implementation and the raw hyperfine JSON are in the repository, and the results page states the CPU, RAM, exact Windows build, power plan, Defender state, every toolchain version, hyperfine settings and run counts.

## Use it when

- You bind an audio-output toggle to a hotkey or macro key and want it to feel instant
- You are replacing a PowerShell AudioDeviceCmdlets script

## Skip it when

- You already have a native tool for this; the bench shows no meaningful difference between native languages

## How it is fast

It calls the Windows Core Audio COM interfaces directly from a small native executable, so a toggle costs process start plus three SetDefaultEndpoint calls. The PowerShell version pays about 133 ms to start Windows PowerShell, about 200 ms for ps2exe to reach the script, module import, and about 300 ms per Get-AudioDevice -List call, which the original made twice.

## What it costs

- The Rust product binary is 521,216 bytes against 16-116 KB for the Zig and C builds

## Problems with the evidence

- One machine; toggle rows have only 20 runs because each is a real device switch
- The 22x is against an inefficient original script; a rewritten PowerShell script is about 7x slower, not 22x

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-09</summary>

> A full toggle takes **40 ms** (median), against **887 ms** for the PowerShell script packaged with ps2exe that it replaces, which makes it **about 22 times faster**.
>
> — [github.com/hotdogee/toggle-audio/blob/94aaf0f352e2845d4696af1853f0c…](https://github.com/hotdogee/toggle-audio/blob/94aaf0f352e2845d4696af1853f0cff281e009a3/README.md)

> - **Every native language is equally fast.** The native rows differ by 1–4 ms, which is inside the jitter of the audio service (σ 2–4 ms). Rust was chosen for safety around the COM code and for maintainability, not for speed.
>
> — [github.com/hotdogee/toggle-audio/blob/94aaf0f352e2845d4696af1853f0c…](https://github.com/hotdogee/toggle-audio/blob/94aaf0f352e2845d4696af1853f0cff281e009a3/README.md)

> An empty Windows PowerShell host takes about 133 ms to start and exit, a ps2exe exe needs about 200 ms to reach the first script statement
>
> — [github.com/hotdogee/toggle-audio/blob/94aaf0f352e2845d4696af1853f0c…](https://github.com/hotdogee/toggle-audio/blob/94aaf0f352e2845d4696af1853f0cff281e009a3/README.md)

> Machine: AMD Ryzen 9 7950X (16 cores / 32 threads), 128 GB RAM, Windows 11 Pro for Workstations 26H2 build 10.0.26300.9550 (zh-TW)
>
> — [github.com/hotdogee/toggle-audio/blob/94aaf0f352e2845d4696af1853f0c…](https://github.com/hotdogee/toggle-audio/blob/94aaf0f352e2845d4696af1853f0cff281e009a3/bench/RESULTS.md)

> Date: 2026-10-04
>
> — [github.com/hotdogee/toggle-audio/blob/94aaf0f352e2845d4696af1853f0c…](https://github.com/hotdogee/toggle-audio/blob/94aaf0f352e2845d4696af1853f0cff281e009a3/bench/RESULTS.md)

> hyperfine 1.20.0 (`-N`, warm-up 10, 200 runs × 3 rounds, forward / reverse / forward order, pooled)
>
> — [github.com/hotdogee/toggle-audio/blob/94aaf0f352e2845d4696af1853f0c…](https://github.com/hotdogee/toggle-audio/blob/94aaf0f352e2845d4696af1853f0cff281e009a3/bench/RESULTS.md)

> rustc 1.99.0, `windows` / `windows-core` 0.62.2
>
> — [github.com/hotdogee/toggle-audio/blob/94aaf0f352e2845d4696af1853f0c…](https://github.com/hotdogee/toggle-audio/blob/94aaf0f352e2845d4696af1853f0cff281e009a3/bench/RESULTS.md)

> | 521,216 | 9.78 ± 0.78 (9.67) | 19.74 ± 1.24 (19.43) | 15.51 ± 0.85 (15.32) | 19.54 ± 1.07 (19.38) ¹ | 40.91 ± 4.14 (40.05) | 65.3 |
>
> — [github.com/hotdogee/toggle-audio/blob/94aaf0f352e2845d4696af1853f0c…](https://github.com/hotdogee/toggle-audio/blob/94aaf0f352e2845d4696af1853f0cff281e009a3/bench/RESULTS.md)

> | 116,224 | 7.52 ± 0.80 (7.38) | 17.57 ± 1.01 (17.36) | 13.94 ± 0.76 (13.81) | 38.25 ± 2.53 (37.81) | 41.83 ± 2.83 (41.59) | 43.3 |
>
> — [github.com/hotdogee/toggle-audio/blob/94aaf0f352e2845d4696af1853f0c…](https://github.com/hotdogee/toggle-audio/blob/94aaf0f352e2845d4696af1853f0cff281e009a3/bench/RESULTS.md)

> | 1,530,368 | 6.07 ± 0.64 (5.93) | 19.94 ± 1.62 (19.52) | 15.36 ± 0.80 (15.15) | 40.34 ± 2.70 (39.93) | 42.30 ± 2.64 (41.56) | 62.7 |
>
> — [github.com/hotdogee/toggle-audio/blob/94aaf0f352e2845d4696af1853f0c…](https://github.com/hotdogee/toggle-audio/blob/94aaf0f352e2845d4696af1853f0cff281e009a3/bench/RESULTS.md)

> | 16,384 | 7.05 ± 0.53 (6.97) | 17.78 ± 1.32 (17.52) | 13.50 ± 0.81 (13.31) | 38.90 ± 3.42 (38.24) | 40.87 ± 2.43 (40.81) | 33.7 |
>
> — [github.com/hotdogee/toggle-audio/blob/94aaf0f352e2845d4696af1853f0c…](https://github.com/hotdogee/toggle-audio/blob/94aaf0f352e2845d4696af1853f0cff281e009a3/bench/RESULTS.md)

> | 48,128 | 207.12 ± 4.74 (206.07) | 551.07 ± 9.79 (546.25) |
>
> — [github.com/hotdogee/toggle-audio/blob/94aaf0f352e2845d4696af1853f0c…](https://github.com/hotdogee/toggle-audio/blob/94aaf0f352e2845d4696af1853f0cff281e009a3/bench/RESULTS.md)

> | `powershell.exe -File ta.ps1` | Windows PowerShell 5.1 | – | 200.96 ± 2.89 (200.23) | 519.83 ± 9.01 (517.35) | – | 266.96 ± 12.31 (263.79) | 289.49 ± 6.34 (289.10) | – |
>
> — [github.com/hotdogee/toggle-audio/blob/94aaf0f352e2845d4696af1853f0c…](https://github.com/hotdogee/toggle-audio/blob/94aaf0f352e2845d4696af1853f0cff281e009a3/bench/RESULTS.md)

> **887.54 ± 10.16 (887.38)**
>
> — [github.com/hotdogee/toggle-audio/blob/94aaf0f352e2845d4696af1853f0c…](https://github.com/hotdogee/toggle-audio/blob/94aaf0f352e2845d4696af1853f0cff281e009a3/bench/RESULTS.md)

</details>
