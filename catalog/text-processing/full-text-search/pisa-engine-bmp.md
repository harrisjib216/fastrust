# BMP (Block-Max Pruning for learned sparse retrieval)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Full-text search](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust, with Python bindings` · `Apache-2.0` · 🟢 active

> Block-max pruning query engine for learned sparse retrieval (SPLADE, uniCOIL); 1.9-58.5x faster than PISA's MaxScore/BMW and other exact methods in the SIGIR 2024 paper.

| | |
|---|---|
| **Beats** | PISA's MaxScore and BlockMax-WAND (C++), and the IOQP, Anytime and Clipping reference implementations, on the same learned sparse indexes |
| **Claimed result** | Exact retrieval query time (ms), SPLADE k=10: MaxScore 120.6 (11.5x), BMW 614.2 (58.5x), IOQP 79.1 (7.5x), Anytime 80.6 (7.7x) vs BMP 10.5 (b=32). ESPLADE k=1000: Anytime 20.8 (1.9x) vs BMP 10.9 (b=8). uniCOIL k=10: MaxScore 14.5 (5.8x) vs BMP 2.5 |
| **Workload** | Safe (exact) top-k query processing over MS MARCO passage indexes from SPLADE, ESPLADE and uniCOIL, k = 10, 100 and 1000, MS MARCO dev queries |
| **Metric** | mean query time (ms) |
| **Hardware** | Dual 2.8 GHz Intel Xeon CPUs, 512 GiB RAM, single thread |
| **OS** | Linux |
| **Toolchain** | rustc 1.77, default release profile |
| **Measured** | 2024 |
| **Last commit** | 2026-10-16 |
| **Platforms** | Builds with Rust nightly (pinned in rust-toolchain.toml); Python wheels on PyPI |
| **Install** | pip install bmp, or build the ciff2bmp and search binaries with cargo |
| **Links** | [repository](https://github.com/pisa-engine/BMP) · [documentation](https://pypi.org/project/bmp/) · [benchmark](https://arxiv.org/html/2405.01117v1) |

## Verdict

In the SIGIR 2024 paper's single-threaded, in-memory runs on MS MARCO, exact top-k retrieval with BMP is faster than every baseline in every column of Table 2: from 1.9x over the best baseline (Anytime, ESPLADE, k=1000) to 58.5x over BlockMax-WAND (SPLADE, k=10). On SPLADE at k=10, PISA's MaxScore takes 120.6 ms per query against 10.5 ms for BMP. The paper's authors wrote BMP, but the code, toolchain and hardware are published and the baselines are established C++ and Rust implementations.

**Why tier A:** Peer-reviewed paper with public code, rustc 1.77 release profile, and the machine stated (dual 2.8 GHz Xeon, 512 GiB RAM, single thread).

## Use it when

- You serve SPLADE or uniCOIL style learned sparse retrieval from an inverted index
- You want exact top-k with lower latency, or a tunable approximate mode

## Skip it when

- Classic BM25 keyword search in Lucene-based systems: BMP needs 8-bit quantized impacts in CIFF format
- You need a full search server with updates; BMP builds static indexes

## How it is fast

Documents are grouped into small consecutive blocks with a block-max score per term; per query, block upper bounds are summed, blocks are sorted by bound and scored from a forward index only until the safe early-termination threshold is reached, which suits the long queries and small vocabularies of learned sparse models.

## What it costs

- Needs a forward index plus a block-max index (about 1-5 GB extra for SPLADE depending on block size)

## Problems with the evidence

- 2024 paper numbers from the tool's authors
- Ratios in Table 2 compare each baseline to the best BMP block size for that column
- Single-threaded, in-memory only
- The repository now builds on nightly Rust; the paper used rustc 1.77

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> Table 2. Query times (in ms) of different exact query processing strategies for k = 10,100 , 1000
>
> — [arxiv.org/html/2405.01117v1](https://arxiv.org/html/2405.01117v1)

> MaxScore 120.6 (11.5x) 152.8 (9.6x) 193.8 (7.0x) 13.6 (5.9x) 19.2 (4.2x) 28.2 (2.6x) 14.5 (5.8x) 19.5 (4.1x) 28.8 (2.9)
>
> — [arxiv.org/html/2405.01117v1](https://arxiv.org/html/2405.01117v1)

> BMW 614.2 (58.5x) 658.7 (41.4x) 686.7 (24.9x)
>
> — [arxiv.org/html/2405.01117v1](https://arxiv.org/html/2405.01117v1)

> IOQP 79.1 (7.5x) 80.2 (5.0x) 80.8 (2.9x)
>
> — [arxiv.org/html/2405.01117v1](https://arxiv.org/html/2405.01117v1)

> Anytime 80.6 (7.7x) 114.0 (7.2x) 163.1 (5.9x) 8.2 (3.6x) 12.6 (2.7x) 20.8 (1.9x) 8.3 (3.3x) 12.4 (2.6x) 19.4 (2.0x)
>
> — [arxiv.org/html/2405.01117v1](https://arxiv.org/html/2405.01117v1)

> BMP b = 32 b=32 10.5 23.1 (1.5x) 66.9 (2.4x) 2.3 6.6 (1.4x) 26.4 (2.4x) 2.5 6.1 (1.3x) 21.1 (2.1x)
>
> — [arxiv.org/html/2405.01117v1](https://arxiv.org/html/2405.01117v1)

> b = 8 b=8 15.0 (x1.4) 16.9 (1.1x) 27.6 4.2 (1.8x) 5.1 (1.1x) 10.9 5.0 (2.0x) 5.7 (1.2x) 9.9
>
> — [arxiv.org/html/2405.01117v1](https://arxiv.org/html/2405.01117v1)

> The experiments were carried out in memory, utilizing a single thread on a Linux system equipped with dual 2.8 GHz Intel Xeon CPUs and 512 GiB of RAM.
>
> — [arxiv.org/html/2405.01117v1](https://arxiv.org/html/2405.01117v1)

> BMP is written in Rust, and was compiled with rustc 1.77 using -O3 optimization as per the default release profile.
>
> — [arxiv.org/html/2405.01117v1](https://arxiv.org/html/2405.01117v1)

> We run MaxScore ( Turtle and Flood, 1995 ) and BMW ( Ding and Suel, 2011 ) using PISA
>
> — [arxiv.org/html/2405.01117v1](https://arxiv.org/html/2405.01117v1)

> **One requirement for BMP to work correctly is that the impact scores of the CIFF files have to be quantized to 8 bits.
>
> — [github.com/pisa-engine/BMP/blob/67ad8c683fbc0c30145d1ee42c1dffbed8b…](https://github.com/pisa-engine/BMP/blob/67ad8c683fbc0c30145d1ee42c1dffbed8b12332/README.md)

</details>
