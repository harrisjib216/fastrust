# json-stream-rs-tokenizer (Rust tokenizer for json-stream)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier D** (directional only) · ✅ Holds up · Open source · `Rust (PyO3), a near-verbatim port of json-stream's Python tokenizer` · `MIT` · 🟢 active

> Rust port of json-stream's tokenizer that the author measured at 4-10x faster parsing on CPython; json-stream now uses it automatically.

| | |
|---|---|
| **Beats** | json-stream's own pure-Python tokenizer (adapted from NAYA) |
| **Claimed result** | 'speeds up parsing by a factor of 4–10' on CPython depending on the data; on PyPy 'only 1.0-1.5x' |
| **Workload** | Streaming parse of randomly generated JSON with json-stream, pure-Python tokenizer vs RustTokenizer (python -m json_stream_rs_tokenizer.benchmark). |
| **Metric** | parse time |
| **Measured** | 2022-08 |
| **Last commit** | 2026-11-11 |
| **Platforms** | Prebuilt wheels for common platforms; falls back silently when no wheel or Rust toolchain is available |
| **Install** | pip install json-stream (pulls it in by default since json-stream 2.0) |
| **Links** | [repository](https://github.com/smheidrich/py-json-stream-rs-tokenizer) · [documentation](https://pypi.org/project/json-stream-rs-tokenizer/) · [benchmark](https://github.com/smheidrich/py-json-stream-rs-tokenizer/blob/06cdf88026b0407d3adf69746a9cbd2458f5f051/README.md) |

## Verdict

The author reports a 4-10x parsing speedup over json-stream's pure-Python tokenizer on CPython (1.0-1.5x on PyPy) and ships a benchmark script; no table of results is published, so the claim stands only as stated. json-stream has used it by default since 2.0.

**Why tier D:** A directional range from the author ('on my machine') with a runnable benchmark module but no published timings, hardware or versions.

## Use it when

- You stream large JSON documents with json-stream on CPython
- You are on an old json-stream release that does not pick it up automatically

## Skip it when

- You run on PyPy, where the author measured only 1.0-1.5x
- You can load the whole document into memory: json.loads or orjson are faster than any streaming tokenizer

## How it is fast

Character-by-character tokenizing, the hot loop of a streaming JSON parser, runs in compiled Rust instead of a Python state machine, with only finished tokens handed back to Python.

## What it costs

- Native extension; failed source builds fall back to the slow pure-Python tokenizer without an error
- correct_cursor=True (needed for mixed JSON and binary streams) carries a significant cost on unseekable streams

## Problems with the evidence

- The 4-10x range is from the author's own machine with no published results, dating from 2022
- A debug build of the extension is slower than the pure-Python tokenizer

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> On my machine, it **speeds up parsing by a factor of 4–10**, depending on the nature of the data.
>
> — [github.com/smheidrich/py-json-stream-rs-tokenizer/blob/06cdf88026b0…](https://github.com/smheidrich/py-json-stream-rs-tokenizer/blob/06cdf88026b0407d3adf69746a9cbd2458f5f051/README.md)

> - For PyPy, the speedup is only 1.0-1.5x (much lower than that for CPython).
>
> — [github.com/smheidrich/py-json-stream-rs-tokenizer/blob/06cdf88026b0…](https://github.com/smheidrich/py-json-stream-rs-tokenizer/blob/06cdf88026b0407d3adf69746a9cbd2458f5f051/README.md)

> It's actually just `json-stream`'s own tokenizer (itself adapted from the [NAYA](https://github.com/danielyule/naya) project) ported to Rust almost verbatim
>
> — [github.com/smheidrich/py-json-stream-rs-tokenizer/blob/06cdf88026b0…](https://github.com/smheidrich/py-json-stream-rs-tokenizer/blob/06cdf88026b0407d3adf69746a9cbd2458f5f051/README.md)

> python -m json_stream_rs_tokenizer.benchmark
>
> — [github.com/smheidrich/py-json-stream-rs-tokenizer/blob/06cdf88026b0…](https://github.com/smheidrich/py-json-stream-rs-tokenizer/blob/06cdf88026b0407d3adf69746a9cbd2458f5f051/README.md)

> **Note** that if the Rust library is compiled in debug mode, it will run *slower* than the pure-Python tokenizer.
>
> — [github.com/smheidrich/py-json-stream-rs-tokenizer/blob/06cdf88026b0…](https://github.com/smheidrich/py-json-stream-rs-tokenizer/blob/06cdf88026b0407d3adf69746a9cbd2458f5f051/README.md)

</details>
