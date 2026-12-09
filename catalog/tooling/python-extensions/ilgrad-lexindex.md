# lexindex (compact string-to-id indexes for Python, against marisa-trie)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust core (fst, perfect hashing) with PyO3 Python bindings and a C ABI` · `MIT` · 🟢 active

> Rust string-to-id indexes for Python whose default dictionary is smaller than marisa-trie at every setting and answers lookups about 1.5x faster, building 3.5x faster.

| | |
|---|---|
| **Beats** | marisa-trie 1.4.1, the usual compact static trie for Python string-to-id maps (default, smallest and huge-cache settings), with DAWG, datrie and the builtin dict alongside |
| **Claimed result** | 479 823 words: DictIndex (default) 2.62 B/key, 292 ns/lookup; marisa-trie default 2.98 B/key, 439 ns; marisa-trie huge cache 3.07 B/key, 413 ns; marisa-trie smallest 2.96 B/key, 455 ns; builtin dict 281 ns. CompactHashIndex 1.24 B/key, 70 ns (probabilistic membership, 2.4× below marisa-trie). Build: DictIndex 66 ms vs marisa-trie 233–236. prefix_count: 380 ns vs marisa-trie 118 176. Python call floor 44 ns |
| **Workload** | Building and querying an index over /usr/share/dict/words (479,823 words, 9.3 B/key raw): serialised size, and 100,000 shuffled exact lookups through Python, half of them near-miss non-members |
| **Metric** | serialised bytes per key; nanoseconds per exact lookup through Python (including a measured 44 ns call floor); build time |
| **Hardware** | AMD Ryzen 7 5800HS (16 threads) |
| **OS** | Linux 7.2.15 (Fedora 44) |
| **Toolchain** | Python 3.14.8, rustc 1.99.1; lexindex 4.5.3; marisa-trie 1.4.1, dawg2 0.13.3, datrie 0.8.3 |
| **Measured** | 2026-11-05 |
| **Last commit** | 2026-11-19 |
| **Platforms** | CPython 3.11+ wheels (including free-threaded 3.14t), Rust crate, C ABI |
| **Install** | pip install lexindex (or cargo add lexindex) |
| **Links** | [repository](https://github.com/ilgrad/lexindex) · [documentation](https://ilgrad.github.io/lexindex/) · [benchmark](https://github.com/ilgrad/lexindex/blob/f07720fa335bb9dd323cc9d8436e97802c35576d/README.md) |

## Verdict

On 479,823 English words through Python, the default DictIndex is 2.62 bytes a key against marisa-trie's 2.96-3.07 at every setting, answers an exact lookup in 292 ns against 413-455 ns (about 1.5x against marisa's default, derived from page data) and builds in 66 ms against 233-236 ms, while also offering range and reverse lookup. The margins are modest, every timing includes a measured 44 ns Python call floor, and the README notes that the size ranking against marisa-trie reverses on some corpora.

**Why tier A:** First-party, but the comparison script and raw JSON (every sample, CPU, kernel, rustc, Python, competitor versions and load average) are published and the table is generated from them; marisa-trie is shown at three settings.

## Use it when

- You hold a large, static vocabulary or catalogue of names in Python and want it small, memory-mapped and fast to query
- You need prefix counts, ranges or reverse id-to-key lookups that marisa-trie answers slowly or not at all

## Skip it when

- Your keys change often: the indexes are build-once and immutable
- A plain dict fits in memory: it answered lookups in 281 ns, about as fast as DictIndex

## How it is fast

DictIndex front-codes the sorted keys in blocks of 256 with per-shard symbol tables or packed alphabets over a mined phrase dictionary, so a lookup is a binary search over block heads plus a short decode; prefix counts are two order lookups instead of enumerating matches. The hash variants add an in-crate minimal perfect hash and fingerprints, storing no keys at all for CompactHashIndex. Blobs are flat and memory-mappable.

## What it costs

- Several index types with different query sets; the faster hash variants give up ordering or exact rejection of non-members
- CompactHashIndex has false positives by design and an unseeded hash, so it is not adversary-safe

## Problems with the evidence

- One word list on one laptop CPU for the table; the README says the size ranking against marisa-trie reverses with how much keys share
- Measured on lexindex 4.5.3; the current release is 5.0.0
- The 4.0-8.6x claims against XCDAT are a separate Rust/C++ harness, not this Python comparison

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> | **lexindex `DictIndex` (256 per block, default)** | ✅ | ✅ | — | ✅ | ✅ | ✅ | **2.62** | 292 | | `marisa-trie` (4 tries, tiny cache — its smallest here) | ✅ | — | — | ✅ | ✅ | ✅ | 2.96 | 455 | | `marisa-trie` (default) | ✅ | — | — | ✅ | ✅ | ✅ | 2.98 | 439 | | `marisa-trie` (huge cache) | ✅ | — | — | ✅ | ✅ | ✅ | 3.07 | 413 |
>
> — [github.com/ilgrad/lexindex/blob/f07720fa335bb9dd323cc9d8436e97802c3…](https://github.com/ilgrad/lexindex/blob/f07720fa335bb9dd323cc9d8436e97802c35576d/README.md)

> | **lexindex `CompactHashIndex` (fp=1)** | — | — | — | — | probabilistic | ✅ | **1.24** | **70** |
>
> — [github.com/ilgrad/lexindex/blob/f07720fa335bb9dd323cc9d8436e97802c3…](https://github.com/ilgrad/lexindex/blob/f07720fa335bb9dd323cc9d8436e97802c35576d/README.md)

> | builtin `dict` | — | — | — | — | ✅ | — | — (in RAM only) | 281 |
>
> — [github.com/ilgrad/lexindex/blob/f07720fa335bb9dd323cc9d8436e97802c3…](https://github.com/ilgrad/lexindex/blob/f07720fa335bb9dd323cc9d8436e97802c35576d/README.md)

> `python bench/compare.py` on `/usr/share/dict/words` (479 823 words, 9.3 B/key raw).
>
> — [github.com/ilgrad/lexindex/blob/f07720fa335bb9dd323cc9d8436e97802c3…](https://github.com/ilgrad/lexindex/blob/f07720fa335bb9dd323cc9d8436e97802c35576d/README.md)

> Every row pays a **44 ns** call boundary
>
> — [github.com/ilgrad/lexindex/blob/f07720fa335bb9dd323cc9d8436e97802c3…](https://github.com/ilgrad/lexindex/blob/f07720fa335bb9dd323cc9d8436e97802c35576d/README.md)

> it builds in 66 ms against `marisa-trie`'s 233–236
>
> — [github.com/ilgrad/lexindex/blob/f07720fa335bb9dd323cc9d8436e97802c3…](https://github.com/ilgrad/lexindex/blob/f07720fa335bb9dd323cc9d8436e97802c35576d/README.md)

> so `prefix_count` is two order lookups — **380 ns where `marisa-trie`   must enumerate every match to count it (118 176)**.
>
> — [github.com/ilgrad/lexindex/blob/f07720fa335bb9dd323cc9d8436e97802c3…](https://github.com/ilgrad/lexindex/blob/f07720fa335bb9dd323cc9d8436e97802c35576d/README.md)

> 2.4× below `marisa-trie` at the default 8-bit fingerprint
>
> — [github.com/ilgrad/lexindex/blob/f07720fa335bb9dd323cc9d8436e97802c3…](https://github.com/ilgrad/lexindex/blob/f07720fa335bb9dd323cc9d8436e97802c35576d/README.md)

> AMD Ryzen 7 5800HS with Radeon Graphics
>
> — [github.com/ilgrad/lexindex/blob/f07720fa335bb9dd323cc9d8436e97802c3…](https://github.com/ilgrad/lexindex/blob/f07720fa335bb9dd323cc9d8436e97802c35576d/bench/results/compare-2026-11-05-arz-ea82db8.json)

> Linux 7.2.15-200.fc44.x86_64
>
> — [github.com/ilgrad/lexindex/blob/f07720fa335bb9dd323cc9d8436e97802c3…](https://github.com/ilgrad/lexindex/blob/f07720fa335bb9dd323cc9d8436e97802c35576d/bench/results/compare-2026-11-05-arz-ea82db8.json)

> rustc 1.99.1 (58cf8f9c3 2026-10-13)
>
> — [github.com/ilgrad/lexindex/blob/f07720fa335bb9dd323cc9d8436e97802c3…](https://github.com/ilgrad/lexindex/blob/f07720fa335bb9dd323cc9d8436e97802c35576d/bench/results/compare-2026-11-05-arz-ea82db8.json)

</details>
