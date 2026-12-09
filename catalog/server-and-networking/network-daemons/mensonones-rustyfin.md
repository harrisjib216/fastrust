# Rustyfin (Jellyfin-compatible media server)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [DNS, time and routing daemons](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Rust media server speaking the Jellyfin API; starts in 0.6 s vs 6.0 s and idles at 11 MiB vs 391 MiB against Jellyfin 12.4 in the same container.

| | |
|---|---|
| **Beats** | Jellyfin 12.4.0 (C#/.NET media server), official latest image, same library and container limits |
| **Claimed result** | 4 CPUs / 4 GB container: idle RAM 11 MiB vs 391 MiB; start-up 0.6s vs 6.0s; first scan of 30 GB 3.0s vs 57.7s; API throughput (50 connections) 2,353 req/s vs 54 req/s; Direct Play 182 MB/s vs 78 MB/s; scan of 1.000 files in one folder 15 s vs 413 s. The post's summary: 35x less RAM, 10x faster startup, 19x faster scanning, 43x more requests per second, 2.3x Direct Play. Transcoding with 4 simultaneous sessions: 1,27× each for both |
| **Workload** | Serve the same 18-video (~30 GB) library through the Jellyfin API with online metadata disabled: start-up, idle memory, library scans (including 1,000 and 3,000 clips in one folder), API latency and throughput, Direct Play streaming and H.264-to-HLS transcoding, in 4-CPU/4 GB and 1-CPU/512 MB containers |
| **Metric** | start-up and scan time (s), memory (MiB), requests/s, streaming throughput (MB/s) |
| **Hardware** | Intel Core i7-11800H (8 cores, 16 threads), 32 GB RAM |
| **OS** | Docker Desktop on WSL2 (Windows) |
| **Measured** | 2026-11-18 |
| **Last commit** | 2026-11-30 |
| **Platforms** | Linux containers; Windows, macOS and Android packaging in the repository |
| **Install** | Docker image or build with cargo |
| **Links** | [repository](https://github.com/mensonones/rustyfin) · [benchmark](https://github.com/mensonones/rustyfin/blob/7dfcc2ca08f5b8c58aab9ddad4087df9c2d09084/docs/desempenho.md) |

## Verdict

Within its own harness the gaps are large and consistent across both container profiles: start-up 0.6 s vs 6.0 s, idle memory 11 vs 391 MiB, first scan 3.0 vs 57.7 s and 2,353 vs 54 req/s on one API route, with metadata providers turned off on both. Transcoding ties at four sessions, and the figures come from one machine and one full round.

**Why tier C:** First-party. The harness and raw results are in the repository and the machine is named, but it is one run per system (Rustyfin partly on v0.17.4), under Docker Desktop on WSL2, with no rustc version given.

## Use it when

- Home servers, NAS boxes or mini PCs with one or two cores and little memory
- You only need local libraries played by existing Jellyfin clients (Swiftfin, Findroid, Moonfin)

## Skip it when

- You rely on Jellyfin plugins, online metadata, live TV or features Rustyfin has not reimplemented
- Heavy concurrent transcoding, where both are bound by ffmpeg

## How it is fast

One Rust binary with SQLite in place of Jellyfin's .NET runtime and plugin stack, a lean scanner that skips online metadata providers, and Direct Play served straight from the file; transcoding still shells out to ffmpeg, which is why that part ties.

## What it costs

- A much smaller feature set than Jellyfin
- Compatibility depends on tracking the Jellyfin client API

## Problems with the evidence

- One machine and one full round; other rounds put Direct Play at 132-195 MB/s for Rustyfin and 57-95 MB/s for Jellyfin
- Rustyfin was measured mostly on v0.17.4 and Jellyfin in earlier rounds the same day
- Online metadata providers were disabled on both, which removes much of Jellyfin's scan work
- Jellyfin uses its own jellyfin-ffmpeg and 3 s segments, Rustyfin Debian's ffmpeg and 6 s segments

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-08</summary>

> Idle RAM 11 MiB 391 MiB Startup time 0.6s 6.0s Initial scan (30 GB) 3.0s 57.7s API throughput (50 connections) 2,353 req/s 54 req/s Direct Play throughput 182 MB/s 78 MB/s
>
> — [dev.to/mensonones/i-built-a-lightweight-jellyfin-alternative-in-rus…](https://dev.to/mensonones/i-built-a-lightweight-jellyfin-alternative-in-rust-here-are-the-benchmarks-10mf)

> 35x less RAM at idle. 10x faster startup. 19x faster library scanning. 43x more requests per second on the tested API endpoint. 2.3x higher Direct Play throughput with a single stream.
>
> — [dev.to/mensonones/i-built-a-lightweight-jellyfin-alternative-in-rus…](https://dev.to/mensonones/i-built-a-lightweight-jellyfin-alternative-in-rust-here-are-the-benchmarks-10mf)

> | Varredura de 1.000 arquivos numa pasta | 15 s | 413 s |
>
> — [github.com/mensonones/rustyfin/blob/7dfcc2ca08f5b8c58aab9ddad4087df…](https://github.com/mensonones/rustyfin/blob/7dfcc2ca08f5b8c58aab9ddad4087df9c2d09084/README.md)

> | Transcodificação, 4 sessões simultâneas | 1,27× cada | 1,27× cada | não medido | não medido |
>
> — [github.com/mensonones/rustyfin/blob/7dfcc2ca08f5b8c58aab9ddad4087df…](https://github.com/mensonones/rustyfin/blob/7dfcc2ca08f5b8c58aab9ddad4087df9c2d09084/docs/desempenho.md)

> - **Máquina:** i7-11800H (8 núcleos, 16 threads), 32 GB de RAM, Docker Desktop com WSL2 (16 CPUs e 15,5 GiB visíveis).
>
> — [github.com/mensonones/rustyfin/blob/7dfcc2ca08f5b8c58aab9ddad4087df…](https://github.com/mensonones/rustyfin/blob/7dfcc2ca08f5b8c58aab9ddad4087df9c2d09084/docs/desempenho.md)

> - **Uma máquina, uma rodada completa.** Há variação entre execuções: em outras rodadas o Direct Play do Rustyfin ficou   entre 132 e 195 MB/s e o do Jellyfin entre 57 e 95 MB/s.
>
> — [github.com/mensonones/rustyfin/blob/7dfcc2ca08f5b8c58aab9ddad4087df…](https://github.com/mensonones/rustyfin/blob/7dfcc2ca08f5b8c58aab9ddad4087df9c2d09084/docs/desempenho.md)

> Comparativo medido em **17 e 18/11/2026** com o Rustyfin **v0.17.5** e o Jellyfin **12.4.0** (imagem `latest` do dia),
>
> — [github.com/mensonones/rustyfin/blob/7dfcc2ca08f5b8c58aab9ddad4087df…](https://github.com/mensonones/rustyfin/blob/7dfcc2ca08f5b8c58aab9ddad4087df9c2d09084/docs/desempenho.md)

</details>
