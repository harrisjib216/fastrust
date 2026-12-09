# Prism (segmented download manager, prism-get engine)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Segmented download manager that matched aria2c on throttled servers, beat it 3.2x on an unthrottled local transfer and survived dropped connections aria2c gave up on.

| | |
|---|---|
| **Beats** | aria2c 1.37.0 (multi-connection) and single-connection curl |
| **Claimed result** | A, 1 GiB at 4 MiB/s per connection: curl 4.0 MiB/s, aria2c 61.0 MiB/s, Prism 60.9 MiB/s (15× a single connection). B, 2 GiB unthrottled localhost: curl 671.5 MiB/s, aria2c 323.5 MiB/s, Prism 1029.1 MiB/s (3.2× aria2c, 1.5× curl). C, server limited to 4 connections: aria2c and Prism both 8.0 MiB/s. D, random connection drops: aria2c gave up, Prism 37.7 MiB/s. E, real internet: curl 25.9, aria2c 25.2, Prism 25.1 MiB/s |
| **Workload** | Downloading 256 MiB to 2 GiB files from a local test server with per-connection throttling, connection limits or fault injection, and a Debian ISO from a public mirror, each verified by SHA-256 |
| **Metric** | Average download throughput (MiB/s) and wall time |
| **Hardware** | 16 logical CPUs, 61 GB RAM, NVMe SSD; ~200 Mbit/s internet line |
| **OS** | Windows 11 |
| **Measured** | 2026-10-15 |
| **Last commit** | 2026-12-07 |
| **Platforms** | Windows, macOS and Linux; browser extension for Chromium |
| **Install** | Installers from GitHub Releases |
| **Links** | [repository](https://github.com/fortography/prism-download-manager) · [benchmark](https://github.com/fortography/prism-download-manager/blob/c44230e25cf45b4790b254979e0445073645ba87/docs/benchmarks.md) |

## Verdict

The published runs, every file checked by SHA-256, support the README's numbers as stated and are candid about parity: Prism matched aria2c on per-connection-throttled and connection-limited servers and on a real 200 Mbit/s line, was 3.2x faster than aria2c on an unthrottled 2 GiB localhost download (1029 vs 324 MiB/s), and finished a fault-injected download that aria2c gave up on. The headline 15x is the gain of 16 connections over one, which aria2c gets too.

**Why tier C:** First-party; the bench script and test server are in the repository and the machine is described (Windows 11, 16 logical CPUs, 61 GB, NVMe), but the CPU model and toolchain are not named and each scenario is a single run.

## Use it when

- Servers throttle each connection, or connections drop, and you want a GUI or browser-integrated downloader
- You download very large files over a fast local link, where its positioned writes beat aria2c

## Skip it when

- Your line, not the server, is the bottleneck: all tools ran at line speed
- aria2c already serves you on throttled servers: there Prism was at parity

## How it is fast

Up to 32 connections fetch ranges in parallel; when one finishes it takes half of the largest remaining range, so no connection idles at the tail, and data is written by position straight into the final (sparse or preallocated) file with no assembly step.

## What it costs

- Many parallel connections can be unfriendly to servers that do not throttle

## Problems with the evidence

- The 15x headline compares 16 connections with one; aria2c reached the same speed
- Single run per scenario; the CPU model is not stated
- The engine was timed through its CLI example (prism-get), not the app

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> **Machine:** Windows 11, 16 logical CPUs, 61 GB RAM, NVMe SSD; internet line ≈ 200 Mbit/s. **Server:** `prism-testserver` on localhost (deterministic content, per-connection throttling, connection limits, fault injection) for A–D; public servers for E.
>
> — [github.com/fortography/prism-download-manager/blob/c44230e25cf45b47…](https://github.com/fortography/prism-download-manager/blob/c44230e25cf45b4790b254979e0445073645ba87/docs/benchmarks.md)

> | A · 1 GiB, 4 MiB/s per connection | curl | 256.06 s | 4.0 MiB/s | ✔ | | A · 1 GiB, 4 MiB/s per connection | aria2c -x16 -s16 | 16.79 s | 61.0 MiB/s | ✔ | | A · 1 GiB, 4 MiB/s per connection | **Prism, 16 conns** | 16.82 s | 60.9 MiB/s | ✔ | | B · 2 GiB, unthrottled localhost | curl | 3.05 s | 671.5 MiB/s | ✔ | | B · 2 GiB, unthrottled localhost | aria2c -x8 -s8 | 6.33 s | 323.5 MiB/s | ✔ | | B ·…
>
> — [github.com/fortography/prism-download-manager/blob/c44230e25cf45b47…](https://github.com/fortography/prism-download-manager/blob/c44230e25cf45b4790b254979e0445073645ba87/docs/benchmarks.md)

> * **B — raw efficiency:** with no network bottleneck Prism writes 2 GiB in 2.0 s   (1029 MiB/s): positioned writes into the final file, no assembly copy, large buffers. It is   3.2× faster than aria2c and 1.5× faster than single-stream curl.
>
> — [github.com/fortography/prism-download-manager/blob/c44230e25cf45b47…](https://github.com/fortography/prism-download-manager/blob/c44230e25cf45b4790b254979e0445073645ba87/docs/benchmarks.md)

> Prism reaches 95 % of the theoretical 64 MiB/s, on par with aria2 and 15× faster than   a single connection.
>
> — [github.com/fortography/prism-download-manager/blob/c44230e25cf45b47…](https://github.com/fortography/prism-download-manager/blob/c44230e25cf45b4790b254979e0445073645ba87/docs/benchmarks.md)

> ARIA2C=/path/to/aria2c bash scripts/bench.sh --internet
>
> — [github.com/fortography/prism-download-manager/blob/c44230e25cf45b47…](https://github.com/fortography/prism-download-manager/blob/c44230e25cf45b4790b254979e0445073645ba87/docs/benchmarks.md)

</details>
