# tiktoken-fast (BPE tokenizer core as WebAssembly for JavaScript, against tiktoken, gpt-tokenizer and js-tiktoken)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [ML inference and tokenizers](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (compiled to WebAssembly for JavaScript; also PyO3 and a Go port)` · `MIT` · 🟢 active

> BPE tokenizer with tiktoken's exact token ids; its WebAssembly npm build encoded unseen text 7.7-9.7x faster than the tiktoken npm package and 10-11x faster than gpt-tokenizer.

| | |
|---|---|
| **Beats** | The JavaScript OpenAI tokenizers: tiktoken 1.0.22 on npm (tiktoken's Rust core in WebAssembly), gpt-tokenizer 4.1.0 and js-tiktoken 1.0.21 (pure JavaScript) |
| **Claimed result** | One core, geometric mean over 32 rows of unseen text (cl100k_base and o200k_base), Intel Xeon 8481C / AMD EPYC 9B14 / Google Axion: over tiktoken (npm) 7.66x / 9.71x / 8.76x; over gpt-tokenizer 10.24x / 10.56x / 11.09x; over js-tiktoken 54.4x / 56.6x / 54.4x. Intel with caches emptied before every document: 6.37x over tiktoken (npm), 11.44x over gpt-tokenizer; slowest single row 4.64x and 3.37x. Native Node addon (not on npm): 9.19x / 11.46x / 10.62x over tiktoken (npm) |
| **Workload** | encode_ordinary (special tokens off) over 16 workloads: Wikipedia in eleven languages, 512-byte chat messages, source code and two books, in cl100k_base and o200k_base, each token sequence checked against tiktoken before timing |
| **Metric** | speed-up in encode time per workload (geometric mean of 11 rotated rounds, one pinned core) |
| **Hardware** | Google Cloud c3-standard-4 (Intel Xeon Platinum 8481C), c3d-standard-4 (AMD EPYC 9B14) and c4a-standard-4 (Google Axion) |
| **OS** | Debian 12 (kernel 6.1 cloud) |
| **Toolchain** | rustc 1.99.1, node 22.23.4; tiktoken (npm) 1.0.22, gpt-tokenizer 4.1.0, js-tiktoken 1.0.21; default compiler flags, no target-cpu=native |
| **Measured** | 2026-10-27 |
| **Last commit** | 2026-10-30 |
| **Platforms** | WebAssembly for Node and browsers via npm; Python wheels; Rust crate; a separate Go port |
| **Install** | npm install tiktoken-fast |
| **Links** | [repository](https://github.com/s3bastiankoch/tiktoken-fast) · [documentation](https://www.npmjs.com/package/tiktoken-fast) · [benchmark](https://github.com/s3bastiankoch/tiktoken-fast/blob/b13af4b8ffdbe5b11fd9b70392f614b93e28932b/README.md) |

## Verdict

On one core of three cloud servers, the WebAssembly build that npm installs encoded previously unseen text 7.66-9.71x faster than the tiktoken npm package, 10.24-11.09x faster than gpt-tokenizer and about 54-57x faster than js-tiktoken, with identical token ids on 66,860 documents per machine. Its own cache helps the headline scenario, but with caches emptied before every document it was still 6.37x and 11.44x faster on Intel.

**Why tier A:** One public script run unchanged on three named cloud CPUs, pinned toolchains and library versions recorded per run, raw per-round timings and bootstrap intervals committed; first-party.

## Use it when

- You count or encode OpenAI tokens in Node or the browser on large volumes of text
- You need identical token ids to tiktoken

## Skip it when

- You encode a few short strings: setup and the Wasm boundary dominate
- You need the full tiktoken JavaScript API: only the common calls are drop-in

## How it is fast

tiktoken splits text with a regex and then merges each piece in a loop that rescans it after every merge. The Rust core uses hand-written scanners instead of the regex, memoises text it has already seen, and cuts where no token can cross so little merging is left; the same core is compiled to WebAssembly for JavaScript, while gpt-tokenizer and js-tiktoken merge in JavaScript.

## What it costs

- Per-thread caches use more memory under wide thread pools (504 MB against tiktoken's 308 MB with 64 threads, in Rust/Python)
- One very long word with no repeats is 10-15% slower than tiktoken

## Problems with the evidence

- The headline 'new text' scenario lets tiktoken-fast and gpt-tokenizer keep caches across documents; with caches emptied per document the Intel gains fall to 6.37x and 11.44x
- Single-threaded cloud VMs only; laptops and phones are not measured
- The native Node addon numbers are for a build-from-source package that isn't on npm

## Evidence

<details>
<summary>17 quotes from the sources, checked 2026-12-09</summary>

> | **JavaScript** | tiktoken (npm) | **7.66x** | **9.71x** | **8.76x** |
>
> — [github.com/s3bastiankoch/tiktoken-fast/blob/b13af4b8ffdbe5b11fd9b70…](https://github.com/s3bastiankoch/tiktoken-fast/blob/b13af4b8ffdbe5b11fd9b70392f614b93e28932b/README.md)

> | | gpt-tokenizer | 10.24x | 10.56x | 11.09x |
>
> — [github.com/s3bastiankoch/tiktoken-fast/blob/b13af4b8ffdbe5b11fd9b70…](https://github.com/s3bastiankoch/tiktoken-fast/blob/b13af4b8ffdbe5b11fd9b70392f614b93e28932b/README.md)

> | | js-tiktoken | 54.4x | 56.6x | 54.4x |
>
> — [github.com/s3bastiankoch/tiktoken-fast/blob/b13af4b8ffdbe5b11fd9b70…](https://github.com/s3bastiankoch/tiktoken-fast/blob/b13af4b8ffdbe5b11fd9b70392f614b93e28932b/README.md)

> | **Node, native²** | tiktoken (npm) | **9.19x** | **11.46x** | **10.62x** |
>
> — [github.com/s3bastiankoch/tiktoken-fast/blob/b13af4b8ffdbe5b11fd9b70…](https://github.com/s3bastiankoch/tiktoken-fast/blob/b13af4b8ffdbe5b11fd9b70392f614b93e28932b/README.md)

> | | over | Intel<br><sub>Xeon 8481C</sub> | AMD<br><sub>EPYC 9B14</sub> | ARM<br><sub>Google Axion</sub> |
>
> — [github.com/s3bastiankoch/tiktoken-fast/blob/b13af4b8ffdbe5b11fd9b70…](https://github.com/s3bastiankoch/tiktoken-fast/blob/b13af4b8ffdbe5b11fd9b70392f614b93e28932b/README.md)

> One core each on three cloud servers, same script, code and input files. Each figure is the geometric mean over 32 rows
>
> — [github.com/s3bastiankoch/tiktoken-fast/blob/b13af4b8ffdbe5b11fd9b70…](https://github.com/s3bastiankoch/tiktoken-fast/blob/b13af4b8ffdbe5b11fd9b70392f614b93e28932b/README.md)

> ² the native addon builds from source in `node/`; `npm install tiktoken-fast` gets the WebAssembly build.
>
> — [github.com/s3bastiankoch/tiktoken-fast/blob/b13af4b8ffdbe5b11fd9b70…](https://github.com/s3bastiankoch/tiktoken-fast/blob/b13af4b8ffdbe5b11fd9b70392f614b93e28932b/README.md)

> <b>66 860</b> documents checked per machine
>
> — [github.com/s3bastiankoch/tiktoken-fast/blob/b13af4b8ffdbe5b11fd9b70…](https://github.com/s3bastiankoch/tiktoken-fast/blob/b13af4b8ffdbe5b11fd9b70392f614b93e28932b/README.md)

> tiktoken splits text with a regex, then merges each piece in a loop that rescans the piece after every merge. tiktoken-fast gets the same ids with hand-written scanners instead of the regex, a memo for text it has seen, and cuts where no token can cross, so little merging is left.
>
> — [github.com/s3bastiankoch/tiktoken-fast/blob/b13af4b8ffdbe5b11fd9b70…](https://github.com/s3bastiankoch/tiktoken-fast/blob/b13af4b8ffdbe5b11fd9b70392f614b93e28932b/README.md)

> - Building an `o200k_base` encoder takes about 46 ms on an Apple M-series   laptop (`cl100k_base` 26 ms); tiktoken's core takes about 90 ms and 44 ms
>
> — [github.com/s3bastiankoch/tiktoken-fast/blob/b13af4b8ffdbe5b11fd9b70…](https://github.com/s3bastiankoch/tiktoken-fast/blob/b13af4b8ffdbe5b11fd9b70392f614b93e28932b/README.md)

> - Machine: Intel(R) Xeon(R) Platinum 8481C CPU @ 2.70GHz, c3-standard-4, kernel 6.1.0-54-cloud-amd64
>
> — [github.com/s3bastiankoch/tiktoken-fast/blob/b13af4b8ffdbe5b11fd9b70…](https://github.com/s3bastiankoch/tiktoken-fast/blob/b13af4b8ffdbe5b11fd9b70392f614b93e28932b/bench/results/2026-10-26-c3-standard-4-a70b9ff/summary.md)

> - Toolchains: rustc 1.99.1, python 3.11.2, tiktoken (PyPI) 0.14.0, node 22.23.4, go 1.26.0, tiktoken (npm) 1.0.22, gpt-tokenizer (npm) 4.1.0, js-tiktoken (npm) 1.0.21
>
> — [github.com/s3bastiankoch/tiktoken-fast/blob/b13af4b8ffdbe5b11fd9b70…](https://github.com/s3bastiankoch/tiktoken-fast/blob/b13af4b8ffdbe5b11fd9b70392f614b93e28932b/bench/results/2026-10-26-c3-standard-4-a70b9ff/summary.md)

> | JavaScript | tiktoken 1.0.22 (npm) | **7.66x** [7.60, 7.71] | **6.37x** [6.36, 6.39] | **11.87x** [11.75, 11.99] | 4.64x o200k chat-512B | 0 of 32 |
>
> — [github.com/s3bastiankoch/tiktoken-fast/blob/b13af4b8ffdbe5b11fd9b70…](https://github.com/s3bastiankoch/tiktoken-fast/blob/b13af4b8ffdbe5b11fd9b70392f614b93e28932b/bench/results/2026-10-26-c3-standard-4-a70b9ff/summary.md)

> | JavaScript | gpt-tokenizer 4.1.0 | **10.24x** [10.14, 10.32] | **11.44x** [11.36, 11.52] | **3.13x** [3.10, 3.16] | 3.37x o200k td-code-files | 0 of 32 |
>
> — [github.com/s3bastiankoch/tiktoken-fast/blob/b13af4b8ffdbe5b11fd9b70…](https://github.com/s3bastiankoch/tiktoken-fast/blob/b13af4b8ffdbe5b11fd9b70392f614b93e28932b/bench/results/2026-10-26-c3-standard-4-a70b9ff/summary.md)

> - Every library is built with default compiler flags, as a user installing it   gets it: no `target-cpu=native` anywhere.
>
> — [github.com/s3bastiankoch/tiktoken-fast/blob/b13af4b8ffdbe5b11fd9b70…](https://github.com/s3bastiankoch/tiktoken-fast/blob/b13af4b8ffdbe5b11fd9b70392f614b93e28932b/docs/benchmarks.md)

> - **New text**: each document encoded once per round. Libraries with caches   (tiktoken-fast, gpt-tokenizer) start each round empty and keep what they   learn across that round's documents, as a server does.
>
> — [github.com/s3bastiankoch/tiktoken-fast/blob/b13af4b8ffdbe5b11fd9b70…](https://github.com/s3bastiankoch/tiktoken-fast/blob/b13af4b8ffdbe5b11fd9b70392f614b93e28932b/docs/benchmarks.md)

> bench/setup-debian.sh      # pinned toolchains, about 10 minutes
>
> — [github.com/s3bastiankoch/tiktoken-fast/blob/b13af4b8ffdbe5b11fd9b70…](https://github.com/s3bastiankoch/tiktoken-fast/blob/b13af4b8ffdbe5b11fd9b70392f614b93e28932b/docs/benchmarks.md)

</details>
