# promptfirewall (regex and TF-IDF PII and prompt-injection scanner in Rust; promptfirewall-rs on npm, PyO3 bindings)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Security scanning and forensics](README.md)</sub>

**Tier D** (directional only) · ❌ Doesn't hold up · Open source · `Rust (regex, serde) with PyO3 and napi-rs bindings` · `MIT OR Apache-2.0` · 🟢 active

> A regex-and-TF-IDF prompt scanner whose 15,000-25,000x speedups over Presidio and LLM Guard rest on unmeasured, rounded competitor latencies and a different class of detector.

| | |
|---|---|
| **Beats** | Microsoft Presidio (spaCy NER based PII detection), LLM Guard and jailguard (ML prompt-injection classifiers) |
| **Claimed result** | README: promptfirewall 12 us vs jailguard 14 ms, LLM Guard ~300 ms, Presidio ~180 ms (also ~200ms in the feature table); '1,000x faster than jailguard, 15,000x faster than Presidio, and 25,000x faster than LLM Guard'. Own scans: full scan 200 bytes 11.9 us; PII scan 10 KB 58.8 us. |
| **Workload** | One PII plus prompt-injection scan of a short prompt (about 200 bytes). |
| **Metric** | latency per scan |
| **Hardware** | Apple M-series (model not stated) |
| **OS** | macOS |
| **Toolchain** | Rust 1.86, release mode |
| **Last commit** | 2026-09-28 |
| **Platforms** | Rust crate, Python, Node.js, GitHub Action |
| **Install** | npm install promptfirewall-rs (or the Rust crate / Python package) |
| **Links** | [repository](https://github.com/timurrakhmatullin86/promptfirewall) · [benchmark](https://github.com/timurrakhmatullin86/promptfirewall/blob/6eaed2036cc84554259e395ba80fc2291c455af1/README.md) |

## Verdict

The 15,000x and 25,000x figures divide the tool's own 12 µs Criterion timing by rounded latencies for Presidio and LLM Guard that the repository neither measures nor sources: Presidio is '~180 ms' in one table and '~200ms' in the next, and there is no harness that runs any competitor. The comparison is also not like-for-like: promptfirewall matches about 35 regex patterns plus a small TF-IDF model, while Presidio and LLM Guard run NER or transformer models with different coverage and accuracy, and no detection-quality comparison is published.

**Why tier D:** Own timings are first-party Criterion runs on an unspecified 'Apple M-series' with Rust 1.86; competitor latencies are approximate, unsourced and inconsistent between tables.

## Use it when

- You want a cheap first-pass filter for structured PII (cards, SSNs, IBANs, keys) and known injection phrasings

## Skip it when

- You need named-entity PII (names, addresses) or ML-grade injection detection that Presidio or LLM Guard provide
- You need a measured speed comparison: none is published

## How it is fast

It does far less work: compiled regexes with checksum validation for structured PII and a small TF-IDF classifier for injections, instead of running NER or transformer models.

## What it costs

- Pattern-based detection misses novel phrasings and unstructured PII

## Problems with the evidence

- Competitor latencies are approximate and not measured in the repository
- No accuracy or recall comparison against the tools it claims to beat

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> | **promptfirewall** | **12 us** | Heuristic + TF-IDF | Rust | **Active** | | jailguard | 14 ms | ML | Python | Active | | LLM Guard | ~300 ms | Python ML | Python | Active | | Presidio | ~180 ms | Python NLP | Python | Active |
>
> — [github.com/timurrakhmatullin86/promptfirewall/blob/6eaed2036cc84554…](https://github.com/timurrakhmatullin86/promptfirewall/blob/6eaed2036cc84554259e395ba80fc2291c455af1/README.md)

> > promptfirewall is **1,000x** faster than jailguard, **15,000x** faster than Presidio, and **25,000x** faster than LLM Guard.
>
> — [github.com/timurrakhmatullin86/promptfirewall/blob/6eaed2036cc84554…](https://github.com/timurrakhmatullin86/promptfirewall/blob/6eaed2036cc84554259e395ba80fc2291c455af1/README.md)

> | Latency (measured) | **12 us** | ~200ms | ~300ms | ~100ms+network |
>
> — [github.com/timurrakhmatullin86/promptfirewall/blob/6eaed2036cc84554…](https://github.com/timurrakhmatullin86/promptfirewall/blob/6eaed2036cc84554259e395ba80fc2291c455af1/README.md)

> > Run `cargo bench` to reproduce. Measured on Apple M-series, Rust 1.86, release mode.
>
> — [github.com/timurrakhmatullin86/promptfirewall/blob/6eaed2036cc84554…](https://github.com/timurrakhmatullin86/promptfirewall/blob/6eaed2036cc84554259e395ba80fc2291c455af1/README.md)

> | PII scan (PII buried in text) | 10 KB | **58.8 us** |
>
> — [github.com/timurrakhmatullin86/promptfirewall/blob/6eaed2036cc84554…](https://github.com/timurrakhmatullin86/promptfirewall/blob/6eaed2036cc84554259e395ba80fc2291c455af1/README.md)

> | Full scan (PII + injection) | 200 bytes | **11.9 us** |
>
> — [github.com/timurrakhmatullin86/promptfirewall/blob/6eaed2036cc84554…](https://github.com/timurrakhmatullin86/promptfirewall/blob/6eaed2036cc84554259e395ba80fc2291c455af1/README.md)

> | Heuristic | 35+ regex patterns for known attacks |
>
> — [github.com/timurrakhmatullin86/promptfirewall/blob/6eaed2036cc84554…](https://github.com/timurrakhmatullin86/promptfirewall/blob/6eaed2036cc84554259e395ba80fc2291c455af1/README.md)

</details>
