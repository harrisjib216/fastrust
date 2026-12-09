# bump2version (Rust version bumper)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Rust rewrite of the bump2version CLI; about 90-200x faster than bump-my-version as a command, not the 10,000x or 1,000,000x of its launch posts.

| | |
|---|---|
| **Beats** | bump-my-version, the maintained Python successor of bump2version/bumpversion (CLI and library) |
| **Claimed result** | README, hyperfine CLI vs CLI: bump 5.6 ms (patch), 3.9 ms (minor), 2.5 ms (major) vs bump-my-version 482.3 ms, '~90-200× faster'; library level parse + bump + serialize ~13 µs vs ~79 µs (~6×), config parse ~12 µs vs ~4 800 µs. First post: in-process bump ~57 µs vs bump-my-version library ~79 µs and its CLI ~585 ms, headline '~10,000× faster than the bump-my-version CLI'; pure Python ~3.6 µs. Second post: ~0.4 µs vs ~585 ms CLI, '~1,250,000×' rounded to 1,000,000x |
| **Workload** | Bump a semantic version (parse, bump patch/minor/major, serialize), optionally rewriting version strings in files, either as a full command-line run or as an in-process library call |
| **Metric** | wall time per invocation (ms, µs) |
| **Hardware** | x86-64 |
| **OS** | Linux |
| **Toolchain** | Release build with target-cpu=native (README); LTO=fat, opt-level=3 for cargo bench; rustc version not stated |
| **Measured** | 2026-11 |
| **Last commit** | 2026-11-14 |
| **Platforms** | Any Rust target; Python (bump-rs) and Node.js bindings; no_std core |
| **Install** | cargo install bump2version (pip install bump-rs for the Python binding) |
| **Links** | [repository](https://github.com/wiseaidev/bump2version) · [documentation](https://docs.rs/bump2version) · [benchmark](https://github.com/wiseaidev/bump2version/blob/467b110f09cfeb0a1653b7c45703ebc70a8044e0/README.md) |

## Verdict

The blog headlines (10,000x, then 1,000,000x) compare an in-process Rust call against a whole Python CLI subprocess, and the first post's own table shows a plain Python re.compile + int() beating the Rust binding (3.6 µs vs 57 µs). The like-for-like numbers are in the README: CLI against CLI with hyperfine, 2.5-5.6 ms against 482 ms, about 90-200x, which is mostly Python start-up; library against library it is about 6x.

**Why tier C:** First-party. A hyperfine script and cargo benches are in the repository and the build flags are given, but the CPU and rustc version are not, runs are few (five), and the blog and README disagree by orders of magnitude on the same operations.

## Use it when

- Release scripts and CI jobs that call the version bumper as a command many times
- Projects that want version bumping without a Python environment

## Skip it when

- Python code that already has a warm interpreter: plain re and int were faster than the PyO3 binding for a single bump

## How it is fast

A compiled binary avoids Python interpreter start-up and imports, which dominate a version bump; the rewrite also caches compiled regexes, uses memchr for scanning and gix for in-process git commits and tags instead of spawning git.

## What it costs

- A reimplementation of bumpversion's configuration format; edge cases of the Python tool may differ

## Problems with the evidence

- The 10,000x and 1,000,000x figures compare a library call with a CLI subprocess, as the second post admits
- Blog and README disagree: parse + bump + serialize is ~0.4 µs in the second post and ~13 µs in the README; replacing in 100k lines is ~0.9 ms vs ~140 ms
- CLI timings are means of five runs on an unnamed CPU

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-08</summary>

> Measured with `hyperfine --runs 5 --warmup 2 -N` on x86-64 Linux (target-cpu=native release build):
>
> — [github.com/wiseaidev/bump2version/blob/467b110f09cfeb0a1653b7c45703…](https://github.com/wiseaidev/bump2version/blob/467b110f09cfeb0a1653b7c45703ebc70a8044e0/README.md)

> | patch bump | **`bump` (Rust)**          | **5.6 ms** | 2.6 ms   | 10.5 ms  | | minor bump | **`bump` (Rust)**          | **3.9 ms** | 2.8 ms   | 6.2 ms   | | major bump | **`bump` (Rust)**          | **2.5 ms** | 1.9 ms   | 3.2 ms   | | any bump   | `bump-my-version` (Python) | 482.3 ms   | 473.8 ms | 488.0 ms |
>
> — [github.com/wiseaidev/bump2version/blob/467b110f09cfeb0a1653b7c45703…](https://github.com/wiseaidev/bump2version/blob/467b110f09cfeb0a1653b7c45703ebc70a8044e0/README.md)

> **CLI speedup: ~90-200× faster** depending on scenario (major bump is fastest: ~193×).
>
> — [github.com/wiseaidev/bump2version/blob/467b110f09cfeb0a1653b7c45703…](https://github.com/wiseaidev/bump2version/blob/467b110f09cfeb0a1653b7c45703ebc70a8044e0/README.md)

> | parse + bump + serialize       | ~13 µs                | ~79 µs                     | ~6×       | | Config parse (minimal)         | ~12 µs                | ~4 800 µs                  | ~400×     |
>
> — [github.com/wiseaidev/bump2version/blob/467b110f09cfeb0a1653b7c45703…](https://github.com/wiseaidev/bump2version/blob/467b110f09cfeb0a1653b7c45703ebc70a8044e0/README.md)

> | `file_replace/100 000 lines`   | ~140 ms |
>
> — [github.com/wiseaidev/bump2version/blob/467b110f09cfeb0a1653b7c45703…](https://github.com/wiseaidev/bump2version/blob/467b110f09cfeb0a1653b7c45703ebc70a8044e0/README.md)

> bump-rs (Rust, Arc<Regex> cache) ~57 µs ~54 µs ~53 µs bump-my-version (Python library) ~79 µs ~95 µs ~72 µs Pure Python ( re.compile + int() ) ~3.6 µs ~2.2 µs ~2.2 µs bump-my-version CLI (subprocess) ~585 ms ~585 ms ~585 ms The headline result: bump-rs is ~10,000× faster than the bump-my-version CLI.
>
> — [dev.to/wiseai/i-built-a-version-bump-tool-in-rust-that-is-10000x-fa…](https://dev.to/wiseai/i-built-a-version-bump-tool-in-rust-that-is-10000x-faster-than-its-python-counterparts-i6b)

> the 1,000,000× number compares the full bump-my-version CLI round-trip (importing Python, loading dependencies, spawning a subprocess) against our in-process library call with a warm cache and a SmallVec .
>
> — [dev.to/wiseai/i-optimized-my-bump-version-tool-and-made-it-1000000x…](https://dev.to/wiseai/i-optimized-my-bump-version-tool-and-made-it-1000000x-faster-than-its-python-counterparts-2i83)

> Parse + bump + serialize ~57 µs ~0.4 µs ~79 µs ~585 ms File search/replace (1k lines) ~65 µs ~11 µs ~1.7 µs ~590 ms File search/replace (100k lines) ~4.2 ms ~0.9 ms N/A ~600 ms
>
> — [dev.to/wiseai/i-optimized-my-bump-version-tool-and-made-it-1000000x…](https://dev.to/wiseai/i-optimized-my-bump-version-tool-and-made-it-1000000x-faster-than-its-python-counterparts-2i83)

> ((500 x 1000) ÷ 0.4) = ~1,250,000× faster for a version parse-bump-serialize. We round down to 1,000,000x for humility.
>
> — [dev.to/wiseai/i-optimized-my-bump-version-tool-and-made-it-1000000x…](https://dev.to/wiseai/i-optimized-my-bump-version-tool-and-made-it-1000000x-faster-than-its-python-counterparts-2i83)

</details>
