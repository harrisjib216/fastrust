# gigatoken (bulk tokenizer for training data)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [ML inference and tokenizers](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust core with Python bindings` · `MIT` · 🟢 active

> Bulk tokenizer for LLM training corpora; independently 15.6x HF tokenizers 0.23 per thread and 23x across 8 instances, not the ~1000x it claims.

| | |
|---|---|
| **Beats** | Hugging Face tokenizers: 0.23.1's Rust Tokenizer::encode in Hugging Face's tokbench; the Python encode_batch_fast call on the first 100 MB, presplit into documents, in gigatoken's own tables |
| **Claimed result** | gigatoken README: ~1000x faster than HuggingFace's tokenizers; GPT-2 on an Apple M4 Max 8.79 GB/s vs 6.9 MB/s (1,268×), on 144 EPYC 9565 cores 24.53 GB/s vs 24.8 MB/s (989×); SentencePiece models (Gemma 3) only 17× on the M4 Max. Hugging Face v1 page, M4 Max: one thread 137.2 vs 8.8 MB/s, 15.6×; 8 independent instances 1011 vs 44 MB/s, 23.1×; 8 native threads on one instance 101 MB/s, 2.3×, scaling efficiency 16%. tokbench README, M3 Max, gpt2 at rising text repetition: 161 to 764 MB/s (4.7× from its cache); at real-text repetition it leads tokenizers 1.0's pipeline by 1.26× on English and trails it 90 against 112 on Chinese |
| **Workload** | tokbench: encode 10 KB chunks to ids with Hugging Face tokenizer.json models, warm, median of 5 runs over disjoint slices so no timed pass re-encodes text, ids checked against tokenizers 0.23.1; the v1 page aggregates ten model families, and a separate sweep resamples gpt2 text at controlled pre-token repetition. gigatoken README: encode the 11.9 GB OpenWebText training file whole and in parallel, against Hugging Face's encode_batch_fast on its first 100 MB and tiktoken on its first 1 GB. |
| **Metric** | throughput |
| **Hardware** | Apple M4 Max (Hugging Face v1 page and gigatoken README); Apple M3 Max (tokbench README); AMD EPYC 9565, 2 sockets, 144 cores, and AMD Ryzen 7 9800X3D (gigatoken README) |
| **OS** | macOS (tokbench); not stated for gigatoken's tables |
| **Toolchain** | tokbench release profile: opt-level 3, fat LTO, codegen-units 1; gigatoken 0.10.0 at git 34a1599f on nightly Rust (portable_simd); rustc version not stated |
| **Measured** | 2026-09 |
| **Last commit** | 2026-11-02 |
| **Platforms** | Modern x86-64 and ARM; needs nightly Rust and links libpython (PyO3 is not optional), so it is used mainly as a Python wheel |
| **Install** | pip install gigatoken; from Rust only as a git dependency built on nightly (not published on crates.io) |
| **Links** | [repository](https://github.com/marcelroed/gigatoken) · [documentation](https://pypi.org/project/gigatoken/) · [benchmark](https://huggingface-tokenizers-v1.static.hf.space/index.html) |

## Verdict

gigatoken claims ~1000x Hugging Face's tokenizers, from runs that encode a whole 11.9 GB file across every core against a Hugging Face Python batch path that reached only 6.9 MB/s on a 16-core M4 Max. Hugging Face's own harness, with ids checked, measures it at 15.6x tokenizers 0.23 on one thread of an M4 Max and 23.1x (1011 vs 44 MB/s) with eight independent instances: the fastest engine there at scale, but tens of times, not a thousand. Through one shared instance it reached only 2.3x at 8 threads, and on Chinese, where pre-tokens rarely repeat, it trails the tokenizers 1.0 release candidate.

**Why tier B:** The supporting numbers come from tokbench, Hugging Face's public harness (independent of gigatoken's author, though Hugging Face makes the baseline), with the CPU, release profile and the gigatoken git revision stated and ids checked. gigatoken's own tables state CPUs and methods but are first-party and measured from Python.

## Use it when

- You tokenize large training corpora from files across many cores: one instance per worker reached 1011 MB/s on eight M4 Max workers, the fastest in Hugging Face's comparison.
- Your text is repetitive (English web text, code): its pre-token cache is where most of its speed comes from.

## Skip it when

- You need a normal Rust dependency: it needs nightly, links libpython and is not on crates.io.
- You share one tokenizer across threads: tokbench measured 101 MB/s at 8 native threads, 16% of linear.
- Your text is CJK or otherwise rarely repeats pre-tokens, or your model is SentencePiece, WordPiece or Unigram: the gains shrink to the tens or the model is refused.

## How it is fast

gigatoken replaces the pre-tokenizer regex with hand-written SIMD scanners and caches the token ids of pre-tokens it has already seen, so repetitive text mostly becomes lookups. Its file API reads and splits a whole corpus in Rust and spreads it over every core without passing documents through Python. Against tokenizers 0.23 it also skips offsets and masks.

## What it costs

- Byte-level BPE and SentencePiece BPE only; WordPiece and Unigram models are refused.
- Higher live heap than tokenizers 0.23 after loading (87.7 vs 47.8 MB, one worker), and its cache cannot be turned off for comparison.

## Problems with the evidence

- The ~1000x compares gigatoken's all-core whole-file API with Hugging Face's Python batch call; on the M4 Max that baseline reached 6.9 MB/s across 16 cores, below the 8.8 MB/s Hugging Face measured for tokenizers 0.23 on a single thread of the same chip, so the Hugging Face side was not using the machine.
- tokbench's README reports that warming on chunks the timed passes re-encode overstated gigatoken by 256x; its published numbers use disjoint slices.
- tokbench measured gigatoken 0.10.0 (git 34a1599f); 0.11.0 is current. gigatoken is off by default in tokbench and absent from its README encode table, so the single-thread figure comes from the v1 page, which is regenerated as results change.
- tokbench is Hugging Face's own harness, and the tokenizers 1.0 release candidate it promotes matched gigatoken on one thread (139.6 vs 137.2 MB/s).

## Evidence

<details>
<summary>23 quotes from the sources, checked 2026-12-08</summary>

> ~1000x faster than HuggingFace's tokenizers, drop-in replacement.
>
> — [github.com/marcelroed/gigatoken/blob/cd5ee648c6202f9e51ac75a2bf9d86…](https://github.com/marcelroed/gigatoken/blob/cd5ee648c6202f9e51ac75a2bf9d86cb68d9ba67/README.md)

> Encoding throughput on owt_train.txt (11.9 GB) — Apple M4 Max (16 cores)
>
> — [github.com/marcelroed/gigatoken/blob/cd5ee648c6202f9e51ac75a2bf9d86…](https://github.com/marcelroed/gigatoken/blob/cd5ee648c6202f9e51ac75a2bf9d86cb68d9ba67/README.md)

> | GPT-2 | 8.79 GB/s | 6.9 MB/s | 62.8 MB/s | 1,268× | 140× |
>
> — [github.com/marcelroed/gigatoken/blob/cd5ee648c6202f9e51ac75a2bf9d86…](https://github.com/marcelroed/gigatoken/blob/cd5ee648c6202f9e51ac75a2bf9d86cb68d9ba67/README.md)

> | Gemma 3 | 1.38 GB/s | 82.2 MB/s | — | 17× | — |
>
> — [github.com/marcelroed/gigatoken/blob/cd5ee648c6202f9e51ac75a2bf9d86…](https://github.com/marcelroed/gigatoken/blob/cd5ee648c6202f9e51ac75a2bf9d86cb68d9ba67/README.md)

> Encoding throughput on owt_train.txt (11.9 GB) — AMD EPYC 9565 72-Core Processor x 2 sockets (144 cores)
>
> — [github.com/marcelroed/gigatoken/blob/cd5ee648c6202f9e51ac75a2bf9d86…](https://github.com/marcelroed/gigatoken/blob/cd5ee648c6202f9e51ac75a2bf9d86cb68d9ba67/README.md)

> | GPT-2 | 24.53 GB/s | 24.8 MB/s | 36.0 MB/s | 989× | 681× |
>
> — [github.com/marcelroed/gigatoken/blob/cd5ee648c6202f9e51ac75a2bf9d86…](https://github.com/marcelroed/gigatoken/blob/cd5ee648c6202f9e51ac75a2bf9d86cb68d9ba67/README.md)

> Gigatoken encodes the whole file un-split, and is thus doing more work than the other tokenizers to find the split boundaries and automatically parallelize. HuggingFace tokenizers (`encode_batch_fast`) gets the first 100 MB and tiktoken (`encode_ordinary_batch`) the first 1 GB, both presplit on `<|endoftext|>`.
>
> — [github.com/marcelroed/gigatoken/blob/cd5ee648c6202f9e51ac75a2bf9d86…](https://github.com/marcelroed/gigatoken/blob/cd5ee648c6202f9e51ac75a2bf9d86cb68d9ba67/README.md)

> as well as heavily optimizing caching of pretoken mappings (if a word has been seen before, look up its encoded tokens efficiently).
>
> — [github.com/marcelroed/gigatoken/blob/cd5ee648c6202f9e51ac75a2bf9d86…](https://github.com/marcelroed/gigatoken/blob/cd5ee648c6202f9e51ac75a2bf9d86cb68d9ba67/README.md)

> {"name":"gigatoken","v":137.2,"x":15.6,
>
> — [huggingface-tokenizers-v1.static.hf.space/index.html](https://huggingface-tokenizers-v1.static.hf.space/index.html)

> {"name":"tokenizers 0.23","v":8.8,"x":1.0,
>
> — [huggingface-tokenizers-v1.static.hf.space/index.html](https://huggingface-tokenizers-v1.static.hf.space/index.html)

> {"name":"tokenizers v1","v":139.6,"x":15.9,
>
> — [huggingface-tokenizers-v1.static.hf.space/index.html](https://huggingface-tokenizers-v1.static.hf.space/index.html)

> {"name":"gigatoken","v":1011,"us":false,"ref":false,"curve":[180,320,562,1011],"eff":76,"range":[63,94],"n":16,"x":23.1}
>
> — [huggingface-tokenizers-v1.static.hf.space/index.html](https://huggingface-tokenizers-v1.static.hf.space/index.html)

> {"name":"tokenizers 0.23","v":44,"us":false,"ref":true,"curve":[8,15,26,44],"eff":73,
>
> — [huggingface-tokenizers-v1.static.hf.space/index.html](https://huggingface-tokenizers-v1.static.hf.space/index.html)

> {"name":"gigatoken","v":101,"us":false,"ref":false,"curve":[177,106,103,101],"eff":16,"range":[4,24],"n":16,"x":2.3}
>
> — [huggingface-tokenizers-v1.static.hf.space/index.html](https://huggingface-tokenizers-v1.static.hf.space/index.html)

> Tokenizers v1 performs best with native threads, while gigatoken performs best with independent instances.
>
> — [huggingface-tokenizers-v1.static.hf.space/index.html](https://huggingface-tokenizers-v1.static.hf.space/index.html)

> {"name":"gigatoken","loaded":87.7,"working":107.1
>
> — [huggingface-tokenizers-v1.static.hf.space/index.html](https://huggingface-tokenizers-v1.static.hf.space/index.html)

> {"name":"tokenizers 0.23","loaded":47.8,"working":51.3
>
> — [huggingface-tokenizers-v1.static.hf.space/index.html](https://huggingface-tokenizers-v1.static.hf.space/index.html)

> | gigatoken | 161 | 233 | 378 | 557 | 697 | 764 | **4.7×** |
>
> — [github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9…](https://github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9eb4b91699e/README.md)

> at its true operating point gigatoken leads `pipeline` by 1.26× on English and *loses* to it on Chinese, 90 against 112.
>
> — [github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9…](https://github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9eb4b91699e/README.md)

> Timed slices are disjoint, because warming on the chunks the reps re-encode once overstated gigatoken by 256×.
>
> — [github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9…](https://github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9eb4b91699e/README.md)

> | gigatoken | Rust | native | off by default; nightly, links libpython |
>
> — [github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9…](https://github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9eb4b91699e/README.md)

> version: "0.10.0 (git 34a1599f0c0ae7d7cd0d1c530e6522320158b360)",
>
> — [github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9…](https://github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9eb4b91699e/engines/gigatoken/src/lib.rs)

> [profile.release] opt-level = 3 lto = "fat" codegen-units = 1
>
> — [github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9…](https://github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9eb4b91699e/Cargo.toml)

</details>
