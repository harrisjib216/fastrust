# uccharan (Rust text-to-phoneme front end replacing espeak-ng's, PyPI: uccharan)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Language detection, tokenization, spelling and hyphenation](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (C API, Python bindings, WASM)` · `Apache-2.0` · 🟢 active

> A Rust replacement for espeak-ng's text-to-phoneme step, about 5x faster on English with phoneme error rates near 1%.

| | |
|---|---|
| **Beats** | espeak-ng 1.52.0 text-to-phoneme through its library API |
| **Claimed result** | en-US p50 11.8 µs vs 62.1 µs; 580 k vs 114 k words/s one thread; init 0.65 ms vs 4.0 ms (5.3× / 5.1× / 6.2×); Hindi 2.8×; other languages 1.1× to 37× |
| **Workload** | Phonemize 3,000 held-out sentences, one call per sentence, compatible mode |
| **Metric** | µs per sentence (p50), words/s |
| **Hardware** | Shared 4-vCPU Linux machine (Intel Xeon 2.1 GHz, as named in other speed sections) |
| **OS** | Linux |
| **Toolchain** | cargo build --release; Python 3.12.3 ctypes; espeak-ng 1.52.0 |
| **Measured** | 2026-11-13 |
| **Last commit** | 2026-11-29 |
| **Platforms** | Linux, macOS, Windows; Python 3.9+ |
| **Install** | pip install uccharan |
| **Links** | [repository](https://github.com/cb-sigma/uccharan) · [documentation](https://pypi.org/project/uccharan/) · [benchmark](https://github.com/cb-sigma/uccharan/blob/115092916e32e6c039ed80592dc710311d0654f0/docs/evaluation.md) |

## Verdict

The README's English figures match docs/evaluation.md and the committed tools/bench/results/compare.json: en-US 11.8 µs vs 62.1 µs per sentence at p50, 580 k vs 114 k words/s on one thread, and init plus first sentence 0.65 ms vs 4.0 ms, a 5.3× / 5.1× / 6.2× speed-up. Hindi is 2.8×. Both libraries are called through ctypes on the same 3,000 held-out sentences, producing the same kind of IPA string. Each round runs in a fresh process with the engines alternating, and the best of 11 rounds is kept. That design deliberately avoids flattering uccharan's per-thread word cache with repeated text, but the cache is warmed on 1,000 development sentences, so first sentences in a fresh process are slower. Across 0.2.0 builds the en-US p50 ratio ranged from 4.65× to 5.28×. The machine is a shared, busy 4-vCPU container, and a load control is recorded. The parallel rows compare native threads in uccharan with separate espeak-ng processes, which the authors note is the reference's best option. They also report what uccharan loses: larger library code and English data than espeak-ng.

**Why tier A:** First-party, with a public harness, committed JSON, reference version and stated machine; the load on the shared VM adds noise.

## Use it when

- You feed Piper, Kokoro or similar TTS voices and want espeak-ng-compatible phonemes faster

## Skip it when

- Binary or data size matters more than speed (espeak-ng is smaller)

## How it is fast

Uses compiled letter rules, word tables and a small per-thread cache of recent words inside one native library, instead of espeak-ng's rule interpreter and global voice state.

## What it costs

- Larger library and English data than espeak-ng
- Not identical to espeak-ng output (about 1% phoneme error rate on English)

## Problems with the evidence

- Shared busy VM
- Word cache warmed before timing
- Ratios vary by about ±10% between runs

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-09</summary>

> | English (US, British) | 1.16 %, 1.39 % (3,000 sentences) | 5.3×, 5.2× |
>
> — [github.com/cb-sigma/uccharan/blob/115092916e32e6c039ed80592dc710311…](https://github.com/cb-sigma/uccharan/blob/115092916e32e6c039ed80592dc710311d0654f0/README.md)

> | Hindi | 0.09 % (3,000 sentences) | 2.8× |
>
> — [github.com/cb-sigma/uccharan/blob/115092916e32e6c039ed80592dc710311…](https://github.com/cb-sigma/uccharan/blob/115092916e32e6c039ed80592dc710311d0654f0/README.md)

> | 21 other South Asian languages | 0.20 % (Konkani) to 7.21 % (Assamese); 12 of them under 1 % | 1.9× to 37× |
>
> — [github.com/cb-sigma/uccharan/blob/115092916e32e6c039ed80592dc710311…](https://github.com/cb-sigma/uccharan/blob/115092916e32e6c039ed80592dc710311d0654f0/README.md)

> | Ukrainian | 5.14 % (2,000 sentences; mostly the voice's own stresses) | 1.1× |
>
> — [github.com/cb-sigma/uccharan/blob/115092916e32e6c039ed80592dc710311…](https://github.com/cb-sigma/uccharan/blob/115092916e32e6c039ed80592dc710311d0654f0/README.md)

> | Latency per sentence, p50 | **11.8 µs** | 62.1 µs | **11.0 µs** | 57.2 µs | **5.5 µs** | 15.7 µs |
>
> — [github.com/cb-sigma/uccharan/blob/115092916e32e6c039ed80592dc710311…](https://github.com/cb-sigma/uccharan/blob/115092916e32e6c039ed80592dc710311d0654f0/docs/evaluation.md)

> | Words/s, one thread | **580 k** | 114 k | **610 k** | 125 k | **965 k** | 347 k |
>
> — [github.com/cb-sigma/uccharan/blob/115092916e32e6c039ed80592dc710311…](https://github.com/cb-sigma/uccharan/blob/115092916e32e6c039ed80592dc710311d0654f0/docs/evaluation.md)

> | Init + first sentence | **0.65 ms** | 4.0 ms | **0.69 ms** | 3.9 ms | **0.65 ms** | 3.8 ms |
>
> — [github.com/cb-sigma/uccharan/blob/115092916e32e6c039ed80592dc710311…](https://github.com/cb-sigma/uccharan/blob/115092916e32e6c039ed80592dc710311d0654f0/docs/evaluation.md)

> | Speed-up p50 / one thread / start-up | **5.3× / 5.1× / 6.2×** | | **5.2× / 4.9× / 5.6×** | | **2.8× / 2.8× / 5.8×** | |
>
> — [github.com/cb-sigma/uccharan/blob/115092916e32e6c039ed80592dc710311…](https://github.com/cb-sigma/uccharan/blob/115092916e32e6c039ed80592dc710311d0654f0/docs/evaluation.md)

> The cache of recent words is part of these numbers
>
> — [github.com/cb-sigma/uccharan/blob/115092916e32e6c039ed80592dc710311…](https://github.com/cb-sigma/uccharan/blob/115092916e32e6c039ed80592dc710311d0654f0/docs/evaluation.md)

> en-US p50 ratios of 4.65×, 5.22× and 5.28× were seen on 0.2.0 builds
>
> — [github.com/cb-sigma/uccharan/blob/115092916e32e6c039ed80592dc710311…](https://github.com/cb-sigma/uccharan/blob/115092916e32e6c039ed80592dc710311d0654f0/docs/evaluation.md)

> The reference is espeak-ng **1.52.0**, called through its library API
>
> — [github.com/cb-sigma/uccharan/blob/115092916e32e6c039ed80592dc710311…](https://github.com/cb-sigma/uccharan/blob/115092916e32e6c039ed80592dc710311d0654f0/docs/evaluation.md)

> Intel Xeon 2.1 GHz, under load from other builds
>
> — [github.com/cb-sigma/uccharan/blob/115092916e32e6c039ed80592dc710311…](https://github.com/cb-sigma/uccharan/blob/115092916e32e6c039ed80592dc710311d0654f0/docs/evaluation.md)

> "latency_us_p50": 62.11800064193085
>
> — [github.com/cb-sigma/uccharan/blob/115092916e32e6c039ed80592dc710311…](https://github.com/cb-sigma/uccharan/blob/115092916e32e6c039ed80592dc710311d0654f0/tools/bench/results/compare.json)

</details>
