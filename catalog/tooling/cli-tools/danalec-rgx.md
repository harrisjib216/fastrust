# rgx (danalec; ripgrep-compatible search that also reads inside documents and archives)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> ripgrep-compatible search that also reads PDFs, Office files and archives in-process; 1.33x-2.14x faster than ripgrep on the author's Windows box, slower on 6 of 9 patterns on Linux.

| | |
|---|---|
| **Beats** | ripgrep 15 (and ripgrep-all, which reaches the same formats by spawning a helper per file) |
| **Claimed result** | One 246,541,116-byte file, -j1, rgx vs ripgrep 15.0.0 on Windows 11 / Ryzen 9 7950X3D: e 144.5 ms vs 308.7 ms (2.14x), a\|b\|c 161.0 ms vs 299.0 ms (1.86x), pub fn 98.3 ms vs 130.9 ms (1.33x). Same file on Linux / Ryzen 7 255 vs ripgrep 15.2.0: e 1.39x, a\|b\|c 1.20x, but pub fn 0.63x, e[0-9] 0.59x, fn main 0.56x, let mut 0.57x. 20,028-file walk on Windows: search rows 1.02x-1.09x, --files 14.3 ms vs 23.0 ms (1.61x). |
| **Workload** | Literal and regex searches over a generated 246 MB Rust source file (single thread) and a generated 20,028-file tree (-j32, -g '*.rs'), counts checked equal to ripgrep's before timing |
| **Metric** | wall time, minimum of 7 rounds (ms) |
| **Hardware** | AMD Ryzen 9 7950X3D, 64 GB DDR5-6000, PCIe 5.0 NVMe; second host AMD Ryzen 7 255, 15 GiB RAM |
| **OS** | Windows 11 Pro build 26100; CachyOS Linux 7.2.7 |
| **Toolchain** | rustc 1.98.1, plain cargo build --release (no target-cpu) |
| **Last commit** | 2026-12-08 |
| **Platforms** | Windows, Linux (many architectures), macOS, BSDs, illumos, Android/Termux, Haiku |
| **Install** | cargo install rgx-search (binary: rgx), scoop, or release packages |
| **Links** | [repository](https://github.com/danalec/rgx) · [documentation](https://github.com/danalec/rgx/blob/1dfbc6f128a84dedfae46b481bd4b1db3d229dc2/README.md) · [benchmark](https://github.com/danalec/rgx/blob/1dfbc6f128a84dedfae46b481bd4b1db3d229dc2/benchmark/status.md) |

## Verdict

The README's 1.33x-2.14x faster than ripgrep on a 246 MB single file is real on the author's Windows Ryzen 9 7950X3D, but the same byte-identical corpus on a Linux Ryzen 7 255 puts rgx behind ripgrep on six of the nine patterns (0.56x-0.85x, e.g. fn main 75.8 ms vs 42.5 ms), and on a 20,028-file walk the search rows are within single digits of ripgrep. The README itself says to quote a ratio only with its host. The robust advantage is functional: searching PDFs, Office files and archives in-process.

**Why tier A:** Public harness (cargo run --release -p rgx-core --example status_table), generated corpora identified by sha256, a match-count gate on every row, 7 interleaved rounds with warmups, rustc 1.98.1 and two fully described hosts; first-party.

## Use it when

- You want rg-style search that also looks inside PDFs, .docx, archives and other containers without spawning helpers

## Skip it when

- You only search plain text and want speed: on the Linux host ripgrep was faster on most patterns, and on directory trees the two are close

## How it is fast

Its own byte-regex engine with lazy newline bitmaps and batched pair scanning, the regex built once per query and matcher and sink once per worker, and a vendored memchr; format adapters run in-process instead of spawning a helper per file as ripgrep-all does.

## What it costs

- Many in-process format adapters mean a much larger attack surface than ripgrep when reading untrusted containers
- Young project (0.1.x)

## Problems with the evidence

- Ratios are host-dependent; the README itself says to quote a ratio only with its host
- Absolute times drift up to ~25% between sessions per the status file
- The Windows and Linux runs used different ripgrep versions (15.0.0 and 15.2.0)
- Synthetic generated corpora

## Evidence

<details>
<summary>16 quotes from the sources, checked 2026-12-09</summary>

> - **One large file, the matcher alone** — **1.33×–2.14×** faster than ripgrep,   9 of 9 patterns won (246 MB file, `-j1`).
>
> — [github.com/danalec/rgx/blob/1dfbc6f128a84dedfae46b481bd4b1db3d229dc…](https://github.com/danalec/rgx/blob/1dfbc6f128a84dedfae46b481bd4b1db3d229dc2/README.md)

> byte-identical corpus on a second host (Linux, Ryzen 7 255) puts rgx *behind* ripgrep on six of the nine patterns
>
> — [github.com/danalec/rgx/blob/1dfbc6f128a84dedfae46b481bd4b1db3d229dc…](https://github.com/danalec/rgx/blob/1dfbc6f128a84dedfae46b481bd4b1db3d229dc2/README.md)

> - **Machine:** AMD Ryzen 9 7950X3D (16C/32T, 128 MB 3D V-Cache), 64 GB   DDR5-6000 CL30, Kingston FURY Renegade G5 4 TB PCIe 5.0 NVMe,   Windows 11 Pro build 26100, `rustc 1.98.1`.
>
> — [github.com/danalec/rgx/blob/1dfbc6f128a84dedfae46b481bd4b1db3d229dc…](https://github.com/danalec/rgx/blob/1dfbc6f128a84dedfae46b481bd4b1db3d229dc2/benchmark/status.md)

> - **Reference:** `ripgrep 15.0.0` (rev 3a612f88b8).
>
> — [github.com/danalec/rgx/blob/1dfbc6f128a84dedfae46b481bd4b1db3d229dc…](https://github.com/danalec/rgx/blob/1dfbc6f128a84dedfae46b481bd4b1db3d229dc2/benchmark/status.md)

> `big235.rs`, 246,541,116 bytes, `-j1`, thread-matched, no filter.
>
> — [github.com/danalec/rgx/blob/1dfbc6f128a84dedfae46b481bd4b1db3d229dc…](https://github.com/danalec/rgx/blob/1dfbc6f128a84dedfae46b481bd4b1db3d229dc2/benchmark/status.md)

> | `e` | 6,941,931 / 6,941,931 | 144.5 ms | 308.7 ms | **2.14x** | rgx **+113.6%** |
>
> — [github.com/danalec/rgx/blob/1dfbc6f128a84dedfae46b481bd4b1db3d229dc…](https://github.com/danalec/rgx/blob/1dfbc6f128a84dedfae46b481bd4b1db3d229dc2/benchmark/status.md)

> | `pub fn` | 882,393 / 882,393 | 98.3 ms | 130.9 ms | **1.33x** | rgx **+33.1%** |
>
> — [github.com/danalec/rgx/blob/1dfbc6f128a84dedfae46b481bd4b1db3d229dc…](https://github.com/danalec/rgx/blob/1dfbc6f128a84dedfae46b481bd4b1db3d229dc2/benchmark/status.md)

> | `a\|b\|c` | 6,019,540 / 6,019,540 | 161.0 ms | 299.0 ms | **1.86x** | rgx **+85.7%** |
>
> — [github.com/danalec/rgx/blob/1dfbc6f128a84dedfae46b481bd4b1db3d229dc…](https://github.com/danalec/rgx/blob/1dfbc6f128a84dedfae46b481bd4b1db3d229dc2/benchmark/status.md)

> The generated tree, 20,028 files, `-j32`, `-g '*.rs'`.
>
> — [github.com/danalec/rgx/blob/1dfbc6f128a84dedfae46b481bd4b1db3d229dc…](https://github.com/danalec/rgx/blob/1dfbc6f128a84dedfae46b481bd4b1db3d229dc2/benchmark/status.md)

> | `e.` | 11,739,023 / 11,739,023 | 119.9 ms | 130.2 ms | **1.09x** | rgx **+8.6%** | | `foo.*bar` | 447,725 / 447,725 | 115.4 ms | 117.3 ms | 1.02x | tie (inside ±3%) |
>
> — [github.com/danalec/rgx/blob/1dfbc6f128a84dedfae46b481bd4b1db3d229dc…](https://github.com/danalec/rgx/blob/1dfbc6f128a84dedfae46b481bd4b1db3d229dc2/benchmark/status.md)

> | `walk (--files)` | 20,000 / 20,000 | 14.3 ms | 23.0 ms | **1.61x** | rgx **+60.7%** |
>
> — [github.com/danalec/rgx/blob/1dfbc6f128a84dedfae46b481bd4b1db3d229dc…](https://github.com/danalec/rgx/blob/1dfbc6f128a84dedfae46b481bd4b1db3d229dc2/benchmark/status.md)

> - **Machine:** AMD Ryzen 7 255 w/ Radeon 780M (10 logical CPUs visible),   15 GiB RAM, CachyOS (Linux 7.2.7-1-cachyos), `rustc 1.98.1`.
>
> — [github.com/danalec/rgx/blob/1dfbc6f128a84dedfae46b481bd4b1db3d229dc…](https://github.com/danalec/rgx/blob/1dfbc6f128a84dedfae46b481bd4b1db3d229dc2/benchmark/status-linux-ryzen7-255.md)

> - **Reference:** `ripgrep 15.2.0` (the Windows table used 15.0.0).
>
> — [github.com/danalec/rgx/blob/1dfbc6f128a84dedfae46b481bd4b1db3d229dc…](https://github.com/danalec/rgx/blob/1dfbc6f128a84dedfae46b481bd4b1db3d229dc2/benchmark/status-linux-ryzen7-255.md)

> | `e` | 6,941,931 / 6,941,931 | 165.6 ms | 231.0 ms | **1.39x** | rgx **+39.5%** |
>
> — [github.com/danalec/rgx/blob/1dfbc6f128a84dedfae46b481bd4b1db3d229dc…](https://github.com/danalec/rgx/blob/1dfbc6f128a84dedfae46b481bd4b1db3d229dc2/benchmark/status-linux-ryzen7-255.md)

> | `pub fn` | 882,393 / 882,393 | 113.1 ms | 71.2 ms | **0.63x** | ripgrep **−37.1%** | | `e[0-9]` | 240,786 / 240,786 | 93.4 ms | 55.2 ms | **0.59x** | ripgrep **−40.9%** |
>
> — [github.com/danalec/rgx/blob/1dfbc6f128a84dedfae46b481bd4b1db3d229dc…](https://github.com/danalec/rgx/blob/1dfbc6f128a84dedfae46b481bd4b1db3d229dc2/benchmark/status-linux-ryzen7-255.md)

> | `a\|b\|c` | 6,019,540 / 6,019,540 | 183.8 ms | 219.7 ms | **1.20x** | rgx **+19.6%** | | `fn main` | 175,860 / 175,860 | 75.8 ms | 42.5 ms | **0.56x** | ripgrep **−43.9%** | | `let mut` | 39,795 / 39,795 | 71.4 ms | 41.0 ms | **0.57x** | ripgrep **−42.6%** |
>
> — [github.com/danalec/rgx/blob/1dfbc6f128a84dedfae46b481bd4b1db3d229dc…](https://github.com/danalec/rgx/blob/1dfbc6f128a84dedfae46b481bd4b1db3d229dc2/benchmark/status-linux-ryzen7-255.md)

</details>
