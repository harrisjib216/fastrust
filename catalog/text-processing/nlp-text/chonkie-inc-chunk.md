# chunk (formerly memchunk; delimiter-based text chunking)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Language detection, tokenization, spelling and hyphenation](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Size-targeted text chunker that cuts at the last delimiter before each target; fast because it skips most bytes, so its "1 TB/s" is not real throughput.

| | |
|---|---|
| **Beats** | text-splitter (Rust) and kiru, plus the Python chunkers of LangChain, semchunk and LlamaIndex |
| **Claimed result** | Time to chunk with the default delimiters, Apple M3 MacBook Air. enwik8 (100 MB): 4 KB chunks 526 µs ("190 GB/s"), 16 KB 147 µs ("680 GB/s"), 32 KB 59 µs ("1.7 TB/s"). enwik9 (1 GB): 4 KB 20.1 ms ("50 GB/s"), 16 KB 4.7 ms ("215 GB/s"), 32 KB 1.0 ms ("1 TB/s"). README: "the fastest text chunking library — up to 1 TB/s throughput". The comparison chart (4 KB chunks on enwik8) labels kiru 36x slower, LangChain 469x, semchunk 12615x, LlamaIndex 46857x and text-splitter 96471x slower, with no table of times behind it. |
| **Workload** | Split enwik8 (100 MB) and enwik9 (1 GB) into chunks of about 4, 16 or 32 KB, cutting at the last newline, period or question mark before each target size, and collect the slices into a Vec. |
| **Metric** | throughput |
| **Hardware** | Apple M3 MacBook Air |
| **OS** | macOS |
| **Toolchain** | criterion benchmarks (cargo bench); rustc version not stated |
| **Measured** | 2025-12 |
| **Last commit** | 2026-11-19 |
| **Platforms** | Any Rust target; Python bindings through the chonkie package |
| **Install** | cargo add chunk |
| **Links** | [repository](https://github.com/chonkie-inc/chunk) · [documentation](https://docs.rs/chunk) · [benchmark](https://github.com/chonkie-inc/chunk/blob/0d89113ad37ccefde70e7115918d61c9d11eea21/benches/README.md) |

## Verdict

The "up to 1 TB/s throughput" is input size divided by time, but the chunker jumps ahead by the target size and searches backwards only to the nearest delimiter, so it reads a small fraction of the text; 1 GB in 1.0 ms is not a rate at which any laptop reads memory. The cross-library lead (36x kiru, 96471x text-splitter) is shown only in a chart, and the rivals do different work: text-splitter segments by Unicode sentence and word boundaries, and kiru's benchmark copies the 100 MB input inside the timed loop.

**Why tier C:** First-party. The criterion benchmarks are in the repository, the inputs (enwik8, enwik9) are public and the machine is named, but the cross-library figures exist only as labels on a chart (readable in its SVG source), with no times behind them, and the rustc version is not stated.

## Use it when

- Pre-splitting large text for embedding or RAG pipelines where a cut at the last newline or full stop before N bytes is good enough
- You need byte-level chunking with zero copies: chunks are slices of the input

## Skip it when

- You need token-count limits, sentence segmentation or recursive semantic splitting, which text-splitter, semchunk and LangChain do and this does not
- Your text has no delimiters within a window, where it falls back to a hard cut at the target size unless forward_fallback is enabled

## How it is fast

For each chunk it jumps to start + target size and runs memchr's memrchr (up to three delimiter bytes, or a lookup table for more) backwards over that window, stopping at the first delimiter it meets. Bytes between the previous cut and the last delimiter are never examined, so the work per chunk is proportional to the distance from the target back to a delimiter, not to the chunk size.

## What it costs

- Boundaries are only single bytes or byte patterns; no Unicode sentence rules or tokenizer awareness
- Chunks can exceed or fall short of the target, depending on where delimiters fall

## Problems with the evidence

- The throughput figures divide the whole input size by time; the code reads only the bytes between each target and the delimiter before it
- The comparison with other libraries is a chart only (generated 2025-12-22, per the SVG metadata), with no table of times
- benches/kiru.rs clones the 100 MB string inside the timed closure, which inflates kiru's time
- The competitors do more work: Unicode sentence segmentation (text-splitter) or token-aware splitting (semchunk, LlamaIndex)
- No date for the benches/README.md table and no rustc version; no independent benchmark found

## Evidence

<details>
<summary>20 quotes from the sources, checked 2026-12-08</summary>

> | 4KB | 526 µs | 190 GB/s | | 16KB | 147 µs | 680 GB/s | | 32KB | 59 µs | 1.7 TB/s |
>
> — [github.com/chonkie-inc/chunk/blob/0d89113ad37ccefde70e7115918d61c9d…](https://github.com/chonkie-inc/chunk/blob/0d89113ad37ccefde70e7115918d61c9d11eea21/benches/README.md)

> | 4KB | 20.1 ms | 50 GB/s | | 16KB | 4.7 ms | 215 GB/s | | 32KB | 1.0 ms | 1 TB/s |
>
> — [github.com/chonkie-inc/chunk/blob/0d89113ad37ccefde70e7115918d61c9d…](https://github.com/chonkie-inc/chunk/blob/0d89113ad37ccefde70e7115918d61c9d11eea21/benches/README.md)

> All benchmarks were taken on a Apple M3 MacBook Air.
>
> — [github.com/chonkie-inc/chunk/blob/0d89113ad37ccefde70e7115918d61c9d…](https://github.com/chonkie-inc/chunk/blob/0d89113ad37ccefde70e7115918d61c9d11eea21/benches/README.md)

> ## Results (enwik8 — 100MB)
>
> — [github.com/chonkie-inc/chunk/blob/0d89113ad37ccefde70e7115918d61c9d…](https://github.com/chonkie-inc/chunk/blob/0d89113ad37ccefde70e7115918d61c9d11eea21/benches/README.md)

> ## Results (enwik9 — 1GB)
>
> — [github.com/chonkie-inc/chunk/blob/0d89113ad37ccefde70e7115918d61c9d…](https://github.com/chonkie-inc/chunk/blob/0d89113ad37ccefde70e7115918d61c9d11eea21/benches/README.md)

> the fastest text chunking library — up to 1 TB/s throughput
>
> — [github.com/chonkie-inc/chunk/blob/0d89113ad37ccefde70e7115918d61c9d…](https://github.com/chonkie-inc/chunk/blob/0d89113ad37ccefde70e7115918d61c9d11eea21/README.md)

> <img src="assets/benchmark.png" alt="Benchmark comparison" width="700">
>
> — [github.com/chonkie-inc/chunk/blob/0d89113ad37ccefde70e7115918d61c9d…](https://github.com/chonkie-inc/chunk/blob/0d89113ad37ccefde70e7115918d61c9d11eea21/README.md)

> <!-- 36x slower -->
>
> — [github.com/chonkie-inc/chunk/blob/0d89113ad37ccefde70e7115918d61c9d…](https://github.com/chonkie-inc/chunk/blob/0d89113ad37ccefde70e7115918d61c9d11eea21/assets/benchmark.svg)

> <!-- 469x slower -->
>
> — [github.com/chonkie-inc/chunk/blob/0d89113ad37ccefde70e7115918d61c9d…](https://github.com/chonkie-inc/chunk/blob/0d89113ad37ccefde70e7115918d61c9d11eea21/assets/benchmark.svg)

> <!-- 12615x slower -->
>
> — [github.com/chonkie-inc/chunk/blob/0d89113ad37ccefde70e7115918d61c9d…](https://github.com/chonkie-inc/chunk/blob/0d89113ad37ccefde70e7115918d61c9d11eea21/assets/benchmark.svg)

> <!-- 46857x slower -->
>
> — [github.com/chonkie-inc/chunk/blob/0d89113ad37ccefde70e7115918d61c9d…](https://github.com/chonkie-inc/chunk/blob/0d89113ad37ccefde70e7115918d61c9d11eea21/assets/benchmark.svg)

> <!-- 96471x slower -->
>
> — [github.com/chonkie-inc/chunk/blob/0d89113ad37ccefde70e7115918d61c9d…](https://github.com/chonkie-inc/chunk/blob/0d89113ad37ccefde70e7115918d61c9d11eea21/assets/benchmark.svg)

> <!-- Speed in GB/s, enwik8 100MB, 4KB chunks, Apple M3 -->
>
> — [github.com/chonkie-inc/chunk/blob/0d89113ad37ccefde70e7115918d61c9d…](https://github.com/chonkie-inc/chunk/blob/0d89113ad37ccefde70e7115918d61c9d11eea21/assets/benchmark.svg)

> <dc:date>2025-12-22T00:59:01.962775</dc:date>
>
> — [github.com/chonkie-inc/chunk/blob/0d89113ad37ccefde70e7115918d61c9d…](https://github.com/chonkie-inc/chunk/blob/0d89113ad37ccefde70e7115918d61c9d11eea21/assets/benchmark.svg)

> group.throughput(Throughput::Bytes(text.len() as u64));
>
> — [github.com/chonkie-inc/chunk/blob/0d89113ad37ccefde70e7115918d61c9d…](https://github.com/chonkie-inc/chunk/blob/0d89113ad37ccefde70e7115918d61c9d11eea21/benches/chunk.rs)

> let chunks: Vec<_> = chunk(black_box(&text)).size(4096).collect();
>
> — [github.com/chonkie-inc/chunk/blob/0d89113ad37ccefde70e7115918d61c9d…](https://github.com/chonkie-inc/chunk/blob/0d89113ad37ccefde70e7115918d61c9d11eea21/benches/chunk.rs)

> .chunk_string(black_box(text.clone()))
>
> — [github.com/chonkie-inc/chunk/blob/0d89113ad37ccefde70e7115918d61c9d…](https://github.com/chonkie-inc/chunk/blob/0d89113ad37ccefde70e7115918d61c9d11eea21/benches/kiru.rs)

> let end = self.pos + self.target_size;
>
> — [github.com/chonkie-inc/chunk/blob/0d89113ad37ccefde70e7115918d61c9d…](https://github.com/chonkie-inc/chunk/blob/0d89113ad37ccefde70e7115918d61c9d11eea21/src/chunk.rs)

> 3 => memchr::memrchr3(delimiters[0], delimiters[1], delimiters[2], window),
>
> — [github.com/chonkie-inc/chunk/blob/0d89113ad37ccefde70e7115918d61c9d…](https://github.com/chonkie-inc/chunk/blob/0d89113ad37ccefde70e7115918d61c9d11eea21/src/delim.rs)

> // Backward search
>
> — [github.com/chonkie-inc/chunk/blob/0d89113ad37ccefde70e7115918d61c9d…](https://github.com/chonkie-inc/chunk/blob/0d89113ad37ccefde70e7115918d61c9d11eea21/src/delim.rs)

</details>
