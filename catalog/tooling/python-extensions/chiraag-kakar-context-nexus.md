# context-nexus (agentic RAG SDK with a Rust core)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier D** (directional only) · ❌ Doesn't hold up · Open source · `Rust (PyO3) + Python` · `MIT` · 🟡 stale

> An agentic RAG SDK whose '2-10x' / '10-100x' Rust speedups are rounded claims not backed by its own benchmark script.

| | |
|---|---|
| **Beats** | The package's pure-Python fallbacks (a 10-line string-slicing chunker in the benchmark script) and a FAISS vector-only search |
| **Claimed result** | Rust ~2-5ms vs Python ~10-20ms per 800KB ('2-10x faster'); README feature table: 'Rust core for 10-100x speedup' |
| **Workload** | Chunking an ~800 KB text into 1000-character chunks with 100-character overlap |
| **Metric** | mean wall time over 100 calls (time.time) |
| **Last commit** | 2026-01-16 |
| **Platforms** | Wheels for Linux x86_64/ARM64, macOS, Windows |
| **Install** | pip install context-nexus |
| **Links** | [repository](https://github.com/chiraag-kakar/context-nexus) · [documentation](https://pypi.org/project/context-nexus/) · [benchmark](https://github.com/chiraag-kakar/context-nexus/blob/76dbc30988f82e5f29e33cffe8a799f40f54886e/examples/05_benchmark.py) |

## Verdict

The Rust-vs-Python table gives rounded ranges ('~2-5ms', '~10-20ms', '2-10x faster') with no committed output, and the feature table says '10-100x'. The only Rust-vs-Python timing in the repo chunks an 800 KB string with a plain slicing loop as the Python side; that loop does about 890 slices, and our run of a copy of it took about 0.3 ms on CPython 3.13 (4-vCPU container), roughly 30-70x faster than the README's '~10-20ms' Python figure, while the Rust side also finds sentence breaks and returns 890 new strings. The 29% / 88% search-latency gains are hybrid retrieval vs a FAISS baseline, not Rust vs Python. The blog's 10-20x table has no code behind it.

**Why tier D:** First-party approximations with no hardware, versions or committed results; the cited script does not reproduce the stated Python time.

## Use it when

- You want its hybrid vector + graph retrieval and tracing, not for Rust speed

## Skip it when

- You are choosing it for Rust speedups: the published numbers are not measured

## How it is fast

Chunking, token counting, vector scoring, RRF fusion and graph traversal have Rust implementations exposed through a PyO3 _core module.

## What it costs

- Rust and Python chunkers produce different chunk boundaries (the Rust one prefers sentence and word breaks)

## Problems with the evidence

- No committed benchmark output; the Python fallback in the script is a string-slicing loop that is already sub-millisecond

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> | Rust (native) | ~2-5ms | ~400 MB/sec | 2-10x faster | | Python (fallback) | ~10-20ms | ~80 MB/sec | Baseline |
>
> — [github.com/chiraag-kakar/context-nexus/blob/76dbc30988f82e5f29e33cf…](https://github.com/chiraag-kakar/context-nexus/blob/76dbc30988f82e5f29e33cffe8a799f40f54886e/README.md)

> | Python is slow for hot paths | ❌ Pure Python | ✅ Rust core for 10-100x speedup |
>
> — [github.com/chiraag-kakar/context-nexus/blob/76dbc30988f82e5f29e33cf…](https://github.com/chiraag-kakar/context-nexus/blob/76dbc30988f82e5f29e33cffe8a799f40f54886e/README.md)

> | Search latency (avg) | 0.07ms | 0.05ms | 29% faster |
>
> — [github.com/chiraag-kakar/context-nexus/blob/76dbc30988f82e5f29e33cf…](https://github.com/chiraag-kakar/context-nexus/blob/76dbc30988f82e5f29e33cffe8a799f40f54886e/README.md)

>     def python_chunk_text(text: str, chunk_size: int, overlap: int) -> list:         chunks = []         start = 0         while start < len(text):             end = min(start + chunk_size, len(text))             chunks.append(text[start:end])
>
> — [github.com/chiraag-kakar/context-nexus/blob/76dbc30988f82e5f29e33cf…](https://github.com/chiraag-kakar/context-nexus/blob/76dbc30988f82e5f29e33cffe8a799f40f54886e/examples/05_benchmark.py)

> """ * 1000  # ~800 chars * 1000 = 800,000 chars
>
> — [github.com/chiraag-kakar/context-nexus/blob/76dbc30988f82e5f29e33cf…](https://github.com/chiraag-kakar/context-nexus/blob/76dbc30988f82e5f29e33cffe8a799f40f54886e/examples/05_benchmark.py)

> Token counting      450ms       45ms        10x
>
> — [github.com/chiraag-kakar/context-nexus/blob/76dbc30988f82e5f29e33cf…](https://github.com/chiraag-kakar/context-nexus/blob/76dbc30988f82e5f29e33cffe8a799f40f54886e/docs/blog.md)

</details>
