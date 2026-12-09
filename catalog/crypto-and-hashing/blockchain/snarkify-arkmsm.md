# ark-msm (multi-scalar multiplication for arkworks)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Blockchain clients, EVMs and Ethereum tooling](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT/Apache-2.0` · 🟡 stale

> Pippenger MSM with batch-affine bucket accumulation, signed bucket indexes and GLV, about 2x faster than arkworks 0.3's MSM.

| | |
|---|---|
| **Beats** | arkworks 0.3's Pippenger multi-scalar multiplication (ark_ec::msm::VariableBaseMSM, ark-ec 0.3.0) on BLS12-381 G1 |
| **Claimed result** | G1 MSM, arkmsm vs Arkworks 3.0 (ms): 2^8 7.665 vs 13.903 (1.81x); 2^11 33.197 vs 67.545 (2.03x); 2^12 60.593 vs 121.03 (2.00x); 2^16 711.6 vs 1268.6 (1.78x); 2^18 2742.1 vs 4391.9 (1.60x) |
| **Workload** | Variable-base multi-scalar multiplication of 2^8 to 2^18 random BLS12-381 G1 points and scalars |
| **Metric** | latency (ms) |
| **Hardware** | AMD EPYC 7282 16-Core Processor |
| **Measured** | 2023-04 |
| **Last commit** | 2025-02-11 |
| **Platforms** | Any Rust target |
| **Install** | cargo add ark-msm@0.3.0-alpha.1 (pre-release; arkworks 0.3 only) |
| **Links** | [repository](https://github.com/snarkify/arkmsm) · [documentation](https://docs.rs/ark-msm) · [benchmark](https://github.com/snarkify/arkmsm/blob/8f3c7a1d92880555a03e4675d7ddd7356508f053/README.md) |

## Verdict

Against arkworks 0.3 the table shows a steady 1.6x to 2.03x (2742.1 ms vs 4391.9 ms at 2^18 points), and the bench is public; but the crate is built on ark-ec 0.3 and was never measured against, or ported to, arkworks 0.4 and 0.5, which most arkworks users now run.

**Why tier C:** First-party; the criterion harness comparing both MSMs is in the repository and the CPU is stated, but no toolchain or thread count.

## Use it when

- Provers still pinned to arkworks 0.3 that spend their time in G1 MSMs

## Skip it when

- You use arkworks 0.4 or 0.5: the crate depends on ark-ec 0.3 and was not benchmarked against the newer MSM
- You need a GPU MSM or the fastest CPU MSM regardless of library

## How it is fast

On top of arkworks' Pippenger it adds batched affine additions for bucket accumulation and reduction (sharing one inversion), signed bucket indexes that halve the bucket count, and GLV scalar decomposition; the README breaks down each step's share at 2^12.

## Problems with the evidence

- Baseline is arkworks 0.3 (April 2023); arkworks has released 0.4 and 0.5 since
- Only a 0.3.0-alpha pre-release is published
- Maintainer-run, single machine, thread count not stated

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> The table below presents a comparison of the latencies of `arkmsm` and Arkworks 3.0 (baseline) on input sizes ranging from 2^8 to 2^18. Overall, `arkmsm` achieved up to 2x speedup over the baseline.
>
> — [github.com/snarkify/arkmsm/blob/8f3c7a1d92880555a03e4675d7ddd735650…](https://github.com/snarkify/arkmsm/blob/8f3c7a1d92880555a03e4675d7ddd7356508f053/README.md)

> | Arkworks 3.0     | 13.903   | 24.208   | 37.5     | 67.545   | 121.03   | 204.92   | 375.85   | 693.46   | 1268.6   | 2324.9   | 4391.9   |
>
> — [github.com/snarkify/arkmsm/blob/8f3c7a1d92880555a03e4675d7ddd735650…](https://github.com/snarkify/arkmsm/blob/8f3c7a1d92880555a03e4675d7ddd7356508f053/README.md)

> | Arkmsm           | 7.665    | 11.982   | 19.514   | 33.197   | 60.593   | 110.68   | 204.33   | 375.17   | 711.6    | 1372.1   | 2742.1   |
>
> — [github.com/snarkify/arkmsm/blob/8f3c7a1d92880555a03e4675d7ddd735650…](https://github.com/snarkify/arkmsm/blob/8f3c7a1d92880555a03e4675d7ddd7356508f053/README.md)

> | Speedup          | 1.81     | 2.02     | 1.92     | 2.03     | 2.00     | 1.85     | 1.84     | 1.85     | 1.78     | 1.69     | 1.60     |
>
> — [github.com/snarkify/arkmsm/blob/8f3c7a1d92880555a03e4675d7ddd735650…](https://github.com/snarkify/arkmsm/blob/8f3c7a1d92880555a03e4675d7ddd7356508f053/README.md)

> Performance measured on a AMD EPYC 7282 16-Core Processor.
>
> — [github.com/snarkify/arkmsm/blob/8f3c7a1d92880555a03e4675d7ddd735650…](https://github.com/snarkify/arkmsm/blob/8f3c7a1d92880555a03e4675d7ddd7356508f053/README.md)

> ark-ec = "0.3.0"
>
> — [github.com/snarkify/arkmsm/blob/8f3c7a1d92880555a03e4675d7ddd735650…](https://github.com/snarkify/arkmsm/blob/8f3c7a1d92880555a03e4675d7ddd7356508f053/Cargo.toml)

</details>
