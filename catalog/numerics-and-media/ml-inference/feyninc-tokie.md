# tokie (BPE, WordPiece, SentencePiece and Unigram tokenizer)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [ML inference and tokenizers](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust with Python bindings` · `MIT OR Apache-2.0` · 🟢 active

> Tokenizer for Hugging Face tokenizer.json models claiming up to 190x; independently 2.5-3x HF tokenizers 0.23 on fresh text, with a fast decoder.

| | |
|---|---|
| **Beats** | Hugging Face tokenizers: 0.23.1's Rust Tokenizer::encode in Hugging Face's tokbench; the 0.23.3 Python wheel in tokie's own benchmark |
| **Claimed result** | tokie README: up to 190× faster encoding than Hugging Face; its report: GPT-2, one thread, 705.85 MiB/s vs tokenizers 0.23.3 at 4.10 (about 172×), tokenizers 1.0.0rc4 169.73, warm repeated passes on an AMD Ryzen AI 9 HX 370. tokbench (tokie 0.1.4), Apple M3 Max, one thread, median of the 3 cells every engine verified: 21 MB/s (min 9, max 79) vs tokenizers 0.23.1 at 8 MB/s, 2.5×; decode 379 vs 55 MB/s, 6.9×. Hugging Face v1 page, M4 Max: 26.7 vs 8.8 MB/s, 3.0×; decode 444.2 vs 55.6 MB/s, 7.6×. gpt2 at rising text repetition: 79 to 292 MB/s. Ids: 13 verified, 3 differ of 16 cells |
| **Workload** | tokbench: encode 10 KB chunks to ids with the gpt2 and Llama 3 vocabularies over 8 corpora (16 cells), warm, median of 5 runs over disjoint slices so no timed pass re-encodes text, no special tokens, ids hashed and checked against tokenizers 0.23.1; decode times the reference's ids. tokie's report: 179 OpenWebText documents (1.008 MiB) encoded through each library's Python API, three warmup passes then 10 passes per round, five rounds. |
| **Metric** | throughput |
| **Hardware** | Apple M3 Max (tokbench README); Apple M4 Max (Hugging Face v1 page); AMD Ryzen AI 9 HX 370 (tokie's report) |
| **OS** | macOS (tokbench); Linux (tokie's report) |
| **Toolchain** | tokbench release profile: opt-level 3, fat LTO, codegen-units 1; tokie 0.1.4 with default features off; rustc version not stated. tokie's report: Python 3.12.13, an unreleased local 0.2.0 wheel |
| **Measured** | 2026-09 |
| **Last commit** | 2026-11-17 |
| **Platforms** | Any Rust target; prebuilt Python wheels |
| **Install** | cargo add tokie (0.2.1), or pip install tokie |
| **Links** | [repository](https://github.com/feyninc/tokie) · [documentation](https://docs.rs/tokie) · [benchmark](https://github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9eb4b91699e/README.md) |

## Verdict

tokie's headline is up to 190x faster encoding than Hugging Face, measured from Python by re-encoding the same 1 MB of text ten times a round, so its pre-token cache answers nearly every word. Hugging Face's harness, which never times text it has already seen, measured tokie 0.1.4 at 2.5x tokenizers 0.23.1 on an M3 Max and 3.0x on an M4 Max, and its ids differed on 3 of 16 cells despite the README's 100% accurate. Decode does hold up: 6.9x to 7.6x, the fastest decoder in that run.

**Why tier B:** The supporting numbers come from tokbench, Hugging Face's public harness (independent of tokie's authors, though Hugging Face makes the baseline), with the CPU, release profile and the tokie 0.1.4 pin stated and ids checked. tokie's own report is detailed (CPU, wheel hashes, versions, rounds) but first-party and run through the Python bindings.

## Use it when

- You decode ids back to text at volume: tokbench measured it as the fastest decoder, 6.9x to 7.6x tokenizers 0.23.
- Your traffic repeats words heavily (templates, agent traces), where its cache took gpt2 encoding from 79 to 292 MB/s as repetition rose in tokbench.

## Skip it when

- You need ids identical to Hugging Face for every model and input: tokbench saw 0.1.4's ids differ on 3 of 16 cells; check your model against its accuracy table.
- You encode fresh text on one thread and can use the tokenizers 1.0 release candidate, which measured 139.6 MB/s against tokie's 26.7 on the same M4 Max.

## How it is fast

tokie encodes BPE with an Aho-Corasick automaton and backtracking instead of a merge loop, WordPiece with a double-array trie, and keeps a cache of pre-tokens it has already encoded. Its own benchmark re-encodes the same documents, where that cache answers almost everything; on fresh text the gain is the encoder itself. Against tokenizers 0.23 it also skips building offsets and masks.

## What it costs

- Its batch pool cannot be pinned to one thread or driven at 8 native threads, so Hugging Face could not measure its memory or native scaling.
- The 0.2 release changed the Python API (NumPy uint32 arrays instead of Encoding objects and lists).

## Problems with the evidence

- The 190x ceiling comes from Python-level runs that re-encode the same 179 documents ten times per round; tokbench's README reports that warming on chunks the timed passes re-encode overstated another cached engine (gigatoken) by 256x.
- tokbench pinned tokie 0.1.4 (July 2026); 0.2.0 and 0.2.1 (November 2026) changed the API and may be faster. tokie's own report used an unreleased local 0.2.0 wheel.
- In tokie's own run the tokenizers 1.0.0rc4 Python package reached 169.73 MiB/s, so most of the 190x is the gap to 0.23's Python path.
- tokbench is Hugging Face's own harness; its encode table covers only the 3 of 16 cells every engine verified, and tokie's median there (21 MB/s) spans 9 to 79.

## Evidence

<details>
<summary>23 quotes from the sources, checked 2026-12-08</summary>

> Up to 190× faster encoding than Hugging Face. [100% accurate](#verified-tokenizers). Written in Rust.
>
> — [github.com/feyninc/tokie/blob/f2de9b80dba5e43aa449d51ad5bd006cac85a…](https://github.com/feyninc/tokie/blob/f2de9b80dba5e43aa449d51ad5bd006cac85ac61/README.md)

> Python 3.12, AMD Ryzen AI 9 HX 370, Linux. Warm-cache medians over five alternating rounds with the library order rotated.
>
> — [github.com/feyninc/tokie/blob/f2de9b80dba5e43aa449d51ad5bd006cac85a…](https://github.com/feyninc/tokie/blob/f2de9b80dba5e43aa449d51ad5bd006cac85ac61/README.md)

> one thread, one host, five globally rotated rounds, 10 passes per round
>
> — [github.com/feyninc/tokie/blob/f2de9b80dba5e43aa449d51ad5bd006cac85a…](https://github.com/feyninc/tokie/blob/f2de9b80dba5e43aa449d51ad5bd006cac85ac61/docs/BENCHMARK_UINT32_DECODE.md)

> | tokie | local unreleased 0.2.0, wheel `8786f91…` | 705.85 [656.89–709.57] |
>
> — [github.com/feyninc/tokie/blob/f2de9b80dba5e43aa449d51ad5bd006cac85a…](https://github.com/feyninc/tokie/blob/f2de9b80dba5e43aa449d51ad5bd006cac85ac61/docs/BENCHMARK_UINT32_DECODE.md)

> | HF tokenizers | 0.23.3 | 4.10 [4.04–4.18] |
>
> — [github.com/feyninc/tokie/blob/f2de9b80dba5e43aa449d51ad5bd006cac85a…](https://github.com/feyninc/tokie/blob/f2de9b80dba5e43aa449d51ad5bd006cac85ac61/docs/BENCHMARK_UINT32_DECODE.md)

> | HF tokenizers | 1.0.0rc4 (prerelease; module `1.0.0-rc.4`) | 169.73 [138.37–171.96] |
>
> — [github.com/feyninc/tokie/blob/f2de9b80dba5e43aa449d51ad5bd006cac85a…](https://github.com/feyninc/tokie/blob/f2de9b80dba5e43aa449d51ad5bd006cac85ac61/docs/BENCHMARK_UINT32_DECODE.md)

> The README headline's 190× ceiling is supported by other current BPE rows (maximum median ratio 194.12×), not by this GPT-2 row; tokie/HF 0.23.3 is about 172× here.
>
> — [github.com/feyninc/tokie/blob/f2de9b80dba5e43aa449d51ad5bd006cac85a…](https://github.com/feyninc/tokie/blob/f2de9b80dba5e43aa449d51ad5bd006cac85ac61/docs/BENCHMARK_UINT32_DECODE.md)

> Apple M3 Max, single thread, median of 5 over disjoint slices, warm, `add_special_tokens = false`, gpt2 and llama-3 × 8 corpora = 16 cells.
>
> — [github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9…](https://github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9eb4b91699e/README.md)

> | tokie | 21 | 2.5× | 9 | 79 |
>
> — [github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9…](https://github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9eb4b91699e/README.md)

> | tokenizers 0.23.1 <sub>ref</sub> | 8 | 1.0× | 8 | 9 |
>
> — [github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9…](https://github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9eb4b91699e/README.md)

> | tokie | **379** | 6.9× | 9.4 |
>
> — [github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9…](https://github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9eb4b91699e/README.md)

> | tokenizers 0.23.1 <sub>ref</sub> | 55 | 1.0× | 78.1 |
>
> — [github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9…](https://github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9eb4b91699e/README.md)

> | tokie | 13 | 3 | 0 |
>
> — [github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9…](https://github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9eb4b91699e/README.md)

> | tokie | 79 | 106 | 145 | 248 | 296 | 292 | 3.7× |
>
> — [github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9…](https://github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9eb4b91699e/README.md)

> Timed slices are disjoint, because warming on the chunks the reps re-encode once overstated gigatoken by 256×.
>
> — [github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9…](https://github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9eb4b91699e/README.md)

> tokie = { version = "=0.1.4", default-features = false }
>
> — [github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9…](https://github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9eb4b91699e/engines/tokie/Cargo.toml)

> [profile.release] opt-level = 3 lto = "fat" codegen-units = 1
>
> — [github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9…](https://github.com/huggingface/tokbench/blob/76d9f254678d52fb7bd8765b7a3af9eb4b91699e/Cargo.toml)

> {"name":"tokie","v":26.7,"x":3.0,
>
> — [huggingface-tokenizers-v1.static.hf.space/index.html](https://huggingface-tokenizers-v1.static.hf.space/index.html)

> {"name":"tokenizers 0.23","v":8.8,"x":1.0,
>
> — [huggingface-tokenizers-v1.static.hf.space/index.html](https://huggingface-tokenizers-v1.static.hf.space/index.html)

> {"name":"tokenizers v1","v":139.6,"x":15.9,
>
> — [huggingface-tokenizers-v1.static.hf.space/index.html](https://huggingface-tokenizers-v1.static.hf.space/index.html)

> {"name":"tokie","v":444.2,"x":7.6,
>
> — [huggingface-tokenizers-v1.static.hf.space/index.html](https://huggingface-tokenizers-v1.static.hf.space/index.html)

> {"name":"tokenizers 0.23","v":55.6,"x":1.0,
>
> — [huggingface-tokenizers-v1.static.hf.space/index.html](https://huggingface-tokenizers-v1.static.hf.space/index.html)

> {"name":"tokie","loaded":null,"working":null,"status":"engine has a native batch pool that cannot be pinned to one thread"
>
> — [huggingface-tokenizers-v1.static.hf.space/index.html](https://huggingface-tokenizers-v1.static.hf.space/index.html)

</details>
