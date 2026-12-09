# fastgzip (one-pass gzip for streams of small, similar payloads)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Deflate, zlib and gzip](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> gzip for streams of small similar payloads at about 30% of libdeflate level 1's time, for 1-3% larger output.

| | |
|---|---|
| **Beats** | libdeflate at level 1 (faster than the category's flate2/miniz_oxide default) |
| **Claimed result** | 3.7 KB synthetic JSON: 5.17 vs 17.34 µs (29.8% of libdeflate's time); 1.8 KB real JSON: 2.47 vs 9.54 µs (25.9%); EPYC 9V74: 5.51 / 5.86 / 9.42 vs 17.81 / 18.99 / 30.00 µs; level 1: 15.15 vs 17.82 µs (85%) |
| **Workload** | Compressing streams of small JSON requests (1.8-22 KB) inside tokio with 2 workers, with 0, 4 MiB or 64 MiB of other memory traffic between calls |
| **Metric** | microseconds per call (lowest median of five runs) |
| **Hardware** | GitHub arm64 runner (Neoverse N2); x86-64 runner (AMD EPYC 9V74) |
| **OS** | Linux (GitHub Actions) |
| **Last commit** | 2026-11-22 |
| **Platforms** | Any little- or big-endian target (big-endian untested); tuned on arm64 and x86-64 |
| **Install** | cargo add fastgzip |
| **Links** | [repository](https://github.com/aryehlev/fastgzip) · [documentation](https://docs.rs/fastgzip) · [benchmark](https://github.com/aryehlev/fastgzip/blob/b3929a150ae9406cc15df813ac375f833275e9b8/README.md) |

## Verdict

Inside tokio on a Neoverse N2 runner, level 0 compresses 3.7 KB JSON requests in 5.17 µs against 17.34 µs for libdeflate level 1 and real 1.8 KB requests in 2.47 against 9.54 µs (26-36% of libdeflate's time across the table), with output 1.2-3.0% larger; an EPYC 9V74 runner shows the same ratio. Levels 1 to 9 reproduce libdeflate's searches and take 80-85% of its time. The niche is stated plainly: one compressor per kind of payload, and the size penalty grows to 8-14% for varied or very repetitive inputs.

**Why tier C:** First-party; examples to reproduce are public and the runner CPUs are named, but no compiler version, flags or date are given for the timings.

## Use it when

- Compressing many small payloads of one kind (API requests, JSON bodies) on a hot path

## Skip it when

- Payloads of mixed kinds on one compressor
- Very repetitive inputs or when output size matters more than CPU (8-14% larger in the worst sets)
- You need byte-identical output for the same input (level 0 output depends on earlier payloads)

## How it is fast

Huffman codes are built from previous payloads so each payload is searched and written in one pass; a small per-payload hash table that fits in L1, a five-byte hash with one candidate per bucket, CRC-32 computed first with carry-less multiplication, and worst-case output space reserved once.

## What it costs

- Level 0 output is 1.2-14% larger than libdeflate level 1 depending on the payloads
- About 75 KiB per compressor plus a reused output buffer

## Problems with the evidence

- Baseline is libdeflate level 1, not flate2's default
- First-party timings on CI runners; no compiler version
- Version 0.2, published November 2026

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> Microseconds per call inside tokio (2 workers), on a GitHub arm64 runner (Neoverse N2), next to libdeflate at level 1.
>
> — [github.com/aryehlev/fastgzip/blob/b3929a150ae9406cc15df813ac375f833…](https://github.com/aryehlev/fastgzip/blob/b3929a150ae9406cc15df813ac375f833275e9b8/README.md)

> | synthetic JSON requests, 3.7 KB | none | 17.34 | **5.17** | 29.8% |
>
> — [github.com/aryehlev/fastgzip/blob/b3929a150ae9406cc15df813ac375f833…](https://github.com/aryehlev/fastgzip/blob/b3929a150ae9406cc15df813ac375f833275e9b8/README.md)

> | real JSON requests of one kind, 1.8 KB, 62% of each a base64 field | none | 9.54 | **2.47** | 25.9% |
>
> — [github.com/aryehlev/fastgzip/blob/b3929a150ae9406cc15df813ac375f833…](https://github.com/aryehlev/fastgzip/blob/b3929a150ae9406cc15df813ac375f833275e9b8/README.md)

> On an x86-64 runner (AMD EPYC 9V74) the 3.7 KB requests take 17.81 / 18.99 / 30.00 with libdeflate and 5.51 / 5.86 / 9.42 with fastgzip.
>
> — [github.com/aryehlev/fastgzip/blob/b3929a150ae9406cc15df813ac375f833…](https://github.com/aryehlev/fastgzip/blob/b3929a150ae9406cc15df813ac375f833275e9b8/README.md)

> The output is 2.1%, 3.0% and 1.2% larger than libdeflate's for these three kinds
>
> — [github.com/aryehlev/fastgzip/blob/b3929a150ae9406cc15df813ac375f833…](https://github.com/aryehlev/fastgzip/blob/b3929a150ae9406cc15df813ac375f833275e9b8/README.md)

> | 1 | 17.82 | **15.15** | 85% | 0 | +0.05% |
>
> — [github.com/aryehlev/fastgzip/blob/b3929a150ae9406cc15df813ac375f833…](https://github.com/aryehlev/fastgzip/blob/b3929a150ae9406cc15df813ac375f833275e9b8/README.md)

> | a very repetitive JSON file (citm_catalog) cut into pieces | 8 KB | 6.6% | 14% |
>
> — [github.com/aryehlev/fastgzip/blob/b3929a150ae9406cc15df813ac375f833…](https://github.com/aryehlev/fastgzip/blob/b3929a150ae9406cc15df813ac375f833275e9b8/README.md)

</details>
