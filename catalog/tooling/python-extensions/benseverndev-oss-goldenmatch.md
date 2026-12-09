# goldenmatch / goldenmatch-native (entity resolution with Rust scoring kernels)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (PyO3, Arrow) under a Python package` · `MIT` · 🟢 active

> Rust kernels that make goldenmatch's entity resolution several times faster than its Python path, though still slower than Splink on the project's own bake-off.

| | |
|---|---|
| **Beats** | goldenmatch's own pure-Python scoring path, and Splink (hand-configured, DuckDB backend) on the same runner |
| **Claimed result** | Native kernel vs Python fallback: 50k rows 72.9 s -> 4.1 s, 250k rows 519.7 s -> 17.6 s ('18-30x'); generally 1.7–3.7x. Versus Splink: goldenmatch 14.5s on historical_50k, 4.97x slower (60.83 s vs 3.22 s in June); synthetic_person 1.27x slower |
| **Workload** | Deduplicating person/PII records (historical_50k, febrl3, synthetic_person; 50k-250k rows) |
| **Metric** | end-to-end dedupe wall time (single run per engine in the bake-off) |
| **Hardware** | 16 cores / 64 GB Linux CI runner (bake-off); not stated for the 18-30x figures |
| **OS** | Linux |
| **Toolchain** | goldenmatch-native 0.2.3 (PyO3 abi3, arrow 60); bake-off at commits 970aab61 and 14f06a16 |
| **Measured** | 2026-08-06 |
| **Last commit** | 2026-12-09 |
| **Platforms** | abi3 wheels for macOS x86_64/arm64, Linux x86_64/aarch64, Windows amd64 (no musllinux) |
| **Install** | pip install goldenmatch |
| **Links** | [repository](https://github.com/benseverndev-oss/goldenmatch) · [documentation](https://pypi.org/project/goldenmatch-native/) · [benchmark](https://github.com/benseverndev-oss/goldenmatch/blob/91fcda5cf1dd6ceed89539a94436fa6f9a185caa/docs/benchmarks/2026-06-09-splink-bakeoff.md) |

## Verdict

The '18-30x faster' release note (250k rows 519.7 s -> 17.6 s) is a fix for a fallback: the native bucket kernel could not handle the person auto-config's scorers, so tens of thousands of tiny blocks were scored one at a time in Python while 12 threads queued on the GIL. The native package's own README puts the general Rust-vs-Python gain at 1.7-3.7x. Against the usual default for the job, Splink, goldenmatch is still slower: in the project's own bake-off (16-core runner) Splink was 3-19x faster in June and 1.27-4.97x faster after the August speedups, while goldenmatch had higher F1. In that run the native row 'matched gm_probabilistic exactly (accuracy and wall)'. No hardware is given for the 18-30x figure.

**Why tier C:** First-party. The Splink bake-off names the harness, commit, CI run and runner class (16c/64 GB) but its timings are single runs it calls directional; the native-vs-Python figures have no hardware or harness.

## Use it when

- You already use goldenmatch: keep the native wheel installed (GOLDENMATCH_NATIVE=1 to fail loudly if it is missing)
- You value its zero-config accuracy over raw speed

## Skip it when

- Speed is the main criterion: Splink was 1.3-5x faster in the project's own August bake-off

## How it is fast

Block scoring, fingerprints, pair generation and connected components run in Rust over Arrow buffers, one call per bucket instead of per tiny block, with rayon above a pair-count threshold.

## What it costs

- Pure-Python fallback is 'lossy' and much slower on platforms without a wheel (e.g. Alpine/musl)

## Problems with the evidence

- The 18-30x figure is against a pathological per-block Python fallback
- Bake-off timings are single runs, described by the project as directional

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> The native bucket kernel could handle neither, so every block (tens of thousands of 2- to 5-row blocks) was scored one at a time in Python while 12 threads queued on the GIL. The kernel now scores both itself, in one call per bucket. 50k rows: 72.9 s -> 4.1 s; 250k rows: 519.7 s -> 17.6 s.
>
> — [github.com/benseverndev-oss/goldenmatch/blob/91fcda5cf1dd6ceed89539…](https://github.com/benseverndev-oss/goldenmatch/blob/91fcda5cf1dd6ceed89539a94436fa6f9a185caa/packages/python/goldenmatch/CHANGELOG.md)

> - **Zero-config person dedupe is 18-30x faster.**
>
> — [github.com/benseverndev-oss/goldenmatch/blob/91fcda5cf1dd6ceed89539…](https://github.com/benseverndev-oss/goldenmatch/blob/91fcda5cf1dd6ceed89539a94436fa6f9a185caa/packages/python/goldenmatch/CHANGELOG.md)

> block-scorer (measured 1.7–3.7x faster at 1k–60k rows, identical clusters).
>
> — [github.com/benseverndev-oss/goldenmatch/blob/91fcda5cf1dd6ceed89539…](https://github.com/benseverndev-oss/goldenmatch/blob/91fcda5cf1dd6ceed89539a94436fa6f9a185caa/packages/rust/extensions/native/README.md)

> **Runner:** `large-new-64GB` (16c / 64 GB, Linux) — single Linux runner for fairness
>
> — [github.com/benseverndev-oss/goldenmatch/blob/91fcda5cf1dd6ceed89539…](https://github.com/benseverndev-oss/goldenmatch/blob/91fcda5cf1dd6ceed89539a94436fa6f9a185caa/docs/benchmarks/2026-06-09-splink-bakeoff.md)

> | gm_probabilistic | 0.812 | 0.747 | **0.778** | **0.844** | 60.83 | 1025.3 | 3289 | | splink | 0.966 | 0.623 | 0.757 | 0.789 | 3.22 | 1048.6 | 47552 |
>
> — [github.com/benseverndev-oss/goldenmatch/blob/91fcda5cf1dd6ceed89539…](https://github.com/benseverndev-oss/goldenmatch/blob/91fcda5cf1dd6ceed89539a94436fa6f9a185caa/docs/benchmarks/2026-06-09-splink-bakeoff.md)

> | historical_50k | 0.778 → **0.827** | 0.757 | +0.021 → **+0.070** | 60.8s → **14.5s** | ~19x → **4.97x** |
>
> — [github.com/benseverndev-oss/goldenmatch/blob/91fcda5cf1dd6ceed89539…](https://github.com/benseverndev-oss/goldenmatch/blob/91fcda5cf1dd6ceed89539a94436fa6f9a185caa/docs/benchmarks/2026-06-09-splink-bakeoff.md)

> | synthetic_person | 0.998 → **1.000** | 0.996 | +0.001 → **+0.004** | 4.6s → **2.0s** | ~3x → **1.27x** |
>
> — [github.com/benseverndev-oss/goldenmatch/blob/91fcda5cf1dd6ceed89539…](https://github.com/benseverndev-oss/goldenmatch/blob/91fcda5cf1dd6ceed89539a94436fa6f9a185caa/docs/benchmarks/2026-06-09-splink-bakeoff.md)

> native `gm_prob_native` row matched `gm_probabilistic` exactly (accuracy and wall),
>
> — [github.com/benseverndev-oss/goldenmatch/blob/91fcda5cf1dd6ceed89539…](https://github.com/benseverndev-oss/goldenmatch/blob/91fcda5cf1dd6ceed89539a94436fa6f9a185caa/docs/benchmarks/2026-06-09-splink-bakeoff.md)

> - Performance (wall / peak RSS / throughput) is SINGLE-RUN per engine and subject
>
> — [github.com/benseverndev-oss/goldenmatch/blob/91fcda5cf1dd6ceed89539…](https://github.com/benseverndev-oss/goldenmatch/blob/91fcda5cf1dd6ceed89539a94436fa6f9a185caa/docs/benchmarks/2026-06-09-splink-bakeoff.md)

> Re-ran the bake-off on current `main` (commit `14f06a16`, run `31105803648`, same
>
> — [github.com/benseverndev-oss/goldenmatch/blob/91fcda5cf1dd6ceed89539…](https://github.com/benseverndev-oss/goldenmatch/blob/91fcda5cf1dd6ceed89539a94436fa6f9a185caa/docs/benchmarks/2026-06-09-splink-bakeoff.md)

</details>
