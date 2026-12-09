# cedarwood (updatable double-array trie)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Maps and sets](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `BSD-2-Clause` · 🟢 active

> Rust port of the C++ cedar double-array trie that stays mutable; 5.7x fst's lookup rate, but no faster than std HashMap for exact matches.

| | |
|---|---|
| **Beats** | fst 0.4.7 for static string sets and maps, and std::collections::HashMap for exact lookups (daachorse, crawdad and yada also measured) |
| **Claimed result** | 349,045-entry dictionary: build 28.648 ms vs fst 50.494 ms vs HashMap 7.472 ms; exact hits 60.326 M/s vs 10.567 M/s vs 63.921 M/s; exact misses 59.478 M/s vs 10.707 M/s vs 102.837 M/s; owned heap 20.157 MiB vs 5.000 MiB vs 19.407 MiB. Prefix scan 259.00 MiB/s vs yada 409.15 MiB/s and crawdad 359.61 MiB/s. cedarwood is 5.7x faster than fst on hits; HashMap is 1.7x faster than cedarwood on misses (derived from page data). |
| **Workload** | Building a trie or map from the sorted, deduplicated 349,045-entry dictionary in the repository, then exact-match hits and misses and a tokenizer-style common-prefix scan, plus owned heap size |
| **Metric** | build time, lookup throughput, prefix-scan throughput and heap size |
| **Hardware** | Apple M4 Pro |
| **OS** | macOS 27.0.1 |
| **Toolchain** | rustc 1.97.0 |
| **Measured** | 2026-11-30 |
| **Last commit** | 2026-11-30 |
| **Platforms** | Any Rust target; no_std with alloc |
| **Install** | cargo add cedarwood |
| **Links** | [repository](https://github.com/mno2/cedarwood) · [documentation](https://docs.rs/cedarwood) · [benchmark](https://github.com/mno2/cedarwood/blob/6014e487e74ece32e294df44063adcff97d65558/README.md) |

## Verdict

On a 349,045-word dictionary cedarwood did exact lookups 5.7x faster than fst and built 1.8x faster, but used four times fst's memory (derived from page data). Against std HashMap it was no faster: HashMap built 3.8x faster, matched it on hits and was 1.7x faster on misses (derived from page data). Its real advantage is being a mutable trie with prefix scans, where the static yada and crawdad tries were still faster.

**Why tier A:** Comparison harness in the repository with the raw output checked in, and the date, machine, OS and rustc version stated; first-party, one run.

## Use it when

- You need common-prefix or predictive search over a dictionary that changes at runtime, as in tokenizers and morphological analyzers
- You want faster lookups than fst and can afford the memory

## Skip it when

- You only need exact-match lookups: std HashMap built faster and looked up as fast or faster
- The dictionary is static: yada and crawdad scanned prefixes faster and used less memory
- Memory is tight: fst held the same dictionary in a quarter of the space

## How it is fast

A double-array trie stores the whole automaton in two flat integer arrays: following one key byte is an add and an index into the base array, checked against the check array, so a lookup of a k-byte key is k array reads with good cache locality. Unlike fst's minimized automaton, the arrays can be patched in place, so keys can be inserted and erased after the build.

## What it costs

- About four times fst's heap for the same keys
- Keys must be nonempty and may not contain NUL bytes

## Problems with the evidence

- One run on one Apple M4 Pro, by the maintainers
- The C++ cedar original was not measured

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-08</summary>

> These results are comparative, not universal. They are from one run on 2026-11-30 UTC using an Apple M4 Pro, macOS 27.0.1, and rustc 1.97.0.
>
> — [github.com/mno2/cedarwood/blob/6014e487e74ece32e294df44063adcff97d6…](https://github.com/mno2/cedarwood/blob/6014e487e74ece32e294df44063adcff97d65558/README.md)

> The Criterion suite uses the sorted, deduplicated 349,045-entry dictionary in `benches/macro-benchmark/dict.txt`.
>
> — [github.com/mno2/cedarwood/blob/6014e487e74ece32e294df44063adcff97d6…](https://github.com/mno2/cedarwood/blob/6014e487e74ece32e294df44063adcff97d65558/README.md)

> | Implementation | Mutable | Build (ms) | Exact hit (M/s) | Exact miss (M/s) | Prefix scan (MiB/s) | Owned heap (MiB) |
>
> — [github.com/mno2/cedarwood/blob/6014e487e74ece32e294df44063adcff97d6…](https://github.com/mno2/cedarwood/blob/6014e487e74ece32e294df44063adcff97d65558/README.md)

> | cedarwood 0.6.2 | yes | 28.648 | 60.326 | 59.478 | 259.00 | 20.157 | | fst 0.4.7 | no | 50.494 | 10.567 | 10.707 | unsupported | 5.000 |
>
> — [github.com/mno2/cedarwood/blob/6014e487e74ece32e294df44063adcff97d6…](https://github.com/mno2/cedarwood/blob/6014e487e74ece32e294df44063adcff97d65558/README.md)

> | crawdad 0.4.0 | no | 1115.987 | 93.287 | 109.057 | 359.61 | 8.250 | | yada 0.7.0 | no | 320.627 | 66.536 | 50.951 | 409.15 | 5.908 | | `std::collections::HashMap` | yes | 7.472 | 63.921 | 102.837 | unsupported | 19.407 |
>
> — [github.com/mno2/cedarwood/blob/6014e487e74ece32e294df44063adcff97d6…](https://github.com/mno2/cedarwood/blob/6014e487e74ece32e294df44063adcff97d65558/README.md)

> The static implementations do not provide cedarwood's incremental update/erase capability.
>
> — [github.com/mno2/cedarwood/blob/6014e487e74ece32e294df44063adcff97d6…](https://github.com/mno2/cedarwood/blob/6014e487e74ece32e294df44063adcff97d65558/README.md)

> Every measured number is preserved in the 0.6.2 raw output.
>
> — [github.com/mno2/cedarwood/blob/6014e487e74ece32e294df44063adcff97d6…](https://github.com/mno2/cedarwood/blob/6014e487e74ece32e294df44063adcff97d65558/README.md)

</details>
