# pii-veil (PII and secrets redaction for LLM prompts)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Language detection, tokenization, spelling and hyphenation](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Rust PII and secrets redactor for LLM prompts; 166 µs per 1 KB prompt measured, but its 212x lead over Presidio rests on an estimated 35 ms.

| | |
|---|---|
| **Beats** | Microsoft Presidio (presidio-analyzer and presidio-anonymizer with spaCy en_core_web_sm), and AWS Comprehend PII |
| **Claimed result** | 1 KB prompt with 7 entities: 165.68 µs vs Presidio ~35 ms and AWS Comprehend ~140 ms; single entity 4.01 µs vs ~12 ms; 1 MB buffer 20.58 ms vs ~4,200 ms; headline '~212x faster' than Presidio and '~848x faster' than Comprehend. README table, tail latency: ~100 µs vs ~35,000 µs |
| **Workload** | Detect and replace emails, Luhn-valid card numbers, IBANs, national tax IDs, connection strings and API keys in prompt text, reversibly, and restore placeholders in streamed responses |
| **Metric** | latency per call (µs, ms) and throughput (MiB/s) |
| **Hardware** | x86_64 (model not stated) |
| **Toolchain** | criterion (10 samples, 3 s warm-up); rustc version not stated |
| **Measured** | 2026-11 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Native library, HTTP server, MCP server and WebAssembly; SDKs for several languages |
| **Install** | Build from the repository or run the container image |
| **Links** | [repository](https://github.com/glastor-core/pii-veil) · [benchmark](https://github.com/glastor-core/pii-veil/blob/98c2a12a2125ec7643dc57866398c3c59a4a2544/BENCHMARKS.md) |

## Verdict

pii-veil's own latency is measured with criterion (165.68 µs mean for a 1 KB prompt with seven entities), but the Presidio side of the '~212x' is a round estimate (~35 ms) with no published run behind it, and the repository's two tables disagree about Presidio's memory (~450 MB vs ~1,200 MB). The comparison also sets a pattern-and-checksum scanner against an NLP pipeline that additionally looks for names in free text. A faster result is plausible; the multiplier is not a measurement.

**Why tier D:** First-party. Only the Rust side has published measurements; competitor figures are approximations, the hardware is "standard x86_64", and the containerised k6 comparison is provided as a script without results.

## Use it when

- Redacting structured identifiers and secrets (cards, IBANs, keys, connection strings) from prompts in-process with sub-millisecond latency

## Skip it when

- You need to find unstructured PII such as personal names in free text, which needs an NER model like Presidio's
- You need a measured comparison before switching: run the provided Docker and k6 suite yourself

## How it is fast

A SIMD Aho-Corasick pass finds candidate patterns in one linear scan and cheap checksum validators (Luhn, Mod-97 and others) confirm them, with no NLP model loaded; Presidio runs a spaCy pipeline per request.

## What it costs

- Pattern- and checksum-based detection misses PII that has no fixed shape

## Problems with the evidence

- Presidio and Comprehend figures are approximate (~35 ms, ~140 ms) and no results from the bundled comparison harness are published
- README and BENCHMARKS.md disagree on Presidio's memory (~1,200 MB vs ~450 MB) and the README gives tail latency as ~100 µs against a 165 µs mean
- Different scopes: Presidio's pipeline also runs probabilistic name recognition

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-08</summary>

> All benchmarks were measured on standard x86_64 hardware using the official Rust [`criterion`](https://github.com/bheisler/criterion.rs) statistical harness (10 samples, 3s warm-up, L1/L2 cache preheated).
>
> — [github.com/glastor-core/pii-veil/blob/98c2a12a2125ec7643dc57866398c…](https://github.com/glastor-core/pii-veil/blob/98c2a12a2125ec7643dc57866398c3c59a4a2544/BENCHMARKS.md)

> | **Typical Prompt Latency (1 KB)** | **165 µs (0.165 ms)** | ~35 ms (35,000 µs) | ~140 ms (140,000 µs) | | **Single-Entity Scan Latency** | **4.01 µs (0.004 ms)** | ~12 ms (12,000 µs) | ~90 ms (network bound) | | **1 MB Throughput Buffer** | **20.5 ms (~46.3 MiB/s)** | ~4,200 ms (4.2 s) | Not supported in single call | | **Speedup vs Competitor** | **Baseline (1x)** | **~212x faster** | **~848x f…
>
> — [github.com/glastor-core/pii-veil/blob/98c2a12a2125ec7643dc57866398c…](https://github.com/glastor-core/pii-veil/blob/98c2a12a2125ec7643dc57866398c3c59a4a2544/BENCHMARKS.md)

> | **Memory Footprint** | **< 15 MB (Distroless)** | ~450 MB (spaCy model) | Cloud Service |
>
> — [github.com/glastor-core/pii-veil/blob/98c2a12a2125ec7643dc57866398c…](https://github.com/glastor-core/pii-veil/blob/98c2a12a2125ec7643dc57866398c3c59a4a2544/BENCHMARKS.md)

> - **Mean Latency**: `165.68 µs`
>
> — [github.com/glastor-core/pii-veil/blob/98c2a12a2125ec7643dc57866398c…](https://github.com/glastor-core/pii-veil/blob/98c2a12a2125ec7643dc57866398c3c59a4a2544/BENCHMARKS.md)

> - **Mean Time**: `20.58 ms`
>
> — [github.com/glastor-core/pii-veil/blob/98c2a12a2125ec7643dc57866398c…](https://github.com/glastor-core/pii-veil/blob/98c2a12a2125ec7643dc57866398c3c59a4a2544/BENCHMARKS.md)

> | **Microsoft Presidio (Python)** | ~35,000 µs (35 ms) | ~1,200 MB (spaCy) | ❌ High buffer latency | Local Python server | High Cloud Server Costs |
>
> — [github.com/glastor-core/pii-veil/blob/98c2a12a2125ec7643dc57866398c…](https://github.com/glastor-core/pii-veil/blob/98c2a12a2125ec7643dc57866398c3c59a4a2544/README.md)

> | **pii-veil (Rust / WASM)** | **~100 µs (0.1 ms)** | **< 15 MB** |
>
> — [github.com/glastor-core/pii-veil/blob/98c2a12a2125ec7643dc57866398c…](https://github.com/glastor-core/pii-veil/blob/98c2a12a2125ec7643dc57866398c3c59a4a2544/README.md)

> Microsoft Presidio executes a full spaCy NLP pipeline that also attempts probabilistic Named Entity Recognition (NER) on unstructured free-text names.
>
> — [github.com/glastor-core/pii-veil/blob/98c2a12a2125ec7643dc57866398c…](https://github.com/glastor-core/pii-veil/blob/98c2a12a2125ec7643dc57866398c3c59a4a2544/benchmarks/presidio-vs-veil/README.md)

> Typical Prompt Latency (1 KB, 7 entities) 165.68 µs (0.165 ms) ~35 ms ~140 ms
>
> — [dev.to/andres_003352671e0820b880/how-we-built-a-165-us-reversible-p…](https://dev.to/andres_003352671e0820b880/how-we-built-a-165-us-reversible-pii-anonymizer-for-llms-mcp-in-rust-212x-faster-than-presidio-25a0)

</details>
