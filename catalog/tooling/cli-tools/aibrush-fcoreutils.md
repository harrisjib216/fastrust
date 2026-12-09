# fcoreutils (Rust GNU coreutils replacement with SIMD and mmap)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (plus optional x86-64 assembly builds of some tools)` · `MIT` · 🟢 active

> Rust coreutils with f-prefixed binaries; up to 18-36x faster than GNU on 10 MB inputs, but a 1.1x median across 367 scenarios and slower on many small ones.

| | |
|---|---|
| **Beats** | GNU coreutils as installed on GitHub's ubuntu-latest runner (version not stated) |
| **Claimed result** | README peaks vs GNU: wc 24.8x, sort 13.9x, uniq 12.2x, cut 7.7x, tr 7.5x, unexpand 36.2x, cat 1.9x, sha256sum 1.2x. v0.22.5 raw data (GNU mean s, f mean s, speedup): wc default 10MB 0.046203 / 0.002604 (17.7); wc default 1MB 0.004438 / 0.005613 (0.8); wc -l 10MB 0.001388 / 0.001457 (1.0); sort -n 10MB 0.075521 / 0.005543 (13.6); cut -d, -f1 100KB 0.000845 / 0.001569 (0.5); cat passthrough 10MB 0.001486 / 0.001988 (0.7); sha256sum 10 files 0.001355 / 0.00252 (0.5); median of 367 scenarios 1.1x (derived from page data) |
| **Workload** | 367 command scenarios across 101 coreutils tools on generated 100 KB to 10 MB text, CSV and binary files, plus multi-file cases |
| **Metric** | Wall time (hyperfine mean, 3 warmups and 10 runs) |
| **Hardware** | GitHub Actions ubuntu-latest runner (CPU not recorded) |
| **OS** | Linux x86_64 (Ubuntu) |
| **Toolchain** | fcoreutils v0.22.5 release binaries |
| **Measured** | 2026-03-15 |
| **Last commit** | 2026-03-17 |
| **Platforms** | Linux x86_64 and aarch64, macOS arm64 and Windows (compatibility tested mainly on Linux x86_64) |
| **Install** | cargo install fcoreutils (binaries are prefixed with f, e.g. fwc, fsort) |
| **Links** | [repository](https://github.com/AiBrush/fcoreutils) · [documentation](https://docs.rs/fcoreutils) · [benchmark](https://github.com/AiBrush/coreutils-rs-independent-test/blob/325c307e3be02d361972d57c0cc195ba59ca6dbf/results/benchmarks/v0.22.5/linux_x86_64.json) |

## Verdict

The README's per-tool speedups (wc 24.8x, sort 13.9x, unexpand 36.2x) are, as it says, the peak across each tool's scenarios. In the v0.22.5 run's raw data, wc is 17.7x on a 10 MB file but 0.8x on 1 MB and 1.0x for wc -l; cut is 0.5x on 100 KB; cat is 0.6-0.7x on plain passthrough; sha256sum is 0.5x over 10 files. Across all 367 timed scenarios the median is 1.1x and 135 are slower than GNU (derived from page data). The large wins on 10 MB inputs are real; the headline overstates the typical case, and the 'independent' test repository belongs to the same GitHub account.

**Why tier C:** First-party: hyperfine on GitHub Actions ubuntu-latest runners, with scripts and per-scenario JSON public, but no CPU, GNU coreutils version or locale recorded, and each tool benchmarked in a separate CI job.

## Use it when

- Batch processing of multi-megabyte files with wc, sort, uniq, cut, tr or base64

## Skip it when

- Small inputs and many-file invocations, where start-up dominates and it is often slower than GNU
- Scripts that depend on exact GNU behaviour in the few areas where compatibility tests still fail (e.g. numfmt locales)

## How it is fast

Tools memory-map their input and scan it with SIMD byte searches, use splice for copying, and split large inputs across threads in tools such as wc, sort, uniq, cut, tr and base64, where GNU's implementations work through the input in one thread.

## What it costs

- Binaries are 10-30x larger than GNU's (e.g. wc 629.2 KB vs 54.5 KB)

## Problems with the evidence

- Headline numbers are per-tool maxima across scenarios
- The 'independent' benchmark repository is maintained by the same account
- CI runners vary between jobs and the GNU version and locale are not recorded

## Evidence

<details>
<summary>22 quotes from the sources, checked 2026-12-09</summary>

> Speedup is peak across all benchmark scenarios.
>
> — [github.com/AiBrush/fcoreutils/blob/29d0bfab6616bff965663bba21cf4051…](https://github.com/AiBrush/fcoreutils/blob/29d0bfab6616bff965663bba21cf40510731631a/README.md)

> | wc | ✅ 77/77 | **24.8x** | |
>
> — [github.com/AiBrush/fcoreutils/blob/29d0bfab6616bff965663bba21cf4051…](https://github.com/AiBrush/fcoreutils/blob/29d0bfab6616bff965663bba21cf40510731631a/README.md)

> | sort | ✅ 111/111 | **13.9x** | |
>
> — [github.com/AiBrush/fcoreutils/blob/29d0bfab6616bff965663bba21cf4051…](https://github.com/AiBrush/fcoreutils/blob/29d0bfab6616bff965663bba21cf40510731631a/README.md)

> | uniq | ✅ 85/85 | **12.2x** | |
>
> — [github.com/AiBrush/fcoreutils/blob/29d0bfab6616bff965663bba21cf4051…](https://github.com/AiBrush/fcoreutils/blob/29d0bfab6616bff965663bba21cf40510731631a/README.md)

> | unexpand | ✅ 26/26 | **36.2x** | |
>
> — [github.com/AiBrush/fcoreutils/blob/29d0bfab6616bff965663bba21cf4051…](https://github.com/AiBrush/fcoreutils/blob/29d0bfab6616bff965663bba21cf40510731631a/README.md)

> | cut | ✅ 96/96 | **7.7x** | |
>
> — [github.com/AiBrush/fcoreutils/blob/29d0bfab6616bff965663bba21cf4051…](https://github.com/AiBrush/fcoreutils/blob/29d0bfab6616bff965663bba21cf40510731631a/README.md)

> | tr | ✅ 59/59 | **7.5x** | |
>
> — [github.com/AiBrush/fcoreutils/blob/29d0bfab6616bff965663bba21cf4051…](https://github.com/AiBrush/fcoreutils/blob/29d0bfab6616bff965663bba21cf40510731631a/README.md)

> | cat | ✅ 49/49 | 1.9x | I/O-bound — near kernel splice limit |
>
> — [github.com/AiBrush/fcoreutils/blob/29d0bfab6616bff965663bba21cf4051…](https://github.com/AiBrush/fcoreutils/blob/29d0bfab6616bff965663bba21cf40510731631a/README.md)

> | sha256sum | ✅ 34/34 | 1.2x | |
>
> — [github.com/AiBrush/fcoreutils/blob/29d0bfab6616bff965663bba21cf4051…](https://github.com/AiBrush/fcoreutils/blob/29d0bfab6616bff965663bba21cf40510731631a/README.md)

> *Source: [AiBrush/coreutils-rs-independent-test](https://github.com/AiBrush/coreutils-rs-independent-test) — Linux x86_64, GitHub Actions, hyperfine*
>
> — [github.com/AiBrush/fcoreutils/blob/29d0bfab6616bff965663bba21cf4051…](https://github.com/AiBrush/fcoreutils/blob/29d0bfab6616bff965663bba21cf40510731631a/README.md)

> "timestamp": "2026-03-15T12:20:19Z"
>
> — [github.com/AiBrush/coreutils-rs-independent-test/blob/325c307e3be02…](https://github.com/AiBrush/coreutils-rs-independent-test/blob/325c307e3be02d361972d57c0cc195ba59ca6dbf/results/benchmarks/v0.22.5/linux_x86_64.json)

> "warmup": 3,       "runs": 10,
>
> — [github.com/AiBrush/coreutils-rs-independent-test/blob/325c307e3be02…](https://github.com/AiBrush/coreutils-rs-independent-test/blob/325c307e3be02d361972d57c0cc195ba59ca6dbf/results/benchmarks/v0.22.5/linux_x86_64.json)

> "name": "default 10MB text",           "gnu_mean": 0.046203,           "f_mean": 0.002604,           "speedup": 17.7
>
> — [github.com/AiBrush/coreutils-rs-independent-test/blob/325c307e3be02…](https://github.com/AiBrush/coreutils-rs-independent-test/blob/325c307e3be02d361972d57c0cc195ba59ca6dbf/results/benchmarks/v0.22.5/linux_x86_64.json)

> "name": "default 1MB text",           "gnu_mean": 0.004438,           "f_mean": 0.005613,           "speedup": 0.8
>
> — [github.com/AiBrush/coreutils-rs-independent-test/blob/325c307e3be02…](https://github.com/AiBrush/coreutils-rs-independent-test/blob/325c307e3be02d361972d57c0cc195ba59ca6dbf/results/benchmarks/v0.22.5/linux_x86_64.json)

> "name": "-l 10MB text",           "gnu_mean": 0.001388,           "f_mean": 0.001457,           "speedup": 1.0
>
> — [github.com/AiBrush/coreutils-rs-independent-test/blob/325c307e3be02…](https://github.com/AiBrush/coreutils-rs-independent-test/blob/325c307e3be02d361972d57c0cc195ba59ca6dbf/results/benchmarks/v0.22.5/linux_x86_64.json)

> "name": "-n numeric 10MB",           "gnu_mean": 0.075521,           "f_mean": 0.005543,           "speedup": 13.6
>
> — [github.com/AiBrush/coreutils-rs-independent-test/blob/325c307e3be02…](https://github.com/AiBrush/coreutils-rs-independent-test/blob/325c307e3be02d361972d57c0cc195ba59ca6dbf/results/benchmarks/v0.22.5/linux_x86_64.json)

> "name": "-d, -f1 100KB text",           "gnu_mean": 0.000845,           "f_mean": 0.001569,           "speedup": 0.5
>
> — [github.com/AiBrush/coreutils-rs-independent-test/blob/325c307e3be02…](https://github.com/AiBrush/coreutils-rs-independent-test/blob/325c307e3be02d361972d57c0cc195ba59ca6dbf/results/benchmarks/v0.22.5/linux_x86_64.json)

> "name": "passthrough 10MB",           "gnu_mean": 0.001486,           "f_mean": 0.001988,           "speedup": 0.7
>
> — [github.com/AiBrush/coreutils-rs-independent-test/blob/325c307e3be02…](https://github.com/AiBrush/coreutils-rs-independent-test/blob/325c307e3be02d361972d57c0cc195ba59ca6dbf/results/benchmarks/v0.22.5/linux_x86_64.json)

> "name": "passthrough 1MB",           "gnu_mean": 0.000734,           "f_mean": 0.001223,           "speedup": 0.6
>
> — [github.com/AiBrush/coreutils-rs-independent-test/blob/325c307e3be02…](https://github.com/AiBrush/coreutils-rs-independent-test/blob/325c307e3be02d361972d57c0cc195ba59ca6dbf/results/benchmarks/v0.22.5/linux_x86_64.json)

> "name": "10 files",           "gnu_mean": 0.001355,           "f_mean": 0.00252,           "speedup": 0.5
>
> — [github.com/AiBrush/coreutils-rs-independent-test/blob/325c307e3be02…](https://github.com/AiBrush/coreutils-rs-independent-test/blob/325c307e3be02d361972d57c0cc195ba59ca6dbf/results/benchmarks/v0.22.5/linux_x86_64.json)

> | wc | 629.2 KB | 54.5 KB |
>
> — [github.com/AiBrush/coreutils-rs-independent-test/blob/325c307e3be02…](https://github.com/AiBrush/coreutils-rs-independent-test/blob/325c307e3be02d361972d57c0cc195ba59ca6dbf/README.md)

> name: Bench/${{ matrix.tool }}     needs: setup     runs-on: ubuntu-latest
>
> — [github.com/AiBrush/coreutils-rs-independent-test/blob/325c307e3be02…](https://github.com/AiBrush/coreutils-rs-independent-test/blob/325c307e3be02d361972d57c0cc195ba59ca6dbf/.github/workflows/ci.yml)

</details>
