# chamkho (wordcut Thai word segmentation)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Language detection, tokenization, spelling and hyphenation](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Dictionary-based Thai, Lao, Khmer and Myanmar word segmenter in Rust; 7-10x faster than PyThaiNLP's newmm and about 2x faster than the nlpo3 Rust port in its own 2021 runs.

| | |
|---|---|
| **Beats** | PyThaiNLP 2.3.1's newmm tokenizer (Python); also nlpo3, the Rust port of newmm |
| **Claimed result** | Thai Wikipedia, first million lines, average of 10 runs: on a Mac mini M1 61.8677 s vs 460.3519 s for PyThaiNLP newmm (ratio 7.4); on a Hetzner CX11 107.3137 s vs 1036.2194 s (ratio 9.65). Against nlpo3: about 61.4 s vs 127.1677 s on the M1 (ratio 2.07) and 99.44 s vs 193.21 s on the CX11 with chamkho 0.5.0 |
| **Workload** | Segmenting thwik-head1m.txt (the first million lines of Thai Wikipedia) from stdin to a file with the wordcut CLI, python3 newmm.py and nlpo3 segment |
| **Metric** | wall time (s), mean of 10 runs |
| **Hardware** | Scaleway Mac mini M1; Hetzner CX11 (1 vCPU Xeon) |
| **OS** | macOS (Darwin 20.6.0); Fedora 34, Linux 5.12.15 |
| **Toolchain** | rustc 1.53.0 and 1.54.0; Python 3.8.2 (M1) and 3.9.6 (CX11) |
| **Measured** | 2021-08 |
| **Last commit** | 2026-06-28 |
| **Platforms** | Linux, macOS, Windows; C ABI (wordcutw) and Wasm builds |
| **Install** | cargo install chamkho (installs the wordcut command), or cargo add chamkho |
| **Links** | [repository](https://codeberg.org/mekong-lang/chamkho) · [documentation](https://docs.rs/chamkho) · [benchmark](https://github.com/veer66/chamkho/blob/4312e400a46ec7e50d7304c027d148a12d9a4bc5/README.md) |

## Verdict

Over ten runs each on one million lines of Thai Wikipedia, chamkho's wordcut command was 7.4x faster than PyThaiNLP's default newmm tokenizer on an M1 Mac mini and 9.65x faster on a Xeon VPS, and about 2x faster than the Rust newmm port nlpo3. The two segmenters use different algorithms and dictionaries, so outputs differ; the comparison is of speed, not segmentation quality.

**Why tier C:** First-party; the shell loops, versions, machines and rustc versions are in the README and the dataset is public, but the newmm.py script is not shown and the runs are from 2021.

## Use it when

- You segment large volumes of Thai (or Lao, Khmer, Myanmar) text and PyThaiNLP's newmm is the bottleneck.
- You want a CLI or C/Wasm library rather than a Python dependency.

## Skip it when

- You need newmm's exact segmentation or PyThaiNLP's other tokenizers: outputs differ.
- You need a statistical or neural segmenter for accuracy on out-of-dictionary words.

## How it is fast

wordcut-engine builds a directed acyclic graph of dictionary matches over the text with a prefix-tree dictionary walked character by character, then picks the path with the fewest unknown and fewest words by dynamic programming, all in compiled code without per-token Python objects.

## What it costs

- Dictionary-based maximal matching: segmentation quality depends on the dictionary.

## Problems with the evidence

- First-party runs from 2021; the newmm.py script used is not published in the README.
- The CX11 newmm/chamkho run printed only the averages, not the individual times.
- Wall time includes process start-up and Python import time, which is small relative to runs of a minute or more.

## Evidence

<details>
<summary>16 quotes from the sources, checked 2026-12-09</summary>

> for i in {1..10}
>
> — [github.com/veer66/chamkho/blob/4312e400a46ec7e50d7304c027d148a12d9a…](https://github.com/veer66/chamkho/blob/4312e400a46ec7e50d7304c027d148a12d9a4bc5/README.md)

> * Computer: Scaleway's Mac mini M1 * Rustc: rustc 1.54.0 (a178d0322 2021-07-26) * Python: Python 3.8.2
>
> — [github.com/veer66/chamkho/blob/4312e400a46ec7e50d7304c027d148a12d9a…](https://github.com/veer66/chamkho/blob/4312e400a46ec7e50d7304c027d148a12d9a4bc5/README.md)

> * PyThaiNLP: 2.3.1 * chamkho version: 1.0.2 * dataset: https://file.veer66.rocks/langbench/thwik-head1m.txt
>
> — [github.com/veer66/chamkho/blob/4312e400a46ec7e50d7304c027d148a12d9a…](https://github.com/veer66/chamkho/blob/4312e400a46ec7e50d7304c027d148a12d9a4bc5/README.md)

> 460.3519
>
> — [github.com/veer66/chamkho/blob/4312e400a46ec7e50d7304c027d148a12d9a…](https://github.com/veer66/chamkho/blob/4312e400a46ec7e50d7304c027d148a12d9a4bc5/README.md)

> 61.8677
>
> — [github.com/veer66/chamkho/blob/4312e400a46ec7e50d7304c027d148a12d9a…](https://github.com/veer66/chamkho/blob/4312e400a46ec7e50d7304c027d148a12d9a4bc5/README.md)

> #### Performance ratio  7.4
>
> — [github.com/veer66/chamkho/blob/4312e400a46ec7e50d7304c027d148a12d9a…](https://github.com/veer66/chamkho/blob/4312e400a46ec7e50d7304c027d148a12d9a4bc5/README.md)

> * Computer: Hetzner's CX11 * Rustc: rustc 1.54.0 (a178d0322 2021-07-26) * Python: Python 3.9.6
>
> — [github.com/veer66/chamkho/blob/4312e400a46ec7e50d7304c027d148a12d9a…](https://github.com/veer66/chamkho/blob/4312e400a46ec7e50d7304c027d148a12d9a4bc5/README.md)

> 1036.2194000000002
>
> — [github.com/veer66/chamkho/blob/4312e400a46ec7e50d7304c027d148a12d9a…](https://github.com/veer66/chamkho/blob/4312e400a46ec7e50d7304c027d148a12d9a4bc5/README.md)

> 107.31370000000001
>
> — [github.com/veer66/chamkho/blob/4312e400a46ec7e50d7304c027d148a12d9a…](https://github.com/veer66/chamkho/blob/4312e400a46ec7e50d7304c027d148a12d9a4bc5/README.md)

> #### Performance ratio  9.65
>
> — [github.com/veer66/chamkho/blob/4312e400a46ec7e50d7304c027d148a12d9a…](https://github.com/veer66/chamkho/blob/4312e400a46ec7e50d7304c027d148a12d9a4bc5/README.md)

> 127.1677
>
> — [github.com/veer66/chamkho/blob/4312e400a46ec7e50d7304c027d148a12d9a…](https://github.com/veer66/chamkho/blob/4312e400a46ec7e50d7304c027d148a12d9a4bc5/README.md)

> 61.44659999999999
>
> — [github.com/veer66/chamkho/blob/4312e400a46ec7e50d7304c027d148a12d9a…](https://github.com/veer66/chamkho/blob/4312e400a46ec7e50d7304c027d148a12d9a4bc5/README.md)

> #### Performance ratio  2.07
>
> — [github.com/veer66/chamkho/blob/4312e400a46ec7e50d7304c027d148a12d9a…](https://github.com/veer66/chamkho/blob/4312e400a46ec7e50d7304c027d148a12d9a4bc5/README.md)

> * nlpo3: 193.21s * chamkho:  99.44s
>
> — [github.com/veer66/chamkho/blob/4312e400a46ec7e50d7304c027d148a12d9a…](https://github.com/veer66/chamkho/blob/4312e400a46ec7e50d7304c027d148a12d9a4bc5/README.md)

> * Rustc: rustc 1.53.0 (53cb7b09b 2021-06-17)
>
> — [github.com/veer66/chamkho/blob/4312e400a46ec7e50d7304c027d148a12d9a…](https://github.com/veer66/chamkho/blob/4312e400a46ec7e50d7304c027d148a12d9a4bc5/README.md)

> # Moved to https://codeberg.org/mekong-lang/chamkho
>
> — [github.com/veer66/chamkho/blob/4312e400a46ec7e50d7304c027d148a12d9a…](https://github.com/veer66/chamkho/blob/4312e400a46ec7e50d7304c027d148a12d9a4bc5/README.md)

</details>
