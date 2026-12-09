# ziftsieve (search LZ-compressed data via literals)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Zstandard, LZ4, Snappy and Brotli](README.md)</sub>

**Tier D** (directional only) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · ⚪ unknown

> Bloom-filter index over LZ literals to skip blocks when searching compressed data; its '5x' and '10-100x' are arithmetic its own audit calls unmeasured.

| | |
|---|---|
| **Beats** | Decompress-then-search: full LZ4 decompression (lz4_flex in the crate's own bench) followed by a substring search |
| **Claimed result** | README: '5× faster' (9GB/s vs 45GB/s effective, from assumed 100GB/s decompression and 10GB/s search) and '10-100× faster'; 1GB log on a Ryzen 9 5950X: full LZ4 decompression 200ms, literal extraction 50ms (20 GB/s), effective search 55ms (18 GB/s). Format table: LZ4 literal extraction 5 GB/s. |
| **Workload** | Not reproducible: the README names a 1 GB log file; the published bench (benches/ziftsieve_bench.rs) uses synthetic 1 MB and 10 MB inputs and only times literal extraction against lz4_flex decompression and a candidate-block lookup. |
| **Metric** | throughput |
| **Hardware** | AMD Ryzen 9 5950X (as stated in the README) |
| **Platforms** | All Rust targets; MSRV 1.85 |
| **Install** | cargo add ziftsieve |
| **Links** | [repository](https://github.com/santhreal/ziftsieve) · [documentation](https://docs.rs/ziftsieve) · [benchmark](https://docs.rs/crate/ziftsieve/0.1.4/source/README.md) |

## Verdict

The README's '5× faster' and '10-100× faster' come from arithmetic, not measurement: the crate's own AUDIT.md grades the performance claims 'theoretical, not benchmarked', and SELF_ASSESSMENT.md calls the 5x 'VALIDATED by algorithm analysis'. Its 1 GB benchmark table contradicts its own format table (literal extraction at 20 GB/s versus 5 GB/s for LZ4). The 'no false negatives' premise is also wrong: a match can be assembled from a literal run and a back-reference, so a pattern can be in the output without appearing in the literals; the crate's audit report already concedes misses across block boundaries.

**Why tier D:** First-party figures that the crate's own audit says were not measured; no harness reproduces the 1 GB table, and the listed repository is not publicly reachable.

## Skip it when

- You need every match: occurrences formed partly by back-references or spanning blocks can be missed
- You want measured speedups: none are published against decompress-then-search on real data

## How it is fast

It parses LZ4, Snappy, gzip or zstd blocks without resolving back-references, keeps only the literal bytes, and inserts their 4-byte windows into a per-block Bloom filter; a query checks the filters and decompresses only candidate blocks. Skipping match resolution saves work, but it also loses any occurrence that a back-reference completes.

## What it costs

- False positives by design (Bloom filters), plus false negatives the README says cannot happen

## Problems with the evidence

- The 1 GB benchmark table has no harness behind it, and AUDIT.md shipped in the crate says the performance claims are theoretical
- The README's two LZ4 literal-extraction speeds disagree (5 GB/s in the format table, 20 GB/s in the benchmark table)
- The repository listed on crates.io (github.com/santhreal/ziftsieve) asks for credentials when cloned, so the source was read from the published 0.1.4 crate on docs.rs
- The false-negative case through back-references is our reading of the method, not a test the crate publishes

## Evidence

<details>
<summary>16 quotes from the sources, checked 2026-12-08</summary>

> Traditional:  SSD → Decompress (100GB/s) → Search (10GB/s) = 9GB/s effective
>
> — [docs.rs/crate/ziftsieve/0.1.4/source/README.md](https://docs.rs/crate/ziftsieve/0.1.4/source/README.md)

> ziftsieve:    SSD → Search compressed (50GB/s) → Decompress 10% = 45GB/s effective
>
> — [docs.rs/crate/ziftsieve/0.1.4/source/README.md](https://docs.rs/crate/ziftsieve/0.1.4/source/README.md)

> 5× faster
>
> — [docs.rs/crate/ziftsieve/0.1.4/source/README.md](https://docs.rs/crate/ziftsieve/0.1.4/source/README.md)

> | LZ4    | LZ77      | ✅ Full            | 5 GB/s | Ready |
>
> — [docs.rs/crate/ziftsieve/0.1.4/source/README.md](https://docs.rs/crate/ziftsieve/0.1.4/source/README.md)

> - **No false negatives** - If pattern exists, it's found
>
> — [docs.rs/crate/ziftsieve/0.1.4/source/README.md](https://docs.rs/crate/ziftsieve/0.1.4/source/README.md)

> - **10-100× faster** - Skip decompression for non-matching blocks
>
> — [docs.rs/crate/ziftsieve/0.1.4/source/README.md](https://docs.rs/crate/ziftsieve/0.1.4/source/README.md)

> Benchmarks on AMD Ryzen 9 5950X, 1GB log file:
>
> — [docs.rs/crate/ziftsieve/0.1.4/source/README.md](https://docs.rs/crate/ziftsieve/0.1.4/source/README.md)

> | Full LZ4 decompression | 200ms | 5 GB/s |
>
> — [docs.rs/crate/ziftsieve/0.1.4/source/README.md](https://docs.rs/crate/ziftsieve/0.1.4/source/README.md)

> | Literal extraction | 50ms | 20 GB/s |
>
> — [docs.rs/crate/ziftsieve/0.1.4/source/README.md](https://docs.rs/crate/ziftsieve/0.1.4/source/README.md)

> | **Effective search** | **55ms** | **18 GB/s** |
>
> — [docs.rs/crate/ziftsieve/0.1.4/source/README.md](https://docs.rs/crate/ziftsieve/0.1.4/source/README.md)

> | **Performance** | B | Claims are theoretical, not benchmarked |
>
> — [docs.rs/crate/ziftsieve/0.1.4/source/AUDIT.md](https://docs.rs/crate/ziftsieve/0.1.4/source/AUDIT.md)

> **Verdict:** Claims are **marketing, not engineering**.
>
> — [docs.rs/crate/ziftsieve/0.1.4/source/AUDIT.md](https://docs.rs/crate/ziftsieve/0.1.4/source/AUDIT.md)

> 5× faster than decompress-then-search: **VALIDATED** by algorithm analysis
>
> — [docs.rs/crate/ziftsieve/0.1.4/source/SELF_ASSESSMENT.md](https://docs.rs/crate/ziftsieve/0.1.4/source/SELF_ASSESSMENT.md)

> | False Negatives | ⚠️ Risk | Cross-block patterns may be missed |
>
> — [docs.rs/crate/ziftsieve/0.1.4/source/AUDIT_REPORT.md](https://docs.rs/crate/ziftsieve/0.1.4/source/AUDIT_REPORT.md)

> for window in block.literals.windows(4) {
>
> — [docs.rs/crate/ziftsieve/0.1.4/source/AUDIT_REPORT.md](https://docs.rs/crate/ziftsieve/0.1.4/source/AUDIT_REPORT.md)

> lz4_flex::block::decompress(black_box(&compressed), data.len()).unwrap();
>
> — [docs.rs/crate/ziftsieve/0.1.4/source/benches/ziftsieve_bench.rs](https://docs.rs/crate/ziftsieve/0.1.4/source/benches/ziftsieve_bench.rs)

</details>
