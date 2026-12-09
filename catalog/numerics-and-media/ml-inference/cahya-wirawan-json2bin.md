# json2bin (JSONL to RWKV binidx converter, against Python json2binidx)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [ML inference and tokenizers](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟡 stale

> Multithreaded JSONL-to-binidx converter for RWKV training data: 70x the Python tool, but with 7 threads against one worker.

| | |
|---|---|
| **Beats** | json2binidx_tool, the Python preprocess_data.py script (trimmed from GPT-NeoX) used to build RWKV training data |
| **Claimed result** | 19GB Wikipedia: 52.64s or 360.86MB/s with 7 threads vs Python 1:01:45 or 5.13MB/s (70 times faster) |
| **Workload** | Tokenizing and converting the 19 GB 20231101.en English Wikipedia JSONL dump into RWKV binidx files |
| **Metric** | wall time and MB/s for one conversion |
| **Hardware** | Apple M2 |
| **OS** | macOS |
| **Last commit** | 2026-01-23 |
| **Platforms** | Any platform with Rust |
| **Install** | cargo install json2bin |
| **Links** | [repository](https://github.com/cahya-wirawan/json2bin) · [documentation](https://docs.rs/crate/json2bin) · [benchmark](https://github.com/cahya-wirawan/json2bin/blob/8cd6d5be377859697800d5fa1aadc19b813cd49b/README.md) |

## Verdict

Converting a 19 GB English Wikipedia JSONL dump on an M2 took 52.64s (360.86MB/s) against 1:01:45 (5.13MB/s) for the Python tool, the README's '70 times faster'. json2bin ran with 7 threads, while preprocess_data.py defaults to a single worker process and its documented command lines do not raise it; the README does not say how many workers the Python run had. Spread over 7 threads the per-core advantage is roughly 10x (derived from page data), which is about what a compiled tokenizer against a pure-Python RWKV trie gives. One run, no versions.

**Why tier C:** First-party, single run; dataset and machine named but no harness, no worker setting for the baseline and no tool versions.

## Use it when

- Preparing large RWKV pretraining corpora in binidx format

## Skip it when

- Datasets for other tokenizers or GPT-NeoX setups the Python tool already covers

## How it is fast

Tokenizes documents with the Rust rwkv-tokenizer across a thread pool and writes the binidx files directly, instead of a Python trie tokenizer in one process.

## What it costs

- RWKV World vocabulary only

## Problems with the evidence

- 7 threads vs a single-process Python baseline (worker count not stated)
- One run on one machine

## Evidence

<details>
<summary>3 quotes from the sources, checked 2026-12-09</summary>

> We converted a 19GB English Wikipedia (20231101.en) in jsonl format to binidx format in M2 Apple machine.  The Rust json2bin run with 7 threads, and it was 70 times faster than the Python json2binidx: - The Python [json2binidx](https://github.com/Abel2076/json2binidx_tool): 1:01:45 or 5.13MB/s - This Rust json2bin: 52.64s or 360.86MB/s
>
> — [github.com/cahya-wirawan/json2bin/blob/8cd6d5be377859697800d5fa1aad…](https://github.com/cahya-wirawan/json2bin/blob/8cd6d5be377859697800d5fa1aadc19b813cd49b/README.md)

> "--workers", type=int, default=1, help="Number of worker processes to launch"
>
> — [github.com/Abel2076/json2binidx_tool/blob/9051dad73f9ef84c45cfe8bb0…](https://github.com/Abel2076/json2binidx_tool/blob/9051dad73f9ef84c45cfe8bb0736f2edfe228619/tools/preprocess_data.py)

> -t, --thread <THREAD>          Number of threads [default: 8]
>
> — [github.com/cahya-wirawan/json2bin/blob/8cd6d5be377859697800d5fa1aad…](https://github.com/cahya-wirawan/json2bin/blob/8cd6d5be377859697800d5fa1aadc19b813cd49b/README.md)

</details>
