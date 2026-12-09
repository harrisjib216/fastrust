# py3langid_rs (language identification, Rust port of py3langid)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Language detection, tokenization, spelling and hyphenation](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟡 stale

> Pure-Rust port of py3langid that classifies text 21-34x faster than the Python package with the same model.

| | |
|---|---|
| **Beats** | py3langid (the Python/NumPy langid.py fork) classifying the same text with the same model |
| **Claimed result** | Ryzen 9 5950X: en 29.153 µs vs 610.884 µs (20.954x), zh 14.521 µs vs 454.454 µs (31.296x), jp 20.472 µs vs 695.421 µs (33.969x) |
| **Workload** | classify() on fixed 2-3 KB English, Chinese and Japanese texts |
| **Metric** | time per call (Criterion slope for Rust; mean of 10,000 perf_counter_ns timings for Python) |
| **Hardware** | AMD Ryzen 9 5950X |
| **OS** | Ubuntu 22.04 on WSL 2, Windows 11 23H2 |
| **Toolchain** | rustc 1.84.0 |
| **Measured** | 2025-02 |
| **Last commit** | 2025-03-16 |
| **Platforms** | Any Rust target |
| **Install** | cargo add py3langid_rs |
| **Links** | [repository](https://github.com/med1844/py3langid_rs) · [documentation](https://docs.rs/py3langid_rs) · [benchmark](https://github.com/med1844/py3langid_rs/blob/f577f5d1316c71b02b62a1a2ea1925a7b0d2a339/README.md) |

## Verdict

Classifying 2-3 KB English, Chinese and Japanese texts, the Rust port took 29.153, 14.521 and 20.472 µs against 610.884, 454.454 and 695.421 µs for py3langid, 21-34x faster, single-threaded on both sides with the same model weights. The Python figures include interpreter call overhead, which is part of what a Python user pays. Note that the Python 'Slope' column is actually its mean, because the bench script prints the mean in that column.

**Why tier A:** First-party, but both harnesses (benches/classify.rs with Criterion, benches/bench.py with 10,000 timed calls) and the inputs are in the repository, and the CPU, rustc version and OS are stated; the py3langid and Python versions are not.

## Use it when

- Language identification inside a Rust service where you want langid.py's model and labels

## Skip it when

- You need langid's rank output, server or training (not implemented)

## How it is fast

Runs langid's naive Bayes feature extraction and scoring in native code over the converted model (loaded from an embedded LZMA blob), avoiding per-call Python and NumPy overhead.

## What it costs

- Embedded model enlarges the binary unless the default feature is disabled

## Problems with the evidence

- Run under WSL 2
- py3langid and Python versions not stated
- Outputs not shown to match py3langid's exactly

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> AMD Ryzen 9 5950X, rustc 1.84.0 (9fc6b4312 2025-01-07), Ubuntu 22.04 in WSL 2.3.26.0, Windows 11 23H2.
>
> — [github.com/med1844/py3langid_rs/blob/f577f5d1316c71b02b62a1a2ea1925…](https://github.com/med1844/py3langid_rs/blob/f577f5d1316c71b02b62a1a2ea1925a7b0d2a339/README.md)

> |`py3langid_rs`|en|**29.153 µs**|29.158 µs|29.169 µs|213.92 ns|**20.954x**| |`py3langid`|en|610.884 µs|658.544 µs|610.884 µs|161.042 µs|1.0x| |`py3langid_rs`|zh|**14.521 µs**|14.476 µs|14.502 µs|56.782 ns|**31.296x**| |`py3langid`|zh|454.454 µs|489.616 µs|454.454 µs|75.018 µs|1.0x| |`py3langid_rs`|jp|**20.472 µs**|20.415 µs|20.464 µs|149.43 ns|**33.969x**| |`py3langid`|jp|695.421 µs|747.794 µs|695…
>
> — [github.com/med1844/py3langid_rs/blob/f577f5d1316c71b02b62a1a2ea1925…](https://github.com/med1844/py3langid_rs/blob/f577f5d1316c71b02b62a1a2ea1925a7b0d2a339/README.md)

> This implementation contains minimum functionalities. It lacks lang rank, server, training, etc.
>
> — [github.com/med1844/py3langid_rs/blob/f577f5d1316c71b02b62a1a2ea1925…](https://github.com/med1844/py3langid_rs/blob/f577f5d1316c71b02b62a1a2ea1925a7b0d2a339/README.md)

> f"|`py3langid`|{lang}|{results['mean (µs)']:.3f} µs|{results['median (µs)']:.3f} µs|{results['mean (µs)']:.3f} µs|{results['std_dev (µs)']:.3f} µs|"
>
> — [github.com/med1844/py3langid_rs/blob/f577f5d1316c71b02b62a1a2ea1925…](https://github.com/med1844/py3langid_rs/blob/f577f5d1316c71b02b62a1a2ea1925a7b0d2a339/benches/bench.py)

> def __init__(self, func: Callable[[], Any], iters=10000):
>
> — [github.com/med1844/py3langid_rs/blob/f577f5d1316c71b02b62a1a2ea1925…](https://github.com/med1844/py3langid_rs/blob/f577f5d1316c71b02b62a1a2ea1925a7b0d2a339/benches/bench.py)

> c.bench_function("en", |b| b.iter(|| li.classify(black_box(&en))));
>
> — [github.com/med1844/py3langid_rs/blob/f577f5d1316c71b02b62a1a2ea1925…](https://github.com/med1844/py3langid_rs/blob/f577f5d1316c71b02b62a1a2ea1925a7b0d2a339/benches/classify.rs)

</details>
