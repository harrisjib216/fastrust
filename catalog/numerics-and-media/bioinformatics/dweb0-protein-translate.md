# protein-translate (DNA/RNA to protein translation)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🔴 abandoned

> Dependency-free codon-to-amino-acid translation with an array lookup table, about 4x faster than a std HashMap codon table in its 2019 benchmark.

| | |
|---|---|
| **Beats** | Codon lookup through std HashMap<&[u8], char> (also FnvHashMap, a phf map and a match statement), as written in the crate's benchmark file |
| **Claimed result** | 1 million bp: protein_translate 2.25 ms vs std hashmap 9.40 ms, fnv hashmap 3.86 ms, match statement 19.1 ms; 1,000 bp: 2.28 μs vs 9.65 μs; std HashMap about 4.2x slower (derived from page data) |
| **Workload** | Translate a nucleotide sequence (10 bp to 1 million bp) into a protein string, one codon at a time |
| **Metric** | Time per translation (Criterion) |
| **Hardware** | 2012 MacBook Pro |
| **OS** | macOS (implied) |
| **Toolchain** | Rust nightly (version not stated), Criterion 0.2 |
| **Measured** | 2019-08 |
| **Last commit** | 2019-08-10 |
| **Platforms** | Any Rust target; no dependencies |
| **Install** | cargo add protein-translate |
| **Links** | [repository](https://github.com/dweb0/protein-translate) · [documentation](https://docs.rs/protein-translate/) · [benchmark](https://github.com/dweb0/protein-translate/blob/e0d096f33b4de20b47836a938faf0d6515c13e17/README.md) |

## Verdict

Translating codons through a 4x4x4 array indexed by a 128-entry ASCII table took 2.25 ms per million base pairs against 9.40 ms for a std HashMap keyed by 3-byte slices, about 4.2x (derived from page data), and 3.86 ms for FNV. The benchmark is sound: the input goes through black_box, the String is returned, and all variants do the same work. Hashing a 3-byte slice with SipHash is still the default, so the gap still applies, though only against these lookup-table approaches.

**Why tier C:** Public Criterion benchmark that compares all variants on the same input, but the hardware is only '2012 macbook pro', the nightly toolchain is unnamed, and the bench file covers only the 100,000 bp column of the table.

## Use it when

- You translate many sequences with the standard genetic code and want no dependencies

## Skip it when

- You need other codon tables (mitochondrial, yeast) or ambiguous IUPAC nucleotides, which it does not support
- You already use a bioinformatics toolkit with a table-driven translator

## How it is fast

Maps each nucleotide byte to 0-3 with a 128-entry table and indexes a [[[char; 4]; 4]; 4] amino-acid array, so a codon costs three loads instead of hashing a 3-byte slice; the output String is preallocated to len/3.

## What it costs

- Validates each byte as ASCII on every codon, a small cost the README calls negligible

## Problems with the evidence

- Measured in 2019 on a 2012 MacBook Pro with an unnamed nightly
- The baselines are straw-man implementations written in the bench file, not another crate
- Only the 100,000 bp case is in the bench code; the other columns' setup is not published
- The phf_map 1 million bp cell lacks a unit in the README

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> Here is how it performs vs other methods (tested on 2012 macbook pro).
>
> — [github.com/dweb0/protein-translate/blob/e0d096f33b4de20b47836a938fa…](https://github.com/dweb0/protein-translate/blob/e0d096f33b4de20b47836a938faf0d6515c13e17/README.md)

> | Method | 10 bp* | 100 bp | 1,000 bp | 10,000 bp | 100,000 bp | 1 million bp | | ------ | ---- | ----- | ------- | -------- | --------- | ------- | | protein_translate | **91 ns** | **0.29 μs** | **2.28 μs** | **23 μs** | **215 μs** | **2.25 ms** | | fnv hashmap | 111 ns | 0.37 μs | 3.58 μs | 37 μs | 366 us | 3.86 ms | | std hashmap | 160 ns | 1.03 μs | 9.65 μs | 100 μs | 943 μs | 9.40 ms | | phf…
>
> — [github.com/dweb0/protein-translate/blob/e0d096f33b4de20b47836a938fa…](https://github.com/dweb0/protein-translate/blob/e0d096f33b4de20b47836a938faf0d6515c13e17/README.md)

> fn bench_hashmap(c: &mut Criterion) {     c.bench_function("std hashmap", |b| {         b.iter(|| using_hashmap::translate(black_box(TEST_SEQ)))
>
> — [github.com/dweb0/protein-translate/blob/e0d096f33b4de20b47836a938fa…](https://github.com/dweb0/protein-translate/blob/e0d096f33b4de20b47836a938faf0d6515c13e17/benches/bench.rs)

> let amino_acid = AA_TABLE.get(chunk).unwrap_or(&'X');
>
> — [github.com/dweb0/protein-translate/blob/e0d096f33b4de20b47836a938fa…](https://github.com/dweb0/protein-translate/blob/e0d096f33b4de20b47836a938faf0d6515c13e17/benches/bench.rs)

> AA_TABLE_CANONICAL[c1][c2][c3]
>
> — [github.com/dweb0/protein-translate/blob/e0d096f33b4de20b47836a938fa…](https://github.com/dweb0/protein-translate/blob/e0d096f33b4de20b47836a938faf0d6515c13e17/src/lib.rs)

</details>
