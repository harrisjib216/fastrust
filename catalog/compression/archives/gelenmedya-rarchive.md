# rarchive (pure-Rust RAR 1.5-5, ZIP and 7z reader with parallel, low-priority decoding)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Archives (zip, tar)](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> A pure-Rust RAR/ZIP/7z reader that decodes RAR 5 1.8-4.5x faster than UnRAR on one thread and up to 16x with its parallel mode.

| | |
|---|---|
| **Beats** | The official UnRAR library (RARLAB C++), which nearly every RAR reader wraps; NanaZip and Windows tar for ZIP/7z |
| **Claimed result** | Ryzen 7 9800X3D, decode to memory + CRC32: 1.3 GB WinRAR archive UnRAR 2.79 s vs 0.98 s single-thread vs 0.28 s parallel (10.0×); 400 MB solid 0.95 s vs 0.21 s (4.5×); 400 MB with 520 files 1.03 s vs 0.57 s vs 0.063 s (16.3×); RAR 4 PPMd single stream on par (1.02×, 1.07×) |
| **Workload** | Decoding RAR 5 and RAR 1.5-4.x archives (WinRAR-made and rars-made, 3 MB to 1.3 GB) into memory with CRC32 checks, archives in the OS cache |
| **Metric** | wall time, best of 3 (RAR 5) or 7 (RAR 4) runs; total CPU seconds |
| **Hardware** | AMD Ryzen 7 9800X3D (8 cores / 16 threads), NVMe |
| **OS** | Windows 11 |
| **Toolchain** | Rust (MSRV 1.85); UnRAR C++ via test code (unrar crate for RAR 4) |
| **Measured** | 2026-11-06 |
| **Last commit** | 2026-11-09 |
| **Platforms** | Any Rust target (pure Rust, no C or C++); developed for Windows |
| **Install** | cargo add rarchive |
| **Links** | [repository](https://github.com/gelenmedya/rarchive) · [documentation](https://docs.rs/rarchive) · [benchmark](https://github.com/gelenmedya/rarchive/blob/092cfa75fa41b84962882815ed399e84a7968ea8/docs/benchmarks.md) |

## Verdict

The docs report the comparison with its losses. Single-threaded, rarchive beats UnRAR by 1.8x to 4.5x on RAR 5 (a real 1.3 GB WinRAR archive: 0.98 s against 2.79 s) and is on par on RAR 4 PPMd (1.02x to 1.07x). The headline 10x and 16x come from extract_parallel decoding independent members and RAR 5 blocks on many cores, against UnRAR's about 2 cores, while rarchive uses less total CPU time. Solid streams barely gain (4.5x single, 4.6x parallel). Several test archives were made with the author's own rars writer, not WinRAR.

**Why tier C:** First-party; hardware (Ryzen 7 9800X3D), OS, date, commit and best-of-3 method stated with CRC-checked output, but the rarspike harness is not in this repository and UnRAR was driven through test code (the RAR 4 table says via the unrar crate).

## Use it when

- You extract large non-solid RAR 5 archives and have spare cores
- You want RAR support without linking the UnRAR C++ source or its licence

## Skip it when

- Your archives are solid PPMd, where it is on par with UnRAR
- You need RAR 1.3/1.4, RAR 1.5/2.0 encryption or custom RarVM programs

## How it is fast

Independent members, and independent blocks inside large RAR 5 and LZMA2 streams, are decoded in parallel within a memory budget. The single-thread path uses a 10-bit Huffman table, compact 8-byte copy commands and no bounds-check panic paths in the PPMd model.

## What it costs

- Parallel mode at normal priority makes foreground work stutter, hence the low-priority default
- Read-only: it does not create RAR archives

## Problems with the evidence

- First-party; harness not in this repository
- Parallel figures use many cores against UnRAR's about 2
- Several archives were made with the author's rars writer

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> Machine: Ryzen 7 9800X3D (8 cores / 16 threads), NVMe, Windows 11.
>
> — [github.com/gelenmedya/rarchive/blob/092cfa75fa41b84962882815ed399e8…](https://github.com/gelenmedya/rarchive/blob/092cfa75fa41b84962882815ed399e84a7968ea8/docs/benchmarks.md)

> ## Speed (2026-11-06, `cc3cf2b`, high priority, best of 3 runs)
>
> — [github.com/gelenmedya/rarchive/blob/092cfa75fa41b84962882815ed399e8…](https://github.com/gelenmedya/rarchive/blob/092cfa75fa41b84962882815ed399e84a7968ea8/docs/benchmarks.md)

> | RustLegacyRemake2022.rar — WinRAR, 1.3 GB, 32 MB dictionary, 195 files | 2.79 s | 0.98 s (2.8×) | 0.28 s (**10.0×**) |
>
> — [github.com/gelenmedya/rarchive/blob/092cfa75fa41b84962882815ed399e8…](https://github.com/gelenmedya/rarchive/blob/092cfa75fa41b84962882815ed399e84a7968ea8/docs/benchmarks.md)

> | bench-solid.rar — rars, 400 MB, solid | 0.95 s | 0.21 s (**4.5×**) | 0.21 s (4.6×) | | bench.rar — rars, 400 MB, normal, 520 files | 1.03 s | 0.57 s (1.8×) | 0.063 s (**16.3×**) |
>
> — [github.com/gelenmedya/rarchive/blob/092cfa75fa41b84962882815ed399e8…](https://github.com/gelenmedya/rarchive/blob/092cfa75fa41b84962882815ed399e84a7968ea8/docs/benchmarks.md)

> Where we lose / do not win: PPMd on a single stream is **on par** with UnRAR (1.02× and 1.07×; 0.97× was also seen in separate runs).
>
> — [github.com/gelenmedya/rarchive/blob/092cfa75fa41b84962882815ed399e8…](https://github.com/gelenmedya/rarchive/blob/092cfa75fa41b84962882815ed399e84a7968ea8/docs/benchmarks.md)

> UnRAR is also multithreaded: it uses ~2 cores on average.
>
> — [github.com/gelenmedya/rarchive/blob/092cfa75fa41b84962882815ed399e8…](https://github.com/gelenmedya/rarchive/blob/092cfa75fa41b84962882815ed399e84a7968ea8/docs/benchmarks.md)

> UnRAR was run only as a reference, with the `unrar` crate
>
> — [github.com/gelenmedya/rarchive/blob/092cfa75fa41b84962882815ed399e8…](https://github.com/gelenmedya/rarchive/blob/092cfa75fa41b84962882815ed399e84a7968ea8/docs/benchmarks.md)

> license = "MIT"
>
> — [github.com/gelenmedya/rarchive/blob/092cfa75fa41b84962882815ed399e8…](https://github.com/gelenmedya/rarchive/blob/092cfa75fa41b84962882815ed399e84a7968ea8/Cargo.toml)

</details>
