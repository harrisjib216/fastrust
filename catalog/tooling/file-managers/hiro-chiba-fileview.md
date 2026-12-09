# FileView (fv, terminal file browser with previews and git status)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [File managers](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Rust terminal file browser with previews; drew a 10,000-file directory in 50.21 ms against ranger's 259.76 ms and Yazi's 78.30 ms, level with nnn but at nearly five times nnn's memory.

| | |
|---|---|
| **Beats** | Terminal file managers: ranger 1.9.4 (the long-standing default) and nnn 5.3, plus Yazi, Superfile, broot and lf |
| **Claimed result** | Time until the listing is drawn, 1 file / 10,000 files: FileView 33.40 ms / 50.21 ms, ranger 99.45 ms / 259.76 ms, Yazi 48.15 ms / 78.30 ms, nnn 27.60 ms / 50.44 ms. RSS: FileView 11.96 MiB / 18.84 MiB, ranger 32.05 MiB / 70.56 MiB, nnn 2.42 MiB / 3.97 MiB. FileView was 3.0x and 5.2x faster than ranger and 1.4x and 1.6x faster than Yazi, with 2.7x to 3.7x less memory than ranger; it was 1.2x slower than nnn with one file, level at 10,000 files, and used 4.7x to 4.9x nnn's memory (derived from page data). |
| **Workload** | Start the file manager in a 120x40 pseudo-terminal on a directory with 1 file or 10,000 files and time until a fixture filename is rendered; fresh home and config per tool, one warm-up, 10 one-file runs and 5 runs with 10,000 files, medians |
| **Metric** | time to first rendered listing (ms, median) and RSS (MiB) |
| **Hardware** | Apple M4, 16 GiB RAM |
| **OS** | macOS 26.6.2 |
| **Toolchain** | Official ARM64 release binaries where available (FileView 2.8.0, Yazi 26.8.15, Superfile 1.6.0, broot 1.59.0, lf r42); nnn 5.3 built from source with its default build; ranger 1.9.4 from PyPI |
| **Measured** | 2026-08-31 |
| **Last commit** | 2026-10-25 |
| **Platforms** | Terminal on macOS, Linux (glibc 2.39+ for the prebuilt binary; build with Cargo otherwise) and Windows; MSRV 1.90 |
| **Install** | cargo install fileview --locked (binary is fv), or a prebuilt binary from GitHub Releases |
| **Links** | [repository](https://github.com/Hiro-Chiba/fileview) · [documentation](https://github.com/Hiro-Chiba/fileview/blob/65e23de4f480d2bbbc4e0b74df98d402697fbb23/README.md) · [benchmark](https://github.com/Hiro-Chiba/fileview/blob/65e23de4f480d2bbbc4e0b74df98d402697fbb23/docs/BENCHMARKS.md) |

## Verdict

The author's claim is narrow and the table supports it: FileView 2.8.0 showed a directory in 33.40 ms (one file) and 50.21 ms (10,000 files) against ranger's 99.45 ms and 259.76 ms and Yazi's 48.15 ms and 78.30 ms, with less memory than either. It is not faster than nnn, which tied at 10,000 files (50.44 ms), was quicker with one file (27.60 ms) and used about a fifth of the memory, as the document itself says.

**Why tier C:** First-party; machine, OS, versions, date, run counts and medians are stated and the method is described in detail, but the harness that timed the other tools is not in the repository.

## Use it when

- You use ranger or Yazi and want previews, search and git status with faster start-up and less memory
- You open a terminal file manager many times a day, where tens of milliseconds per launch add up

## Skip it when

- You want the smallest, fastest core: nnn started as fast or faster and used about a fifth of the memory
- Your directories are small and start-up is already imperceptible in your current tool

## How it is fast

A compiled single binary with no interpreter start-up (ranger loads Python) and previews off the start-up path, so the first listing is drawn after little more than a directory read.

## What it costs

- Several times nnn's memory and a 5.83 MiB executable against nnn's 0.17 MiB
- Default features pull in Lua, AI token-estimation and archive support; build with --no-default-features for a lighter binary

## Problems with the evidence

- One machine and one snapshot; the author calls it 'a local snapshot, not a universal ranking'
- Start-up latency and RSS only; navigation, preview and search speed were not compared
- Yazi ran with TERM=dumb, which the author notes may favour it, and lf's one-second result is specific to that pseudo-terminal setup
- nnn ran without its preview plugin, so its memory figures are for a smaller feature set
- The comparison used FileView 2.8.0; 3.1.0 was later re-measured only against 2.8.0 on a newer macOS

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> | [FileView 2.8.0](https://github.com/Hiro-Chiba/fileview/releases/tag/v2.8.0) | 33.40 ms | 11.96 MiB | 50.21 ms | 18.84 MiB | 5.83 MiB | | [nnn 5.3](https://github.com/jarun/nnn/releases/tag/v5.3) | 27.60 ms | 2.42 MiB | 50.44 ms | 3.97 MiB | 0.17 MiB | | [Yazi 26.8.15](https://github.com/sxyazi/yazi/releases/tag/v26.8.15) | 48.15 ms | 24.84 MiB | 78.30 ms | 43.89 MiB | 17.78 MiB |
>
> — [github.com/Hiro-Chiba/fileview/blob/65e23de4f480d2bbbc4e0b74df98d40…](https://github.com/Hiro-Chiba/fileview/blob/65e23de4f480d2bbbc4e0b74df98d402697fbb23/docs/BENCHMARKS.md)

> | [ranger 1.9.4](https://github.com/ranger/ranger) | 99.45 ms | 32.05 MiB | 259.76 ms | 70.56 MiB | 1.84 MiB + Python |
>
> — [github.com/Hiro-Chiba/fileview/blob/65e23de4f480d2bbbc4e0b74df98d40…](https://github.com/Hiro-Chiba/fileview/blob/65e23de4f480d2bbbc4e0b74df98d402697fbb23/docs/BENCHMARKS.md)

> Among the compared tools with a richer built-in, preview-oriented experience, FileView had the lowest ready time and memory use in this test.
>
> — [github.com/Hiro-Chiba/fileview/blob/65e23de4f480d2bbbc4e0b74df98d40…](https://github.com/Hiro-Chiba/fileview/blob/65e23de4f480d2bbbc4e0b74df98d402697fbb23/docs/BENCHMARKS.md)

> - Measured on 2026-08-31 with an Apple M4, 16 GiB RAM, macOS 26.6.2, and an   ARM64 120 by 40 pseudo-terminal.
>
> — [github.com/Hiro-Chiba/fileview/blob/65e23de4f480d2bbbc4e0b74df98d40…](https://github.com/Hiro-Chiba/fileview/blob/65e23de4f480d2bbbc4e0b74df98d402697fbb23/docs/BENCHMARKS.md)

> One warm-up run was   followed by 10 one-file runs and 5 runs with 10,000 files. The table shows   medians.
>
> — [github.com/Hiro-Chiba/fileview/blob/65e23de4f480d2bbbc4e0b74df98d40…](https://github.com/Hiro-Chiba/fileview/blob/65e23de4f480d2bbbc4e0b74df98d402697fbb23/docs/BENCHMARKS.md)

> These results are a local snapshot, not a universal ranking.
>
> — [github.com/Hiro-Chiba/fileview/blob/65e23de4f480d2bbbc4e0b74df98d40…](https://github.com/Hiro-Chiba/fileview/blob/65e23de4f480d2bbbc4e0b74df98d402697fbb23/docs/BENCHMARKS.md)

> Yazi used `TERM=dumb` because the headless terminal could not answer its startup   terminal-capability queries. This may favor Yazi compared with an interactive   terminal run.
>
> — [github.com/Hiro-Chiba/fileview/blob/65e23de4f480d2bbbc4e0b74df98d40…](https://github.com/Hiro-Chiba/fileview/blob/65e23de4f480d2bbbc4e0b74df98d402697fbb23/docs/BENCHMARKS.md)

> nnn was measured with its default core interface and no live-preview plugin.
>
> — [github.com/Hiro-Chiba/fileview/blob/65e23de4f480d2bbbc4e0b74df98d40…](https://github.com/Hiro-Chiba/fileview/blob/65e23de4f480d2bbbc4e0b74df98d402697fbb23/docs/BENCHMARKS.md)

</details>
