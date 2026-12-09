# TeXres (single-executable TeX distribution with pdfLaTeX, XeLaTeX and LuaLaTeX engines in Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Documents, PDF and office formats](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> One-binary TeX distribution in Rust; median 1.97x faster cold builds and 12.5x faster no-change rebuilds than latexmk + TeX Live 2026 on 100 documents, same text output.

| | |
|---|---|
| **Beats** | TeX Live 2026 driven by latexmk 4.87 (pdfTeX 1.40.29, XeTeX 0.999998, LuaHBTeX 1.24.0, BibTeX 0.99e) |
| **Claimed result** | Median TeXres / TeX Live wall-time ratio over 100 documents: cold build 0.51 (1.97x faster), no-change rebuild 0.08 (12.5x faster), one-line edit 0.49 (2.06x faster); TeXres faster on 100 of 100 in each scenario. Closest document pdf_siunitx_tables: 1.94 s vs 2.15 s cold (0.90). A single one-line pdflatex pass took about 25 ms vs 89 ms; one pdfLaTeX pass over tikz_pgfplots took 8.46 s (PGO build) vs 8.31 s for /usr/bin/pdflatex, i.e. about 2% slower (derived from page data). |
| **Workload** | 100 LaTeX documents (60 pdfLaTeX, 25 XeLaTeX, 15 LuaLaTeX; 70 generated, 30 arXiv/GitHub papers, books and Beamer decks, 1 to about 300 pages) built to PDF with every pass plus BibTeX/Biber and makeindex: (a) cold build in a fresh copy, (b) rebuild with no change, (c) rebuild after a one-line edit |
| **Metric** | wall time of the whole build command, median of 5 runs per cell, reported as TeXres / TeX Live ratio |
| **Hardware** | AMD Ryzen 9 9950X3D2 (16 cores / 32 threads, governor powersave), 186.4 GiB RAM; 6 documents at once, each pinned to 4 logical CPUs shared by both tools |
| **OS** | Arch Linux, Linux 7.3.5 |
| **Toolchain** | texres 0.7.11 at eb6fdce built with scripts/build_pgo.sh (profile-guided, fat LTO, one codegen unit); rustc version not stated |
| **Measured** | 2026-11-25 |
| **Last commit** | 2026-11-25 |
| **Platforms** | macOS (arm64 and x86_64), Linux x86_64 and ARM64 (glibc 2.36+; no musl), Windows x64 |
| **Install** | brew install leoliu0/texres/texres (or the .deb/.rpm/.pkg/Windows installer from the releases page) |
| **Links** | [repository](https://github.com/leoliu0/texres) · [documentation](https://github.com/leoliu0/texres/blob/b706d4eb125f0a7e0b77009fd8e33f53c9db31bf/README.md) · [benchmark](https://github.com/leoliu0/texres/blob/b706d4eb125f0a7e0b77009fd8e33f53c9db31bf/PERFORMANCE.md) |

## Verdict

On a 100-document corpus (70 generated, 30 public papers, books and decks) the PGO release build was faster than latexmk + TeX Live on every document in every scenario, with identical page counts and pdftotext text: median ratio 0.51 cold (1.97x), 0.08 for a no-change rebuild (12.5x) and 0.49 after a one-line edit (2.06x); the closest document still came in at 0.90 cold. The comparison is careful (alternating order, restored state, 5 runs per cell, parity check before timing), but it is first-party, on one machine, for the PGO binary only, and much of the gap is driver and startup cost rather than a faster typesetting pass: on a heavy TikZ/pgfplots pass the PGO engine was level with pdflatex.

**Why tier A:** First-party, but the corpus generator, public-document manifest (pinned by sha256), PGO build script and bench100.py harness are all in the repository, per-document results and raw JSON are committed, and the CPU, OS, kernel, TeX Live versions and build flags (PGO, fat LTO, one codegen unit) are stated; the rustc version is not.

## Use it when

- You rebuild LaTeX documents often (edit-compile loops, CI) and want a single self-contained executable instead of a multi-gigabyte TeX Live install
- You want hermetic builds that never download packages or depend on system fonts

## Skip it when

- You need a package, engine feature or font setup outside the bundled TeX Live 2026 snapshot
- You install with cargo install or on Windows, Linux ARM64 or Intel macOS, which get the plain release build the benchmark did not measure
- Your builds are dominated by single heavy passes (TikZ/pgfplots), where the engine pass itself is roughly level with pdflatex

## How it is fast

The build driver re-executes its own binary for each pass instead of starting latexmk, Perl and separate TeX programs; LaTeX formats and the TeX Live package tree are embedded and zstd-compressed in independently decodable 1 MiB frames loaded by up to four threads, so there is no kpathsea file search; the interpreter packs hot state for cache locality (16-byte eqtb entries, flat control-sequence table, bulk token scans), and the shipped binary is profile-guided so the hot token-interpreter paths are laid out together.

## What it costs

- A pinned TeX Live 2026 snapshot is embedded in the binary: package updates arrive only with new TeXres releases
- Output parity is checked by page count and extracted text, not pixel-identical rendering for every document

## Problems with the evidence

- First-party benchmark on one Linux workstation; the author says to treat absolute times as machine-specific
- Only the PGO build shipped for Linux x86_64 and macOS arm64 was measured; the plain release build is described as slower and an older non-PGO run was slower than TeX Live on Beamer, TikZ/pgfplots and LuaLaTeX
- Biber was not installed on the host, so latexmk used TeXres's own biber for the 6 biblatex documents
- Most of the cold-build gain comes from driver, startup and file-lookup overhead: a one-line pass took about 25 ms vs 89 ms, but a heavy TikZ/pgfplots pass took 8.46 s vs 8.31 s for pdflatex
- TeXres writes SyncTeX by default and latexmk does not; that cost is included on the TeXres side

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> | Cold build | 100 of 100 | 0.51 (1.97× faster) | 0.90, siunitx tables (1.94 s / 2.15 s) | | No-change rebuild | 100 of 100 | 0.08 (12.5× faster) | 0.27, arXiv paper (0.013 s / 0.047 s) | | One-line edit | 100 of 100 | 0.49 (2.06× faster) | 0.86, siunitx tables (0.65 s / 0.76 s) |
>
> — [github.com/leoliu0/texres/blob/b706d4eb125f0a7e0b77009fd8e33f53c9db…](https://github.com/leoliu0/texres/blob/b706d4eb125f0a7e0b77009fd8e33f53c9db31bf/README.md)

> TeXres 0.7.11 was measured against TeX Live 2026 (`latexmk`) on 100 documents: 70 generated and 30 public papers, books and slide decks.
>
> — [github.com/leoliu0/texres/blob/b706d4eb125f0a7e0b77009fd8e33f53c9db…](https://github.com/leoliu0/texres/blob/b706d4eb125f0a7e0b77009fd8e33f53c9db31bf/README.md)

> Both run every pass and the   bibliography tool
>
> — [github.com/leoliu0/texres/blob/b706d4eb125f0a7e0b77009fd8e33f53c9db…](https://github.com/leoliu0/texres/blob/b706d4eb125f0a7e0b77009fd8e33f53c9db31bf/PERFORMANCE.md)

> On this machine a one-line `pdflatex` single pass takes about 25 ms in TeXres against 89 ms in TeX Live's `/usr/bin/pdflatex`.
>
> — [github.com/leoliu0/texres/blob/b706d4eb125f0a7e0b77009fd8e33f53c9db…](https://github.com/leoliu0/texres/blob/b706d4eb125f0a7e0b77009fd8e33f53c9db31bf/PERFORMANCE.md)

> | `/usr/bin/pdflatex` | 58.6 G | 21.9 G | 0.05 G | 8.31 s |
>
> — [github.com/leoliu0/texres/blob/b706d4eb125f0a7e0b77009fd8e33f53c9db…](https://github.com/leoliu0/texres/blob/b706d4eb125f0a7e0b77009fd8e33f53c9db31bf/PERFORMANCE.md)

> | TeXres, `build_pgo.sh` | 57.1 G | 21.0 G | 1.0 G | 8.46 s |
>
> — [github.com/leoliu0/texres/blob/b706d4eb125f0a7e0b77009fd8e33f53c9db…](https://github.com/leoliu0/texres/blob/b706d4eb125f0a7e0b77009fd8e33f53c9db31bf/PERFORMANCE.md)

> Windows, linux-aarch64,   macOS x86_64 and `cargo install` get the plain release build, which is slower   and is not measured here
>
> — [github.com/leoliu0/texres/blob/b706d4eb125f0a7e0b77009fd8e33f53c9db…](https://github.com/leoliu0/texres/blob/b706d4eb125f0a7e0b77009fd8e33f53c9db31bf/PERFORMANCE.md)

> Because Perl   `biber` was not installed on this host, `latexmk` fell back to `texres`'s   `biber` personality for the 6 `biblatex` documents
>
> — [github.com/leoliu0/texres/blob/b706d4eb125f0a7e0b77009fd8e33f53c9db…](https://github.com/leoliu0/texres/blob/b706d4eb125f0a7e0b77009fd8e33f53c9db31bf/PERFORMANCE.md)

> At that commit TeXres was slower on Beamer, TikZ/pgfplots and LuaLaTeX.
>
> — [github.com/leoliu0/texres/blob/b706d4eb125f0a7e0b77009fd8e33f53c9db…](https://github.com/leoliu0/texres/blob/b706d4eb125f0a7e0b77009fd8e33f53c9db31bf/PERFORMANCE.md)

> | CPU | AMD Ryzen 9 9950X3D2 16-Core Processor, 16 cores / 32 threads; governor `powersave` |
>
> — [github.com/leoliu0/texres/blob/b706d4eb125f0a7e0b77009fd8e33f53c9db…](https://github.com/leoliu0/texres/blob/b706d4eb125f0a7e0b77009fd8e33f53c9db31bf/PERFORMANCE.md)

> Hot interpreter state is packed for cache locality
>
> — [github.com/leoliu0/texres/blob/b706d4eb125f0a7e0b77009fd8e33f53c9db…](https://github.com/leoliu0/texres/blob/b706d4eb125f0a7e0b77009fd8e33f53c9db31bf/PERFORMANCE.md)

</details>
