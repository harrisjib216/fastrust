# cardinality-estimator (Cloudflare HyperLogLog++)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Bloom filters and sketches](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Cloudflare's HyperLogLog++ with exact small-set modes; far faster estimates and far less heap than hyperloglogplus, with amadeus-streaming close or ahead at mid sizes.

| | |
|---|---|
| **Beats** | hyperloglogplus 0.4.1 (precision 12, WyHash); hyperloglog 1.0.2, amadeus-streaming 0.4.3 and probabilistic-collections 0.7.0 alongside |
| **Claimed result** | Insert time per element, cardinality-estimator vs hyperloglogplus, amadeus-streaming and hyperloglog: 0.64 vs 17.45, 88.12 and 82.69 ns for an empty estimator; 15.47 vs 48.37, 8.52 and 31.76 ns at 128; 7.31 vs 120.71, 7.92 and 32.03 ns at 2048; 3.35 vs 3.04, 7.95 and 31.47 ns at 1048576. Estimate time per call: 0.18 vs 24.89, 7.9 and 125.03 ns when empty; 0.18 vs 1134.12, 9.18 and 130.33 ns at 128; 11.28 vs 8.08, 9.11 and 129.8 ns at 2048; 6.02 vs 4327.37, 4.11 and 45055.3 ns at 1048576. Memory (stack / heap bytes / heap blocks) from 2048 items up: 8 / 4092 / 7 vs 160 / 207711 / 194 for hyperloglogplus and 48 / 4096 / 1 for amadeus-streaming. |
| **Workload** | Insert 0 to 1,048,576 sequential usize values into a fresh estimator (time divided per element, construction included), call estimate on a filled estimator, and count allocations with dhat. |
| **Metric** | latency |
| **Hardware** | Linux laptop, 13th Gen Intel Core i7-13800H |
| **OS** | Linux |
| **Toolchain** | RUSTFLAGS=-C target-cpu=native, criterion 0.5 and dhat; rustc version not stated |
| **Measured** | 2024-04 |
| **Last commit** | 2026-04-28 |
| **Platforms** | Any Rust target (SIMD through auto-vectorisation) |
| **Install** | cargo add cardinality-estimator |
| **Links** | [repository](https://github.com/cloudflare/cardinality-estimator) · [documentation](https://docs.rs/cardinality-estimator) · [benchmark](https://github.com/cloudflare/cardinality-estimator/blob/e8497bf3897ddfd98a6e5e2b88971e11994056d8/README.md) |

## Verdict

Against hyperloglogplus, the catalog's default, it inserted faster at every measured cardinality except the two largest (3.35 vs 3.04 ns at 1,048,576), estimated about 140x to 6,300x faster at every size but 2,048, where hyperloglogplus was quicker (8.08 vs 11.28 ns), and allocated a fraction of the heap. The README's own wording is accurate: amadeus-streaming won insert time at 64 to 1,024 items and estimates above 65,536.

**Why tier A:** First-party, but the criterion and dhat benchmark is in the repository, every estimator gets the same WyHash-style setup and comparable precision, and the CPU and RUSTFLAGS are stated; the rustc version is not.

## Use it when

- Many small sets, such as per-key distinct counts, where empty and tiny estimators cost 8 bytes and no allocation
- Frequent estimate calls: they took 0.18 ns to 11 ns, where hyperloglogplus took up to 8.4 microseconds (at 1,024 items)
- You are replacing hyperloglogplus, which allocated about 200 KB in total per large estimator in the dhat counts, against about 4 KB

## Skip it when

- Mid-sized sets with heavy inserts (64 to 1,024 items), where amadeus-streaming inserted faster
- You need the sparse representation to stay exact longer: hyperloglogplus had zero error up to 1,024 items, cardinality-estimator up to 128

## How it is fast

Below a few hundred items it doesn't build a sketch at all: up to two hashes fit inline in the 8-byte struct, then a small array holds exact hashes, and only past that does it switch to a 4 KB HyperLogLog register array. The number of zero registers and the harmonic sum are updated on each insert, so estimate reads two cached values instead of scanning 4,096 registers.

## What it costs

- Precision is fixed by const generics at build time
- Below 128 items it stores exact hashes, so per-estimator memory grows until it switches to the register array

## Problems with the evidence

- First-party numbers from April 2024 (version 1.0.0); the crate is now 1.0.3
- Insert times include constructing the estimator, which dominates the small-cardinality rows
- The heap column is dhat total bytes allocated over the run, not peak resident memory
- Inputs are sequential integers, hashed once each; no duplicate-heavy or string workloads
- The README claims error 'as low as 0.02%' for large cardinalities, but its own table shows 1.1% average error at 1,048,576 items, about the same as hyperloglogplus and amadeus-streaming

## Evidence

<details>
<summary>21 quotes from the sources, checked 2026-12-08</summary>

> Benchmarks presented below are executed on Linux laptop with `13th Gen Intel(R) Core(TM) i7-13800H` processor and compiler flags set to `RUSTFLAGS=-C target-cpu=native`.
>
> — [github.com/cloudflare/cardinality-estimator/blob/e8497bf3897ddfd98a…](https://github.com/cloudflare/cardinality-estimator/blob/e8497bf3897ddfd98a6e5e2b88971e11994056d8/README.md)

> | cardinality | cardinality_estimator | amadeus_streaming | probabilistic_collections | hyperloglog    | hyperloglogplus    | |-------------|-----------------------|-------------------|---------------------------|----------------|--------------------|
>
> — [github.com/cloudflare/cardinality-estimator/blob/e8497bf3897ddfd98a…](https://github.com/cloudflare/cardinality-estimator/blob/e8497bf3897ddfd98a6e5e2b88971e11994056d8/README.md)

> | 0           | **8 / 0 / 0**         | 48 / 4096 / 1     | 128 / 4096 / 1            | 120 / 4464 / 2 | 160 / 0 / 0        |
>
> — [github.com/cloudflare/cardinality-estimator/blob/e8497bf3897ddfd98a…](https://github.com/cloudflare/cardinality-estimator/blob/e8497bf3897ddfd98a6e5e2b88971e11994056d8/README.md)

> | 2048        | **8 / 4092 / 7**      | 48 / 4096 / 1     | 128 / 4096 / 1            | 120 / 4096 / 1 | 160 / 207711 / 194 |
>
> — [github.com/cloudflare/cardinality-estimator/blob/e8497bf3897ddfd98a…](https://github.com/cloudflare/cardinality-estimator/blob/e8497bf3897ddfd98a6e5e2b88971e11994056d8/README.md)

> Our `cardinality-estimator` demonstrates the lowest insert time for most of the cardinalities.
>
> — [github.com/cloudflare/cardinality-estimator/blob/e8497bf3897ddfd98a…](https://github.com/cloudflare/cardinality-estimator/blob/e8497bf3897ddfd98a6e5e2b88971e11994056d8/README.md)

> |   cardinality | cardinality-estimator   | amadeus-streaming   |   probabilistic-collections |   hyperloglog | hyperloglogplus   | |---------------|-------------------------|---------------------|-----------------------------|---------------|-------------------| |             0 | **0.64**                | 88.12               |                       70.19 |         82.69 | 17.45             |
>
> — [github.com/cloudflare/cardinality-estimator/blob/e8497bf3897ddfd98a…](https://github.com/cloudflare/cardinality-estimator/blob/e8497bf3897ddfd98a6e5e2b88971e11994056d8/README.md)

> |           128 | 15.47                   | **8.52**            |                       11.49 |         31.76 | 48.37             |
>
> — [github.com/cloudflare/cardinality-estimator/blob/e8497bf3897ddfd98a…](https://github.com/cloudflare/cardinality-estimator/blob/e8497bf3897ddfd98a6e5e2b88971e11994056d8/README.md)

> |          2048 | **7.31**                | 7.92                |                       12.52 |         32.03 | 120.71            |
>
> — [github.com/cloudflare/cardinality-estimator/blob/e8497bf3897ddfd98a…](https://github.com/cloudflare/cardinality-estimator/blob/e8497bf3897ddfd98a6e5e2b88971e11994056d8/README.md)

> |       1048576 | 3.35                    | 7.95                |                       10.95 |         31.47 | **3.04**          |
>
> — [github.com/cloudflare/cardinality-estimator/blob/e8497bf3897ddfd98a…](https://github.com/cloudflare/cardinality-estimator/blob/e8497bf3897ddfd98a6e5e2b88971e11994056d8/README.md)

> Our `cardinality-estimator` shows the lowest estimate time for most of the cardinalities, especially smaller cardinalities up to 128.
>
> — [github.com/cloudflare/cardinality-estimator/blob/e8497bf3897ddfd98a…](https://github.com/cloudflare/cardinality-estimator/blob/e8497bf3897ddfd98a6e5e2b88971e11994056d8/README.md)

> |   cardinality | cardinality-estimator   | amadeus-streaming   |   probabilistic-collections |   hyperloglog | hyperloglogplus   | |---------------|-------------------------|---------------------|-----------------------------|---------------|-------------------| |             0 | **0.18**                | 7.9                 |                     15576.4 |        125.03 | 24.89             |
>
> — [github.com/cloudflare/cardinality-estimator/blob/e8497bf3897ddfd98a…](https://github.com/cloudflare/cardinality-estimator/blob/e8497bf3897ddfd98a6e5e2b88971e11994056d8/README.md)

> |           128 | **0.18**                | 9.18                |                     15640.8 |        130.33 | 1134.12           |
>
> — [github.com/cloudflare/cardinality-estimator/blob/e8497bf3897ddfd98a…](https://github.com/cloudflare/cardinality-estimator/blob/e8497bf3897ddfd98a6e5e2b88971e11994056d8/README.md)

> |          2048 | 11.28                   | 9.11                |                     15680.4 |        129.8  | **8.08**          |
>
> — [github.com/cloudflare/cardinality-estimator/blob/e8497bf3897ddfd98a…](https://github.com/cloudflare/cardinality-estimator/blob/e8497bf3897ddfd98a6e5e2b88971e11994056d8/README.md)

> |       1048576 | 6.02                    | **4.11**            |                     37877.1 |      45055.3  | 4327.37           |
>
> — [github.com/cloudflare/cardinality-estimator/blob/e8497bf3897ddfd98a…](https://github.com/cloudflare/cardinality-estimator/blob/e8497bf3897ddfd98a6e5e2b88971e11994056d8/README.md)

> | 128         | **0.0000**            | 0.0123            | 0.0116                    | 0.0140      | **0.0000**      | | 256         | 0.0080                | 0.0097            | 0.0094                    | 0.0084      | **0.0000**      | | 512         | 0.0088                | 0.0100            | 0.0087                    | 0.0090      | **0.0000**      | | 1024        | 0.0080                | …
>
> — [github.com/cloudflare/cardinality-estimator/blob/e8497bf3897ddfd98a…](https://github.com/cloudflare/cardinality-estimator/blob/e8497bf3897ddfd98a6e5e2b88971e11994056d8/README.md)

> | 1048576     | 0.0113                | 0.0124            | 1.76e13                   | 0.0141      | **0.0110**      |
>
> — [github.com/cloudflare/cardinality-estimator/blob/e8497bf3897ddfd98a…](https://github.com/cloudflare/cardinality-estimator/blob/e8497bf3897ddfd98a6e5e2b88971e11994056d8/README.md)

> For instance, for a cardinality of 0 to 2, only **8 bytes** of stack memory and 0 bytes of heap memory are used.
>
> — [github.com/cloudflare/cardinality-estimator/blob/e8497bf3897ddfd98a…](https://github.com/cloudflare/cardinality-estimator/blob/e8497bf3897ddfd98a6e5e2b88971e11994056d8/README.md)

> The number of zero registers and registers' harmonic sum are stored and updated dynamically as more data is inserted, resulting in fast estimate operations.
>
> — [github.com/cloudflare/cardinality-estimator/blob/e8497bf3897ddfd98a…](https://github.com/cloudflare/cardinality-estimator/blob/e8497bf3897ddfd98a6e5e2b88971e11994056d8/README.md)

> This provides expected error rates as low as 0.02% for large cardinalities.
>
> — [github.com/cloudflare/cardinality-estimator/blob/e8497bf3897ddfd98a…](https://github.com/cloudflare/cardinality-estimator/blob/e8497bf3897ddfd98a6e5e2b88971e11994056d8/README.md)

> hyperloglogplus::HyperLogLogPlus::new(12, BuildHasherDefault::<WyHash>::default())
>
> — [github.com/cloudflare/cardinality-estimator/blob/e8497bf3897ddfd98a…](https://github.com/cloudflare/cardinality-estimator/blob/e8497bf3897ddfd98a6e5e2b88971e11994056d8/benches/cardinality_estimator.rs)

> stats.total_bytes,
>
> — [github.com/cloudflare/cardinality-estimator/blob/e8497bf3897ddfd98a…](https://github.com/cloudflare/cardinality-estimator/blob/e8497bf3897ddfd98a6e5e2b88971e11994056d8/benches/cardinality_estimator.rs)

</details>
