# uutils coreutils (Rust Coreutils)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Rust reimplementation of GNU coreutils; a handful of utilities (sort, join, base32/base64, cut on large inputs) measure 1.2x to 3.7x faster than GNU, others are level or slower.

| | |
|---|---|
| **Beats** | GNU coreutils (9.4 in the basenc measurements; the version is not stated for the release-note figures) |
| **Claimed result** | Release notes, compared to GNU: sort 3.72x faster for regular sorting and 1.46x for numeric sorting, expand 1.80x, nl 1.57x, unexpand 1.50x, base64 1.20x, fold 1.19x, uniq -c 1.13x (0.3.0); tr from 9.81x slower to 1.58x faster (0.2.0); join 2.5x faster than GNU (0.11.0). basenc page, 1 GiB of random bytes in /dev/shm against GNU coreutils 9.4: --base64 encode 965.1 ms (GNU) vs 696.6 ms (1.39x); --base32hex decode 7.154 s vs 2.679 s (2.67x); --z85 decode with --ignore-garbage 14.4s vs 2.80s; --base16 encode 836ms vs 884ms, 5.7% slower; base64 on a 4 GB file 5.326 s vs 3.006 s (1.77x). Independent (choose's benchmark, M1 MacBook Pro): cut -f 4-6 on 10 million lines 723.9 ms (uutils) vs 1.672 s (GNU), on 1,000 lines 6.213 ms vs 4.565 ms. |
| **Workload** | Per-utility command-line runs against the GNU binaries: base64/base32/z85/base16 encoding and decoding of a 1 GiB in-memory file and a 4 GB file (hyperfine and poop); sort, expand, nl, tr, join and others on unstated inputs; cut on lorem-ipsum text files of 1,000 to 10 million lines (choose's benchmark) |
| **Metric** | time |
| **Hardware** | Not stated for the project's own figures; 2021 MacBook Pro, Apple M1, 16 GB for the independent cut measurement |
| **OS** | Linux (/dev/shm and /usr/bin/basenc) for the basenc page; macOS for the cut measurement |
| **Toolchain** | uutils built with cargo build --release (basenc page, commit a0718ef0); GNU coreutils 9.4 |
| **Measured** | 2024-09-27 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux, macOS, Windows, the BSDs and WASI; the default coreutils on Ubuntu 25.10 |
| **Install** | cargo install coreutils (a multicall binary), a release binary, or your distribution's rust-coreutils package |
| **Links** | [repository](https://github.com/uutils/coreutils) · [documentation](https://uutils.org/coreutils/docs/) · [benchmark](https://github.com/uutils/coreutils/blob/d02b4b51c37ddba16c9954029ca5aed9fc89ea45/src/uu/basenc/BENCHMARKING.md) |

## Verdict

The project publishes per-utility wins over GNU (sort 3.72x, join 2.5x, base32hex decoding 2.67x, base64 1.39x to 1.77x), and an independent benchmark in the choose repository has uutils cut 2.3x faster than GNU cut on 10 million lines. But these are scattered, mostly undocumented measurements of a few utilities, its own basenc page shows base16 encoding 5.7% slower than GNU, a changelog entry says du is slower than GNU's, and the same independent run had uutils cut slower than GNU's on small inputs; it is not a blanket faster replacement.

**Why tier C:** First-party. The basenc page gives the commands, the uutils commit and the GNU version but no machine; the release-note figures give no method, input, machine or GNU version. The one independent data point (choose's benchmark, M1 MacBook Pro) covers only cut.

## Use it when

- You need the same utilities across Linux, macOS, Windows and WASI, or you are on a distribution that ships them by default
- Pipelines dominated by the utilities with published wins, such as sort, join, cut on large files, or base64 and base32 coding of large files

## Skip it when

- You are switching only for speed: most utilities have no published comparison, and some (du, base16 encoding, cut on small inputs) measured slower than GNU
- Scripts that depend on GNU behaviour still marked as failing in the GNU test suite (23 failing tests at 0.11.0)

## How it is fast

Per-utility work rather than one technique: SIMD base64 through the base64-simd crate, multithreaded sorting, skipping locale-aware comparison in join when it cannot change the result, zero-copy paths (splice, copy_file_range) in cat, tee and cp, and profile-guided optimization of the release builds (up to 31% by the project's account).

## What it costs

- Not yet fully GNU-compatible: some options, messages and edge cases differ
- Slightly higher memory use in the measured basenc runs (about 2.6 MB vs 2.0 MB peak RSS)

## Problems with the evidence

- The release-note figures state no input, machine, GNU version or method
- The basenc page names no hardware, and its section headings mark both wins and the base16 loss
- Utility versions move fast (0.2.0 to 0.13.0 between September 2025 and November 2026), so per-utility numbers age quickly
- The independent cut numbers are from one MacBook run in choose's repository, against GNU cut installed as gcut
- A second independent cut data point is in the README of tuc, a competing cut replacement (hyperfine on the public all_train.csv data; machine, row count and versions not stated): uutils cut selected three comma-separated fields in 1.764 s against 5.726 s for GNU cut, about 3.2x (derived from page data); like choose's run it covers only cut.

## Evidence

<details>
<summary>40 quotes from the sources, checked 2026-12-10</summary>

> Compared to GNU:   - `base64` is **1.20x faster**   - `expand` is **1.80x faster**   - `unexpand` is **1.50x faster**   - `nl` is **1.57x faster**   - `sort` is **3.72x faster** for regular sorting and **1.46x faster** for numeric sorting   - `fold` is **1.19x faster** through optimization   - `uniq -c`: **1.13x faster**
>
> — [github.com/uutils/coreutils/blob/d02b4b51c37ddba16c9954029ca5aed9fc…](https://github.com/uutils/coreutils/blob/d02b4b51c37ddba16c9954029ca5aed9fc89ea45/docs/src/release-notes/0.3.0.md)

> Notable example: `tr` went from **9.81x slower** than GNU to **1.58x faster** — a 15x improvement!
>
> — [github.com/uutils/coreutils/blob/d02b4b51c37ddba16c9954029ca5aed9fc…](https://github.com/uutils/coreutils/blob/d02b4b51c37ddba16c9954029ca5aed9fc89ea45/docs/src/release-notes/0.2.0.md)

> `join`: 1.37x faster on paired input, 2.5x faster than GNU, by skipping the locale comparison when it cannot change the result
>
> — [github.com/uutils/coreutils/blob/d02b4b51c37ddba16c9954029ca5aed9fc…](https://github.com/uutils/coreutils/blob/d02b4b51c37ddba16c9954029ca5aed9fc89ea45/docs/src/release-notes/0.11.0.md)

> **PGO (profile-guided optimization) release builds**: up to 31% faster
>
> — [github.com/uutils/coreutils/blob/d02b4b51c37ddba16c9954029ca5aed9fc…](https://github.com/uutils/coreutils/blob/d02b4b51c37ddba16c9954029ca5aed9fc89ea45/docs/src/release-notes/0.11.0.md)

> * du: our implementation is slower than GNU's by @wilmerdooley in https://github.com/uutils/coreutils/pull/13296
>
> — [github.com/uutils/coreutils/blob/d02b4b51c37ddba16c9954029ca5aed9fc…](https://github.com/uutils/coreutils/blob/d02b4b51c37ddba16c9954029ca5aed9fc89ea45/docs/src/release-notes/0.10.0.md)

> As of September 2024, uutils' `basenc` has runtime performance equal to or superior to GNU Core Utilities' `basenc` in in most scenarios.
>
> — [github.com/uutils/coreutils/blob/d02b4b51c37ddba16c9954029ca5aed9fc…](https://github.com/uutils/coreutils/blob/d02b4b51c37ddba16c9954029ca5aed9fc89ea45/src/uu/basenc/BENCHMARKING.md)

> ## Benchmark results (2024-09-27)
>
> — [github.com/uutils/coreutils/blob/d02b4b51c37ddba16c9954029ca5aed9fc…](https://github.com/uutils/coreutils/blob/d02b4b51c37ddba16c9954029ca5aed9fc89ea45/src/uu/basenc/BENCHMARKING.md)

> a0718ef0ffd50539a2e2bc0095c9fadcd70ab857
>
> — [github.com/uutils/coreutils/blob/d02b4b51c37ddba16c9954029ca5aed9fc…](https://github.com/uutils/coreutils/blob/d02b4b51c37ddba16c9954029ca5aed9fc89ea45/src/uu/basenc/BENCHMARKING.md)

> basenc (GNU coreutils) 9.4
>
> — [github.com/uutils/coreutils/blob/d02b4b51c37ddba16c9954029ca5aed9fc…](https://github.com/uutils/coreutils/blob/d02b4b51c37ddba16c9954029ca5aed9fc89ea45/src/uu/basenc/BENCHMARKING.md)

> Benchmark 1: /usr/bin/basenc --base64 -- /dev/shm/one-random-gibibyte 1>/dev/null   Time (mean ± σ):     965.1 ms ±   7.9 ms
>
> — [github.com/uutils/coreutils/blob/d02b4b51c37ddba16c9954029ca5aed9fc…](https://github.com/uutils/coreutils/blob/d02b4b51c37ddba16c9954029ca5aed9fc89ea45/src/uu/basenc/BENCHMARKING.md)

> Benchmark 2: ./target/release/basenc --base64 -- /dev/shm/one-random-gibibyte 1>/dev/null   Time (mean ± σ):     696.6 ms ±   9.1 ms
>
> — [github.com/uutils/coreutils/blob/d02b4b51c37ddba16c9954029ca5aed9fc…](https://github.com/uutils/coreutils/blob/d02b4b51c37ddba16c9954029ca5aed9fc89ea45/src/uu/basenc/BENCHMARKING.md)

> 1.39 ±  0.02  /usr/bin/basenc --base64 -- /dev/shm/one-random-gibibyte 1>/dev/null
>
> — [github.com/uutils/coreutils/blob/d02b4b51c37ddba16c9954029ca5aed9fc…](https://github.com/uutils/coreutils/blob/d02b4b51c37ddba16c9954029ca5aed9fc89ea45/src/uu/basenc/BENCHMARKING.md)

> ➖ Slower than GNU Core Utilities
>
> — [github.com/uutils/coreutils/blob/d02b4b51c37ddba16c9954029ca5aed9fc…](https://github.com/uutils/coreutils/blob/d02b4b51c37ddba16c9954029ca5aed9fc89ea45/src/uu/basenc/BENCHMARKING.md)

> wall_time           836ms ± 13.3ms
>
> — [github.com/uutils/coreutils/blob/d02b4b51c37ddba16c9954029ca5aed9fc…](https://github.com/uutils/coreutils/blob/d02b4b51c37ddba16c9954029ca5aed9fc89ea45/src/uu/basenc/BENCHMARKING.md)

> wall_time           884ms ± 6.38ms     878ms …  895ms          0 ( 0%)        💩+  5.7% ±  1.6%
>
> — [github.com/uutils/coreutils/blob/d02b4b51c37ddba16c9954029ca5aed9fc…](https://github.com/uutils/coreutils/blob/d02b4b51c37ddba16c9954029ca5aed9fc89ea45/src/uu/basenc/BENCHMARKING.md)

> peak_rss           2.05MB ± 73.0KB
>
> — [github.com/uutils/coreutils/blob/d02b4b51c37ddba16c9954029ca5aed9fc…](https://github.com/uutils/coreutils/blob/d02b4b51c37ddba16c9954029ca5aed9fc89ea45/src/uu/basenc/BENCHMARKING.md)

> peak_rss           2.65MB ± 66.8KB
>
> — [github.com/uutils/coreutils/blob/d02b4b51c37ddba16c9954029ca5aed9fc…](https://github.com/uutils/coreutils/blob/d02b4b51c37ddba16c9954029ca5aed9fc89ea45/src/uu/basenc/BENCHMARKING.md)

> Benchmark 1: /usr/bin/basenc --base32hex --decode -- /dev/shm/one-random-gibibyte-base32hex-encoded 1>/dev/null   Time (mean ± σ):      7.154 s ±  0.082 s
>
> — [github.com/uutils/coreutils/blob/d02b4b51c37ddba16c9954029ca5aed9fc…](https://github.com/uutils/coreutils/blob/d02b4b51c37ddba16c9954029ca5aed9fc89ea45/src/uu/basenc/BENCHMARKING.md)

> Benchmark 2: ./target/release/basenc --base32hex --decode -- /dev/shm/one-random-gibibyte-base32hex-encoded 1>/dev/null   Time (mean ± σ):      2.679 s ±  0.025 s
>
> — [github.com/uutils/coreutils/blob/d02b4b51c37ddba16c9954029ca5aed9fc…](https://github.com/uutils/coreutils/blob/d02b4b51c37ddba16c9954029ca5aed9fc89ea45/src/uu/basenc/BENCHMARKING.md)

> 2.67 ±  0.04  /usr/bin/basenc --base32hex --decode
>
> — [github.com/uutils/coreutils/blob/d02b4b51c37ddba16c9954029ca5aed9fc…](https://github.com/uutils/coreutils/blob/d02b4b51c37ddba16c9954029ca5aed9fc89ea45/src/uu/basenc/BENCHMARKING.md)

> wall_time          14.4s  ± 68.4ms
>
> — [github.com/uutils/coreutils/blob/d02b4b51c37ddba16c9954029ca5aed9fc…](https://github.com/uutils/coreutils/blob/d02b4b51c37ddba16c9954029ca5aed9fc89ea45/src/uu/basenc/BENCHMARKING.md)

> wall_time          2.80s  ± 17.9ms
>
> — [github.com/uutils/coreutils/blob/d02b4b51c37ddba16c9954029ca5aed9fc…](https://github.com/uutils/coreutils/blob/d02b4b51c37ddba16c9954029ca5aed9fc89ea45/src/uu/basenc/BENCHMARKING.md)

> ## SIMD Benchmark Results (2025-09-08)
>
> — [github.com/uutils/coreutils/blob/d02b4b51c37ddba16c9954029ca5aed9fc…](https://github.com/uutils/coreutils/blob/d02b4b51c37ddba16c9954029ca5aed9fc89ea45/src/uu/basenc/BENCHMARKING.md)

> Benchmark 1: /usr/bin/base64 /tmp/oneline_4G.txt   Time (mean ± σ):      5.326 s ±  0.193 s
>
> — [github.com/uutils/coreutils/blob/d02b4b51c37ddba16c9954029ca5aed9fc…](https://github.com/uutils/coreutils/blob/d02b4b51c37ddba16c9954029ca5aed9fc89ea45/src/uu/basenc/BENCHMARKING.md)

> Benchmark 2: ./target/release/coreutils base64 /tmp/oneline_4G.txt   Time (mean ± σ):      3.006 s ±  0.129 s
>
> — [github.com/uutils/coreutils/blob/d02b4b51c37ddba16c9954029ca5aed9fc…](https://github.com/uutils/coreutils/blob/d02b4b51c37ddba16c9954029ca5aed9fc89ea45/src/uu/basenc/BENCHMARKING.md)

> 1.77 ± 0.10 times faster than /usr/bin/base64 /tmp/oneline_4G.txt
>
> — [github.com/uutils/coreutils/blob/d02b4b51c37ddba16c9954029ca5aed9fc…](https://github.com/uutils/coreutils/blob/d02b4b51c37ddba16c9954029ca5aed9fc89ea45/src/uu/basenc/BENCHMARKING.md)

> Continuously improving performance; significant slowdowns relative to other coreutils implementations   are treated as bugs
>
> — [github.com/uutils/coreutils/blob/d02b4b51c37ddba16c9954029ca5aed9fc…](https://github.com/uutils/coreutils/blob/d02b4b51c37ddba16c9954029ca5aed9fc89ea45/README.md)

> **653 passing GNU tests (+8)**, 23 failures (-6) and no erroring test
>
> — [github.com/uutils/coreutils/blob/d02b4b51c37ddba16c9954029ca5aed9fc…](https://github.com/uutils/coreutils/blob/d02b4b51c37ddba16c9954029ca5aed9fc89ea45/docs/src/release-notes/0.11.0.md)

> The results from a 2021 MacBook Pro w/ M1 processor and 16GB of RAM are below.
>
> — [github.com/theryangeary/choose/blob/f1c53eef5706a767b7327889c2bf1c0…](https://github.com/theryangeary/choose/blob/f1c53eef5706a767b7327889c2bf1c09a3c4006e/benchmarking.md)

> [uutils/coreutils](https://github.com/uutils/coreutils) is included as well (labeled `ucut`).
>
> — [github.com/theryangeary/choose/blob/f1c53eef5706a767b7327889c2bf1c0…](https://github.com/theryangeary/choose/blob/f1c53eef5706a767b7327889c2bf1c09a3c4006e/benchmarking.md)

> 10000000 test/benchinput10000k.txt
>
> — [github.com/theryangeary/choose/blob/f1c53eef5706a767b7327889c2bf1c0…](https://github.com/theryangeary/choose/blob/f1c53eef5706a767b7327889c2bf1c09a3c4006e/benchmarking.md)

> 1k      gcut        4.565  ms  (4.521  ms  ..  4.604  ms)
>
> — [github.com/theryangeary/choose/blob/f1c53eef5706a767b7327889c2bf1c0…](https://github.com/theryangeary/choose/blob/f1c53eef5706a767b7327889c2bf1c09a3c4006e/benchmarking.md)

> 1k      ucut        6.213  ms  (6.054  ms  ..  6.483  ms)
>
> — [github.com/theryangeary/choose/blob/f1c53eef5706a767b7327889c2bf1c0…](https://github.com/theryangeary/choose/blob/f1c53eef5706a767b7327889c2bf1c09a3c4006e/benchmarking.md)

> 10000k  ucut        723.9  ms  (700.7  ms  ..  757.3  ms)
>
> — [github.com/theryangeary/choose/blob/f1c53eef5706a767b7327889c2bf1c0…](https://github.com/theryangeary/choose/blob/f1c53eef5706a767b7327889c2bf1c09a3c4006e/benchmarking.md)

> 10000k  gcut        1.672  s   (1.662  s   ..  1.684  s)
>
> — [github.com/theryangeary/choose/blob/f1c53eef5706a767b7327889c2bf1c0…](https://github.com/theryangeary/choose/blob/f1c53eef5706a767b7327889c2bf1c09a3c4006e/benchmarking.md)

> bench "coreutils cut -f 4-6 -d ' ' ${i}"
>
> — [github.com/theryangeary/choose/blob/f1c53eef5706a767b7327889c2bf1c0…](https://github.com/theryangeary/choose/blob/f1c53eef5706a767b7327889c2bf1c09a3c4006e/test/bench.sh)

> | `uutils/coreutils cut -d , -f 1,8,19 tmp/data.csv > /dev/null`           |  1.764 ± 0.008 |   1.756 |   1.774 |  1.63 ± 0.02 |
>
> — [github.com/riquito/tuc/blob/a095f7ce9bcdffb525d3be26ed14744b50490ad…](https://github.com/riquito/tuc/blob/a095f7ce9bcdffb525d3be26ed14744b50490ad6/README.md)

> | `cut -d, -f1,8,19 tmp/data.csv > /dev/null`                              |  5.726 ± 0.012 |   5.712 |   5.742 |  5.30 ± 0.06 |
>
> — [github.com/riquito/tuc/blob/a095f7ce9bcdffb525d3be26ed14744b50490ad…](https://github.com/riquito/tuc/blob/a095f7ce9bcdffb525d3be26ed14744b50490ad6/README.md)

> | `uutils/coreutils cut -d , -f 1,19,8 tmp/data.csv > /dev/null`           |  1.769 ± 0.006 |   1.763 |   1.779 |  1.62 ± 0.01 |
>
> — [github.com/riquito/tuc/blob/a095f7ce9bcdffb525d3be26ed14744b50490ad…](https://github.com/riquito/tuc/blob/a095f7ce9bcdffb525d3be26ed14744b50490ad6/README.md)

> | `cut -d, -f1,19,8 tmp/data.csv > /dev/null`                              |  5.723 ± 0.005 |   5.718 |   5.728 |  5.24 ± 0.03 |
>
> — [github.com/riquito/tuc/blob/a095f7ce9bcdffb525d3be26ed14744b50490ad…](https://github.com/riquito/tuc/blob/a095f7ce9bcdffb525d3be26ed14744b50490ad6/README.md)

</details>
