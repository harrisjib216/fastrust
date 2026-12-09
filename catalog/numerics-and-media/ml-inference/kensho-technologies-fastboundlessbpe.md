# fastboundlessbpe (BoundlessBPE and SuperBPE tokenizer training and inference)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [ML inference and tokenizers](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust core with PyO3 Python bindings, plus an equivalent pure-Python implementation` · `Apache-2.0` · 🟢 active

> Rust trainer and tokenizer for BoundlessBPE/SuperBPE superword tokenization; trains on 1 GB in about 10 minutes instead of the original's 4.7 CPU days, though Rust itself contributes only about 3-4x.

| | |
|---|---|
| **Beats** | The original BoundlessBPE research implementation (Python, reported at 4.7 CPU days for 1 GB) and the authors' own pure-Python reference implementation of the same algorithm |
| **Claimed result** | Training on 1 GB: 603 s (BoundlessBPE) and 593 s (SuperBPE) vs 4.7 CPU days for the original BoundlessBPE, a more than 600-fold increase. Rust over the same algorithm in Python: about 3.4x overall at 1M documents; at 1M documents BPE 1,815 vs 930 s, BoundlessBPE second pass 9,868 vs 2,510 s (3.9x); inference 2.6x with the vocabulary shortcut, 4.1x without |
| **Workload** | Training BPE, BoundlessBPE and SuperBPE tokenizers with a 131,072 vocabulary on MiniPile (10k to 1M documents, about 6 GB at 1M) and tokenizing MiniPile documents, single-threaded. |
| **Metric** | time |
| **Measured** | 2026-08 |
| **Last commit** | 2026-07-02 |
| **Platforms** | Anywhere Rust and Python build; exports to Hugging Face and tiktoken byte-level BPE formats |
| **Install** | pip install -e . from a clone (maturin build; not published to PyPI or crates.io) |
| **Links** | [repository](https://github.com/kensho-technologies/fastboundlessbpe) · [documentation](https://github.com/kensho-technologies/fastboundlessbpe#readme) · [benchmark](https://arxiv.org/html/2604.05192v2) |

## Verdict

The 600-fold figure is real but is almost entirely algorithmic: aggregating supermerge candidates by frequency and splitting BoundlessBPE into two phases cut training on 1 GB from the original's reported 4.7 CPU days to 603 seconds. The paper itself says the Rust port contributes only about 3.4x at 1M documents over the same algorithm in Python (2.0x for the BPE phase, 3.9x for the BoundlessBPE second pass), and 2.6-4.1x for inference. The 4.7-day figure was reported by the original authors on their own hardware, and even the fast version stays about 10x slower than Hugging Face's ordinary BPE trainer (59 s), which solves a simpler problem.

**Why tier C:** First-party; code and a Rust-vs-Python comparison script are public, but no CPU or toolchain is stated and the headline baseline is a time reported in a different paper.

## Use it when

- You want to train BoundlessBPE or SuperBPE vocabularies on gigabytes of text
- You need a fast inference path for a superword tokenizer and can build from source

## Skip it when

- You only need ordinary BPE: Hugging Face tokenizers trains it faster
- You need multi-threaded training: the implementations are single-threaded

## How it is fast

Supermerge candidates (runs of consecutive pretokens) are aggregated by frequency like ordinary pretokens instead of keeping every document in memory, and BoundlessBPE is split into an ordinary BPE phase and a supermerge phase; the merge loop is then ported to Rust, where procedural count updates gain 7-10x over Python while regex pre-tokenization gains under 2x.

## What it costs

- Not on PyPI or crates.io; requires a Rust toolchain and maturin
- The superword algorithms themselves cost more than plain BPE

## Problems with the evidence

- First-party benchmark with no hardware stated
- The 600-fold baseline is the original paper's reported 4.7 CPU days, not a run on the same machine (the original code was re-run only up to 50k documents and extrapolated beyond)
- Most of the gain is algorithmic and would carry over to a Python implementation of the new algorithm

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> These changes enable a much faster implementation, allowing training on the same 1GB of data in 603 and 593 seconds for BoundlessBPE and SuperBPE, respectively, a more than 600-fold increase in speed.
>
> — [arxiv.org/html/2604.05192v2](https://arxiv.org/html/2604.05192v2)

> BoundlessBPE reported taking 4.7 CPU days to train on only 1GB of data (a fraction of a typical training corpus), compared to 59s for the Hugging Face BPE implementation
>
> — [arxiv.org/html/2604.05192v2](https://arxiv.org/html/2604.05192v2)

> The overall speedup from Python to Rust is only about 3.4 × \times at 1M documents, so the great majority of the more than 600-fold improvement comes from the aggregation procedure and two-phase decoupling, not the implementation language.
>
> — [arxiv.org/html/2604.05192v2](https://arxiv.org/html/2604.05192v2)

> 1m 1,151 706 1.6 × \times 636 207 3.1 × \times 1,815 930 2.0 × \times boundlessbpe second pass
>
> — [arxiv.org/html/2604.05192v2](https://arxiv.org/html/2604.05192v2)

> 1m 2,591 844 3.1 × \times 6,253 944 6.6 × \times 9,868 2,510 3.9 × \times
>
> — [arxiv.org/html/2604.05192v2](https://arxiv.org/html/2604.05192v2)

> Using Rust compared to Python gives a 2.6 × \times speedup when using the shortcut, and a 4.1 × \times speedup without it.
>
> — [arxiv.org/html/2604.05192v2](https://arxiv.org/html/2604.05192v2)

> Note that these implementations are currently single-threaded; additional speedups could result from adding parallelism through multi-threading.
>
> — [arxiv.org/html/2604.05192v2](https://arxiv.org/html/2604.05192v2)

> Runs for 10k, 20k, and 50k documents ran to the full vocabulary size 131,072. We would like to estimate the runtime for 100k and 200k runs, using the vocabulary sizes that finished.
>
> — [arxiv.org/html/2604.05192v2](https://arxiv.org/html/2604.05192v2)

> with Python bindings (`FastTokenizer`) — ~2.7x faster.
>
> — [github.com/kensho-technologies/fastboundlessbpe/blob/c2dce3131093aa…](https://github.com/kensho-technologies/fastboundlessbpe/blob/c2dce3131093aa4c7fc595c91b15a861dea3094c/README.md)

</details>
