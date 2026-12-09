# soft-canonicalize (canonicalize paths that may not exist yet)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Files and directories](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Canonicalizes not-yet-existing paths; '3x faster' is against Python's pathlib under WSL, not against any Rust path routine.

| | |
|---|---|
| **Beats** | Python's pathlib.Path.resolve(strict=False); std::fs::canonicalize, the Rust default, fails on paths that do not exist and is not compared |
| **Claimed result** | Linux (WSL): median 379119 paths/s vs 125762 for pathlib (3.02x); Windows: 13840 vs 7315 paths/s (1.89x) |
| **Workload** | A mixed set of existing and non-existing paths, with dot-dot components and symlinks, canonicalized repeatedly; five runs, median reported. |
| **Metric** | throughput (paths per second) |
| **OS** | Linux (WSL) and Windows |
| **Toolchain** | Python 3.13 baseline on Linux |
| **Measured** | 2025-10-11 |
| **Last commit** | 2026-04-19 |
| **Platforms** | Linux, macOS, Windows |
| **Install** | cargo add soft-canonicalize |
| **Links** | [repository](https://github.com/DK26/soft-canonicalize-rs) · [documentation](https://docs.rs/soft-canonicalize) · [benchmark](https://github.com/DK26/soft-canonicalize-rs/blob/c5ea1ba3b93f9662eb6b1f3e37789c08d713c0a5/benches/README.md) |

## Verdict

The README's 'Linux ~3.0x (379,119 paths/s) faster than Python's pathlib' is the median of five cargo bench runs under WSL against a Python 3.13 pathlib.Path.resolve(strict=False) loop (125,762 paths/s); on Windows the median was 13,840 vs 7,315 paths/s (~1.89x). The only baseline is an interpreted Python library: nothing compares it with std::fs::canonicalize on existing paths or with other Rust crates, and the Rust runs alone ranged from 231,618 to 473,091 paths/s, a 2x spread, so the ratio is loose. The numbers were taken in October 2025 on an earlier release with no CPU stated.

**Why tier C:** First-party; the protocol and Python harness are public and the OS and Python version are given, but not the hardware, and run-to-run variance is large.

## Use it when

- You need std::fs::canonicalize semantics for paths that may not exist yet (output files, sandbox checks)

## Skip it when

- All paths exist: std::fs::canonicalize (or dunce on Windows) does the job

## How it is fast

Calls std::fs::canonicalize on the longest existing prefix and resolves the remaining components lexically in one pass, with symlink-cycle detection, instead of going through Python's object-heavy pathlib.

## Problems with the evidence

- Baseline is Python, not a Rust implementation
- Rust results varied about 2x between runs; no hardware stated

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> Mixed workload median performance: Windows ~1.8x (13,840 paths/s), Linux ~3.0x (379,119 paths/s) faster than Python's pathlib
>
> — [github.com/DK26/soft-canonicalize-rs/blob/c5ea1ba3b93f9662eb6b1f3e3…](https://github.com/DK26/soft-canonicalize-rs/blob/c5ea1ba3b93f9662eb6b1f3e37789c08d713c0a5/README.md)

> Rust mixed-workload runs (performance_comparison): 234778, 450725, 379119, 473091, 231618 — median **379119** paths/s
>
> — [github.com/DK26/soft-canonicalize-rs/blob/c5ea1ba3b93f9662eb6b1f3e3…](https://github.com/DK26/soft-canonicalize-rs/blob/c5ea1ba3b93f9662eb6b1f3e37789c08d713c0a5/benches/README.md)

> Python baselines observed during runs: 75858, 83702, 125762, 143118, 146680 — median **125762** paths/s
>
> — [github.com/DK26/soft-canonicalize-rs/blob/c5ea1ba3b93f9662eb6b1f3e3…](https://github.com/DK26/soft-canonicalize-rs/blob/c5ea1ba3b93f9662eb6b1f3e37789c08d713c0a5/benches/README.md)

> Median speedup vs Python: ~**3.02x**
>
> — [github.com/DK26/soft-canonicalize-rs/blob/c5ea1ba3b93f9662eb6b1f3e3…](https://github.com/DK26/soft-canonicalize-rs/blob/c5ea1ba3b93f9662eb6b1f3e37789c08d713c0a5/benches/README.md)

> - Median: 13,840 paths/s vs Python 7,315 paths/s - Speedup: 1.89x
>
> — [github.com/DK26/soft-canonicalize-rs/blob/c5ea1ba3b93f9662eb6b1f3e3…](https://github.com/DK26/soft-canonicalize-rs/blob/c5ea1ba3b93f9662eb6b1f3e37789c08d713c0a5/benches/README.md)

> Benchmarks here compare `soft_canonicalize` with Python’s `pathlib.Path.resolve(strict=False)` on a mixed workload similar to real usage.
>
> — [github.com/DK26/soft-canonicalize-rs/blob/c5ea1ba3b93f9662eb6b1f3e3…](https://github.com/DK26/soft-canonicalize-rs/blob/c5ea1ba3b93f9662eb6b1f3e37789c08d713c0a5/benches/README.md)

> - **Linux (5 runs, WSL, October 11)**
>
> — [github.com/DK26/soft-canonicalize-rs/blob/c5ea1ba3b93f9662eb6b1f3e3…](https://github.com/DK26/soft-canonicalize-rs/blob/c5ea1ba3b93f9662eb6b1f3e37789c08d713c0a5/benches/README.md)

</details>
