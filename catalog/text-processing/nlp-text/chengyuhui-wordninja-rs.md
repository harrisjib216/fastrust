# wordninja-rs (English word splitting)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Language detection, tokenization, spelling and hyphenation](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

> Rust port of Python's wordninja; the 7.3x figure is one-string process start-up, not splitting throughput.

| | |
|---|---|
| **Beats** | The Python wordninja package (keredson/wordninja) |
| **Claimed result** | One string per process: 25.9 ms vs python 188.9 ms, "7.31 ± 0.32 times faster" |
| **Workload** | Split one 250-character concatenated sentence (the US Constitution preamble) into words, one process launch per run |
| **Metric** | wall-clock time per process (hyperfine mean) |
| **OS** | Windows |
| **Measured** | 2020-12 |
| **Last commit** | 2021-03-25 |
| **Platforms** | Any Rust target |
| **Install** | cargo add wordninja |
| **Links** | [repository](https://github.com/chengyuhui/wordninja-rs) · [documentation](https://docs.rs/wordninja) · [benchmark](https://github.com/chengyuhui/wordninja-rs/blob/2f7e50a184d1aaafc6c21743dcdf7c218f3b8ca2/README.md) |

## Verdict

The only measurement is hyperfine running each tool once per process on a single 250-character string: 25.9 ms for the Rust binary against 188.9 ms for 'python t.py', 7.31 times faster. That is almost all process start-up plus building the word-cost dictionary, the Rust binary building its HashMap from an embedded word list and Python importing the module and loading its gzipped list. It says little about splitting throughput in a long-running process. t.py is not published, the run was on Windows with unstated hardware, and the crate has had one release, in December 2020.

**Why tier C:** First-party hyperfine output; the Python script is not published and hardware is not stated.

## Use it when

- Splitting concatenated English words from a CLI or Rust program without Python

## Skip it when

- You need measured throughput or a maintained crate: instant-segment covers the same task

## How it is fast

Same Zipf-cost dynamic programming as the Python original, compiled, with the word list embedded in the binary.

## What it costs

- English word list only, built into the binary

## Problems with the evidence

- Benchmark is dominated by process start-up and dictionary loading
- Python script t.py not published
- Single input string

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> A Rust port of [wordninja](https://github.com/keredson/wordninja) which passes all the tests and is significantly faster.
>
> — [github.com/chengyuhui/wordninja-rs/blob/2f7e50a184d1aaafc6c21743dcd…](https://github.com/chengyuhui/wordninja-rs/blob/2f7e50a184d1aaafc6c21743dcdf7c218f3b8ca2/README.md)

> Benchmark #1: python t.py
>
> — [github.com/chengyuhui/wordninja-rs/blob/2f7e50a184d1aaafc6c21743dcd…](https://github.com/chengyuhui/wordninja-rs/blob/2f7e50a184d1aaafc6c21743dcdf7c218f3b8ca2/README.md)

> Time (mean ± σ):     188.9 ms ±   4.6 ms
>
> — [github.com/chengyuhui/wordninja-rs/blob/2f7e50a184d1aaafc6c21743dcd…](https://github.com/chengyuhui/wordninja-rs/blob/2f7e50a184d1aaafc6c21743dcdf7c218f3b8ca2/README.md)

> Time (mean ± σ):      25.9 ms ±   1.0 ms
>
> — [github.com/chengyuhui/wordninja-rs/blob/2f7e50a184d1aaafc6c21743dcd…](https://github.com/chengyuhui/wordninja-rs/blob/2f7e50a184d1aaafc6c21743dcdf7c218f3b8ca2/README.md)

> 7.31 ± 0.32 times faster than 'python t.py'
>
> — [github.com/chengyuhui/wordninja-rs/blob/2f7e50a184d1aaafc6c21743dcd…](https://github.com/chengyuhui/wordninja-rs/blob/2f7e50a184d1aaafc6c21743dcdf7c218f3b8ca2/README.md)

> E:\Workspace\wordninja\target\release\wordninja.exe
>
> — [github.com/chengyuhui/wordninja-rs/blob/2f7e50a184d1aaafc6c21743dcd…](https://github.com/chengyuhui/wordninja-rs/blob/2f7e50a184d1aaafc6c21743dcdf7c218f3b8ca2/README.md)

> LanguageModel::new_model(include_str!("../wordninja_words.txt"));
>
> — [github.com/chengyuhui/wordninja-rs/blob/2f7e50a184d1aaafc6c21743dcd…](https://github.com/chengyuhui/wordninja-rs/blob/2f7e50a184d1aaafc6c21743dcdf7c218f3b8ca2/src/lib.rs)

</details>
