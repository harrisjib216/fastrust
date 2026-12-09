# dynars (LS-DYNA keyword file parser in Rust for Python)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (PyO3 bindings, rayon, mmap)` · `MIT` · 🟢 active

> Rust LS-DYNA keyword-deck reader and writer for Python; 130-180x faster than Ansys pyDYNA at reading and about 26x at writing large decks in its own head-to-head.

| | |
|---|---|
| **Beats** | pyDYNA 0.12.1 (ansys-dyna-core, Ansys's pure-Python and pandas keyword-file library) |
| **Claimed result** | 1 M entities: Read *NODE 22 ms vs 2.9 s (~130x); *ELEMENT_SHELL 24 ms vs 3.6 s (~150x); root + 8 *INCLUDE 20 ms vs 2.6 s (~130x); author a *NODE deck 50 ms vs 1.3 s (~26x). README headline: reading '100-200x faster', authoring 'about 25x'. CSV at 5 M: nodes 173.3x, connectivity 180.0x; at 10,000: nodes 56.9x, include-tree 41.9x, author 9.5x. |
| **Workload** | Reading node coordinates and shell connectivity from LS-DYNA .k keyword decks into NumPy arrays, following *INCLUDE files, and authoring a *NODE deck from arrays, at 10k to 5M entities |
| **Metric** | Wall-clock time (s) |
| **Hardware** | 10-core Apple Silicon machine |
| **OS** | macOS |
| **Measured** | 2026-08-02 |
| **Last commit** | 2026-08-14 |
| **Platforms** | CPython wheels on PyPI; Rust crate and CLI |
| **Install** | pip install dynars |
| **Links** | [repository](https://github.com/osullivryan/dynars) · [documentation](https://docs.rs/dynars) · [benchmark](https://github.com/osullivryan/dynars/blob/c759459f00571f1b350889347d93051bfaaae247/README.md) |

## Verdict

Same machine and decks, both sides going between NumPy arrays and a deck: at 1 M entities dynars reads *NODE in 22 ms against 2.9 s and *ELEMENT_SHELL in 24 ms against 3.6 s, and writes a *NODE deck 26x faster; the committed CSV shows the gap widening to 173-180x at 5 M. The README itself notes that pyDYNA builds a pandas DataFrame per keyword, that the *INCLUDE row runs against a loader written over pyDYNA, and the ratios are smaller on small decks (42-57x at 10,000 entities, authoring 9.5x).

**Why tier C:** First-party comparison script (examples/compare_pydyna.py) and raw CSV in the repository; the machine is only a 10-core Apple Silicon system and no Python or rustc versions are given.

## Use it when

- Pulling node, element or field data out of large LS-DYNA decks into NumPy
- Generating large meshes as keyword files from arrays

## Skip it when

- You need pyDYNA's full deck-authoring object model or its Ansys integrations
- Small decks, where the gap is 10-60x on sub-100 ms operations

## How it is fast

Decks are memory-mapped and indexed by keyword without copying, the fixed-width cards are parsed in parallel over line-aligned chunks with rayon and lexical, and results land directly in NumPy arrays, instead of pyDYNA building a pandas DataFrame per keyword in Python.

## What it costs

- Different API from pyDYNA
- Binary wheel dependency

## Problems with the evidence

- The *INCLUDE comparison uses a recursive loader written over pyDYNA, which doesn't follow includes itself
- dynars parses in parallel; pyDYNA is single-threaded pandas
- Machine described only as 10-core Apple Silicon

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-09</summary>

> Reading a deck runs **100-200x faster than [pyDYNA](https://github.com/ansys/pydyna)**, and authoring one runs about 25x faster.
>
> — [github.com/osullivryan/dynars/blob/c759459f00571f1b350889347d93051b…](https://github.com/osullivryan/dynars/blob/c759459f00571f1b350889347d93051bfaaae247/README.md)

> Same machine, same decks, both going between arrays and a deck (pyDYNA 0.12.1):
>
> — [github.com/osullivryan/dynars/blob/c759459f00571f1b350889347d93051b…](https://github.com/osullivryan/dynars/blob/c759459f00571f1b350889347d93051bfaaae247/README.md)

> | Read `*NODE` into `(N, 3)` coords | 22 ms | 2.9 s | **~130x** |
>
> — [github.com/osullivryan/dynars/blob/c759459f00571f1b350889347d93051b…](https://github.com/osullivryan/dynars/blob/c759459f00571f1b350889347d93051bfaaae247/README.md)

> | Read `*ELEMENT_SHELL` into `(M, 4)` connectivity | 24 ms | 3.6 s | **~150x** |
>
> — [github.com/osullivryan/dynars/blob/c759459f00571f1b350889347d93051b…](https://github.com/osullivryan/dynars/blob/c759459f00571f1b350889347d93051bfaaae247/README.md)

> | Root + 8 `*INCLUDE` into all node coords | 20 ms | 2.6 s | **~130x** |
>
> — [github.com/osullivryan/dynars/blob/c759459f00571f1b350889347d93051b…](https://github.com/osullivryan/dynars/blob/c759459f00571f1b350889347d93051bfaaae247/README.md)

> | Author a `*NODE` deck and write `.k` | 50 ms | 1.3 s | **~26x** |
>
> — [github.com/osullivryan/dynars/blob/c759459f00571f1b350889347d93051b…](https://github.com/osullivryan/dynars/blob/c759459f00571f1b350889347d93051bfaaae247/README.md)

> And it doesn't follow `*INCLUDE`, so that row compares dynars' native `parse_deck` against a recursive loader written over pyDYNA.
>
> — [github.com/osullivryan/dynars/blob/c759459f00571f1b350889347d93051b…](https://github.com/osullivryan/dynars/blob/c759459f00571f1b350889347d93051bfaaae247/README.md)

> Measured on a 10-core Apple Silicon machine, 386 MB single-file deck, warm cache.
>
> — [github.com/osullivryan/dynars/blob/c759459f00571f1b350889347d93051b…](https://github.com/osullivryan/dynars/blob/c759459f00571f1b350889347d93051bfaaae247/README.md)

> nodes,5000000,0.104275,18.066270,173.3
>
> — [github.com/osullivryan/dynars/blob/c759459f00571f1b350889347d93051b…](https://github.com/osullivryan/dynars/blob/c759459f00571f1b350889347d93051bfaaae247/assets/bench_pydyna.csv)

> connectivity,5000000,0.112968,20.328876,180.0
>
> — [github.com/osullivryan/dynars/blob/c759459f00571f1b350889347d93051b…](https://github.com/osullivryan/dynars/blob/c759459f00571f1b350889347d93051bfaaae247/assets/bench_pydyna.csv)

> nodes,10000,0.000556,0.031675,56.9
>
> — [github.com/osullivryan/dynars/blob/c759459f00571f1b350889347d93051b…](https://github.com/osullivryan/dynars/blob/c759459f00571f1b350889347d93051bfaaae247/assets/bench_pydyna.csv)

> include-tree,10000,0.000691,0.028921,41.9
>
> — [github.com/osullivryan/dynars/blob/c759459f00571f1b350889347d93051b…](https://github.com/osullivryan/dynars/blob/c759459f00571f1b350889347d93051bfaaae247/assets/bench_pydyna.csv)

> author,10000,0.001534,0.014598,9.5
>
> — [github.com/osullivryan/dynars/blob/c759459f00571f1b350889347d93051b…](https://github.com/osullivryan/dynars/blob/c759459f00571f1b350889347d93051bfaaae247/assets/bench_pydyna.csv)

</details>
