# sc_extract (Supercell game asset extractor)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Images](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🔴 abandoned

> Rust port of the Python Supercell asset extractors; author's timings show sprite extraction under 20 s instead of over 4 minutes.

| | |
|---|---|
| **Beats** | The Python scripts it ports: cr-sc-dump for _tex.sc and CSV extraction, sc_decode for cutting individual sprites |
| **Claimed result** | All _tex.sc sprites: less than 20 seconds vs over 4 minutes (cr-sc-dump); ui file images: about 2.5 minutes vs over 10 minutes (sc_decode); headline upto 10 times faster than Python tools |
| **Workload** | Extracting textures and sprites from Brawl Stars version 27.269 game files |
| **Metric** | Wall-clock time |
| **Hardware** | MacBook Air, 1.8 GHz dual-core Intel Core i5, 8 GB RAM |
| **OS** | macOS (implied by the machine) |
| **Last commit** | 2021-11-09 |
| **Platforms** | Linux, macOS, Windows (prebuilt binaries) |
| **Install** | cargo install sc_extract (binary: sce) |
| **Links** | [repository](https://github.com/AriusX7/sc-extract) · [documentation](https://docs.rs/sc_extract) · [benchmark](https://github.com/AriusX7/sc-extract/blob/3a837dee0fbe9aa6b3d72ab99976e3b4497cebfc/README.md) |

## Verdict

The README gives two timings on a dual-core MacBook Air. Extracting all _tex.sc sprites from Brawl Stars 27.269 took under 20 seconds against over 4 minutes for cr-sc-dump, and cutting the ui file's individual images took about 2.5 minutes against over 10 for sc_decode. That is more than 12x and more than 4x, in line with the 'upto 10 times' headline. A port from Python to Rust doing LZMA decompression and per-pixel conversion would plausibly win by that much. These are rounded single observations, and the project has been dormant since 2021.

**Why tier C:** First-party rounded timings on a named laptop, with no commands, versions or repeated runs.

## Use it when

- Bulk-extracting textures, CSVs and sprites from Supercell game files

## Skip it when

- Newer game versions changed the formats: the tool has not been updated since 2021

## How it is fast

Native code for the LZMA decompression (lzma-rs) and pixel-format decoding that the Python scripts do in interpreted loops, with optional rayon parallelism across files (not used in the quoted timings).

## What it costs

- Narrow, game-specific tool

## Problems with the evidence

- Rounded, single, first-party timings on a dual-core laptop
- No commands or versions for the Python baselines
- Dormant since 2021, so it may not handle current game files

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> * very fast speed (upto 10 times faster than Python tools)
>
> — [github.com/AriusX7/sc-extract/blob/3a837dee0fbe9aa6b3d72ab99976e3b4…](https://github.com/AriusX7/sc-extract/blob/3a837dee0fbe9aa6b3d72ab99976e3b4497cebfc/README.md)

> * To extract all `_tex.sc` sprites from Brawl Stars' version `27.269`, sc_extract takes **less than 20 seconds** whereas cr-sc-dump takes **over 4 minutes**
>
> — [github.com/AriusX7/sc-extract/blob/3a837dee0fbe9aa6b3d72ab99976e3b4…](https://github.com/AriusX7/sc-extract/blob/3a837dee0fbe9aa6b3d72ab99976e3b4497cebfc/README.md)

> * To extract all individual images from `ui` file of Brawl Stars' version `27.269`, sc_extract takes **about 2.5 minutes** whereas sc_decode takes **over 10 minutes**.
>
> — [github.com/AriusX7/sc-extract/blob/3a837dee0fbe9aa6b3d72ab99976e3b4…](https://github.com/AriusX7/sc-extract/blob/3a837dee0fbe9aa6b3d72ab99976e3b4497cebfc/README.md)

> **Note:** The times were tested on a MacBook Air with 1.8 GHz Dual-Core Intel Core i5 processor and 8 GB of RAM.
>
> — [github.com/AriusX7/sc-extract/blob/3a837dee0fbe9aa6b3d72ab99976e3b4…](https://github.com/AriusX7/sc-extract/blob/3a837dee0fbe9aa6b3d72ab99976e3b4497cebfc/README.md)

> The time sc_extract takes can be further reduced by using the [`parallelize` flag](#flags-and-options).
>
> — [github.com/AriusX7/sc-extract/blob/3a837dee0fbe9aa6b3d72ab99976e3b4…](https://github.com/AriusX7/sc-extract/blob/3a837dee0fbe9aa6b3d72ab99976e3b4497cebfc/README.md)

</details>
