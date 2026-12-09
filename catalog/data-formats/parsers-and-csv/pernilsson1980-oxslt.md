# oxslt (XSLT 1.0 processor, against xsltproc)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Parsers and CSV](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Memory-safe drop-in for xsltproc (XSLT 1.0) with byte-identical output that was 1.1x-3.9x faster and used about half the memory on 15 workloads.

| | |
|---|---|
| **Beats** | xsltproc from Debian bookworm (libxslt 1.1.35 on libxml2 2.9.14), the standard XSLT 1.0 command in documentation and build pipelines |
| **Claimed result** | hyperfine wall time, xsltproc vs oxslt: docbook-chunked 11444.5 ms vs 8031.7 ms (1.42x); wireshark-values-FIX50SP2 31.9 ms vs 9.8 ms (3.27x); html-report-27MB 2589.8 ms vs 1177.7 ms (2.20x); grouping-5k 566.4 ms vs 145.7 ms (3.89x); identity-27MB 1057.5 ms vs 787.8 ms (1.34x); fluidsynth-html 3.9 ms vs 3.5 ms (1.12x); peak memory 717.7 MB vs 390.1 MB on html-report-27MB |
| **Workload** | 15 workloads: 8 real build stylesheets (GnuCash, GIMP, darktable, FluidSynth, Wireshark) on their inputs, Wireshark Values.xsl on a 523 KB input, synthetic identity, report, sort, recursion and grouping transforms on 27 MB and 5k-record documents, and DocBook XSL's chunker on a 400-page book |
| **Metric** | wall time (hyperfine mean of 20 runs, 5 for big workloads), peak RSS |
| **Hardware** | Apple Silicon Mac, Colima VM with 6 CPUs and 8 GB, native arm64 |
| **OS** | Debian bookworm container (Linux arm64) |
| **Toolchain** | Rust 1.99.1, release profile with fat LTO and one codegen unit, no PGO |
| **Measured** | 2026-11-15 |
| **Last commit** | 2026-11-27 |
| **Platforms** | Any Rust target with std; command-line binary and library; #![forbid(unsafe_code)] |
| **Install** | cargo install oxslt |
| **Links** | [repository](https://github.com/pernilsson1980/oxslt) · [documentation](https://docs.rs/oxslt) · [benchmark](https://github.com/pernilsson1980/oxslt/blob/ba0a018551a1ec1e1eee0367c49c58725ab88db5/tests/bench/RESULTS.md) |

## Verdict

With output byte-identical on all 15 workloads, oxslt was faster than xsltproc on every one, from 1.12x on a small HTML stylesheet to 3.89x on grouping and 3.27x on Wireshark's largest real input, and used about half the memory. The real DocBook build gained 1.42x, so expect 1.2x-1.5x on typical documentation builds.

**Why tier A:** First-party, but scripts/bench.sh and the Dockerfile are in the repository, both tools run in the same container with versions stated, output is compared before timing, and the build profile and Rust 1.99.1 are recorded.

## Use it when

- Documentation or build pipelines that run xsltproc many times (DocBook, man pages, generated sources)
- You want a memory-safe XSLT processor for untrusted inputs without changing command lines

## Skip it when

- You need XSLT 2.0/3.0 (Saxon) rather than XSLT 1.0
- You rely on extension elements it does not support, such as redirect:write

## How it is fast

Documents are arenas: every node in one Vec in document order with interned names, so name tests and template matching compare small integers and memory per node is about half of libxml2's tree. XPath steps walk paths lazily and stop at the first match where the result allows it, which turns the quadratic grouping workload from building a node-set per record into an early exit (the 3.89x row). Stylesheet compilation still dominates short DocBook runs.

## What it costs

- XSLT 1.0 only, with a subset of extension elements
- A young reimplementation of a decades-old, widely deployed tool

## Problems with the evidence

- The baseline is Debian bookworm's libxml2 2.9.14 and libxslt 1.1.35; newer libxml2 releases have their own performance work
- Measured in a Linux VM on one Apple Silicon Mac
- Short real-stylesheet workloads are a few milliseconds and mostly start-up and parsing
- Version 0.1.x, published in November 2026
- The 3.89x grouping row comes from a lazy-evaluation fix made on the day of the measurement for a workload that is quadratic by design

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> - **Both tools run as native arm64 code** in the same Debian bookworm container (`tests/bench/Dockerfile`), on Apple Silicon in Colima's VM (6 CPUs, 8 GB).
>
> — [github.com/pernilsson1980/oxslt/blob/ba0a018551a1ec1e1eee0367c49c58…](https://github.com/pernilsson1980/oxslt/blob/ba0a018551a1ec1e1eee0367c49c58725ab88db5/tests/bench/RESULTS.md)

> - **xsltproc:** Debian's, libxml2 2.9.14 and libxslt 1.1.35
>
> — [github.com/pernilsson1980/oxslt/blob/ba0a018551a1ec1e1eee0367c49c58…](https://github.com/pernilsson1980/oxslt/blob/ba0a018551a1ec1e1eee0367c49c58725ab88db5/tests/bench/RESULTS.md)

> - **oxslt:** a release build with fat LTO and one codegen unit (`[profile.release]` in `Cargo.toml`), no profile-guided optimisation, Rust 1.99.1.
>
> — [github.com/pernilsson1980/oxslt/blob/ba0a018551a1ec1e1eee0367c49c58…](https://github.com/pernilsson1980/oxslt/blob/ba0a018551a1ec1e1eee0367c49c58725ab88db5/tests/bench/RESULTS.md)

> | gimp-authors | yes | 2.5 ± 0.0 | 1.7 ± 0.1 | 1.46x | 5.8 | 3.0 | | darktable-prefs | yes | 10.2 ± 0.3 | 8.0 ± 0.2 | 1.27x | 7.8 | 4.8 | | darktable-conf | yes | 7.3 ± 0.2 | 5.9 ± 0.1 | 1.24x | 7.5 | 4.4 | | fluidsynth-html | yes | 3.9 ± 0.1 | 3.5 ± 0.2 | 1.12x | 6.8 | 3.8 | | wireshark-values | yes | 14.9 ± 0.3 | 6.1 ± 0.2 | 2.43x | 10.5 | 5.0 | | wireshark-hfdecl | yes | 10.2 ± 0.4 | 5.5 ± 0.6 …
>
> — [github.com/pernilsson1980/oxslt/blob/ba0a018551a1ec1e1eee0367c49c58…](https://github.com/pernilsson1980/oxslt/blob/ba0a018551a1ec1e1eee0367c49c58725ab88db5/tests/bench/RESULTS.md)

> Measured 2026-11-15 with `scripts/bench.sh`
>
> — [github.com/pernilsson1980/oxslt/blob/ba0a018551a1ec1e1eee0367c49c58…](https://github.com/pernilsson1980/oxslt/blob/ba0a018551a1ec1e1eee0367c49c58725ab88db5/tests/bench/RESULTS.md)

> In drop-in testing, GIMP's manual built about twice as fast and Csound's 1,751 pages about 1.2 times.
>
> — [github.com/pernilsson1980/oxslt/blob/ba0a018551a1ec1e1eee0367c49c58…](https://github.com/pernilsson1980/oxslt/blob/ba0a018551a1ec1e1eee0367c49c58725ab88db5/README.md)

</details>
