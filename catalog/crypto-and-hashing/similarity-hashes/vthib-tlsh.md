# tlsh2 (TLSH similarity hash)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Similarity (fuzzy) hashes (TLSH, ssdeep)](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust` · `Apache-2.0 OR BSD-3-Clause` · 🟢 active

> TLSH fuzzy hashing, 1.8-2.5x faster than the tlsh-rs port at building digests in a third-party benchmark, though fast-tlsh is faster still.

| | |
|---|---|
| **Beats** | The tlsh crate (tlsh-rs, a Rust port of Trend Micro's reference TLSH), built from the dkrisman/tlsh-rs fork |
| **Claimed result** | Hash every record of the benchmark data set (median): 31.45 ms vs 56.18 ms for tlsh-rs (AMD Ryzen 9 5950X, tlsh2 0.4.0); 19.43 ms vs 49.25 ms (Intel Core Ultra 7 155H, tlsh2 1.0.0). Diff: 17.93 vs 23.8 ms; 15.52 vs 25.71 ms. fast-tlsh: 16.29 ms to hash and 4.68 ms to diff on the second machine. |
| **Workload** | divan benchmarks over 10,000 fake records of about 250 bytes each: build a 128-bucket, 1-byte-checksum TLSH digest per record, and compute differences between digests; release profile with LTO and one codegen unit. |
| **Metric** | time (median of 100 samples) |
| **Hardware** | AMD Ryzen 9 5950X (first run); Intel Core Ultra 7 155H (current README) |
| **OS** | Arch Linux 6.14 (first run); NixOS 6.15 (current README) |
| **Toolchain** | release profile, lto = true, codegen-units = 1, opt-level 3; target-cpu=native is written under [build] in Cargo.toml, a key Cargo does not read there |
| **Measured** | 2025-10 |
| **Last commit** | 2025-10-12 |
| **Platforms** | All Rust targets |
| **Install** | cargo add tlsh2 --features fast,diff |
| **Links** | [repository](https://github.com/vthib/tlsh) · [documentation](https://docs.rs/tlsh2) · [benchmark](https://github.com/Havunen/tlsh_benchmark/blob/83a2b81a832608c4bc1bf76c11576703bb63765e/README.md) |

## Verdict

Both published runs of the third-party tlsh_benchmark have tlsh2 ahead of tlsh-rs: hashing 10,000 records took 31.45 ms against 56.18 ms on a Ryzen 9 5950X, and 19.43 ms against 49.25 ms in a later run; comparing digests took 17.93 vs 23.8 ms and 15.52 vs 25.71 ms. It is not the fastest Rust TLSH, though: fast-tlsh hashed the same records in 16.29 ms and compared them in 4.68 ms.

**Why tier B:** The harness and first results are by a third party (Sampo Kivistö) with the CPU, OS and crate versions stated; the current README numbers were posted by a tlsh2 contributor, and no rustc version appears on the page.

## Use it when

- You compute TLSH digests for malware or near-duplicate detection in Rust and want a maintained pure-Rust crate faster than tlsh-rs

## Skip it when

- Digest comparison throughput dominates: fast-tlsh diffed about 3.3x faster (4.68 vs 15.52 ms, derived from page data)

## How it is fast

Digest sizes are fixed by generic types (TlshBuilder128_1 and friends), so bucket arrays are stack-allocated and loops have constant bounds; the optional fast feature replaces repeated Pearson-hash lookups with a joint lookup table (64 kB) and the diff feature precomputes the bit-pair distance table at compile time.

## What it costs

- The fast feature adds a 64 kB lookup table

## Problems with the evidence

- The current README numbers were posted by a tlsh2 contributor (the author of its fast feature); the earlier run by the harness author is independent and shows a smaller construct gap (1.8x)
- The two runs used different tlsh2 versions (0.4.0 and 1.0.0) and different machines
- Records are short fake rows hashed through many small update calls, which favours low per-call overhead

## Evidence

<details>
<summary>19 quotes from the sources, checked 2026-12-08</summary>

> Some benchmarks are [available here](https://github.com/Havunen/tlsh_benchmark).
>
> — [github.com/vthib/tlsh/blob/af60ea111983373ae0a7613a8532237cf4245fef…](https://github.com/vthib/tlsh/blob/af60ea111983373ae0a7613a8532237cf4245fef/README.md)

> - The `fast` feature speeds up TLSH generation but adds an additional 64kB lookup table.
>
> — [github.com/vthib/tlsh/blob/af60ea111983373ae0a7613a8532237cf4245fef…](https://github.com/vthib/tlsh/blob/af60ea111983373ae0a7613a8532237cf4245fef/README.md)

> AMD Ryzen 9 5950X 16-Core Processor
>
> — [github.com/Havunen/tlsh_benchmark/blob/209332e247a36db59c91beb9a0a0…](https://github.com/Havunen/tlsh_benchmark/blob/209332e247a36db59c91beb9a0a00399457d4269/README.md)

> ├─ construct_tlsh2          31.24 ms      │ 34.42 ms      │ 31.45 ms      │ 31.64 ms      │ 100     │ 100
>
> — [github.com/Havunen/tlsh_benchmark/blob/209332e247a36db59c91beb9a0a0…](https://github.com/Havunen/tlsh_benchmark/blob/209332e247a36db59c91beb9a0a00399457d4269/README.md)

> ╰─ construct_tlsh_orig      55.82 ms      │ 61.18 ms      │ 56.18 ms      │ 56.37 ms      │ 100     │ 100
>
> — [github.com/Havunen/tlsh_benchmark/blob/209332e247a36db59c91beb9a0a0…](https://github.com/Havunen/tlsh_benchmark/blob/209332e247a36db59c91beb9a0a00399457d4269/README.md)

> ├─ diff_tlsh2          17.52 ms      │ 20.72 ms      │ 17.93 ms      │ 18.06 ms      │ 100     │ 100
>
> — [github.com/Havunen/tlsh_benchmark/blob/209332e247a36db59c91beb9a0a0…](https://github.com/Havunen/tlsh_benchmark/blob/209332e247a36db59c91beb9a0a00399457d4269/README.md)

> ╰─ diff_tlsh_orig      23.43 ms      │ 41.19 ms      │ 23.8 ms       │ 24.08 ms      │ 100     │ 100
>
> — [github.com/Havunen/tlsh_benchmark/blob/209332e247a36db59c91beb9a0a0…](https://github.com/Havunen/tlsh_benchmark/blob/209332e247a36db59c91beb9a0a00399457d4269/README.md)

> tlsh2 = { version = "0.4.0", features = ["diff", "fast"] }
>
> — [github.com/Havunen/tlsh_benchmark/blob/209332e247a36db59c91beb9a0a0…](https://github.com/Havunen/tlsh_benchmark/blob/209332e247a36db59c91beb9a0a00399457d4269/Cargo.toml)

> Intel Core Ultra 7 155H 22-Core Processor
>
> — [github.com/Havunen/tlsh_benchmark/blob/83a2b81a832608c4bc1bf76c1157…](https://github.com/Havunen/tlsh_benchmark/blob/83a2b81a832608c4bc1bf76c11576703bb63765e/README.md)

> ├─ construct_fast_tlsh      16.2 ms       │ 16.71 ms      │ 16.29 ms      │ 16.3 ms       │ 100     │ 100
>
> — [github.com/Havunen/tlsh_benchmark/blob/83a2b81a832608c4bc1bf76c1157…](https://github.com/Havunen/tlsh_benchmark/blob/83a2b81a832608c4bc1bf76c11576703bb63765e/README.md)

> ├─ construct_tlsh2          19.38 ms      │ 19.48 ms      │ 19.43 ms      │ 19.43 ms      │ 100     │ 100
>
> — [github.com/Havunen/tlsh_benchmark/blob/83a2b81a832608c4bc1bf76c1157…](https://github.com/Havunen/tlsh_benchmark/blob/83a2b81a832608c4bc1bf76c11576703bb63765e/README.md)

> ╰─ construct_tlsh_orig      49.12 ms      │ 49.39 ms      │ 49.25 ms      │ 49.25 ms      │ 100     │ 100
>
> — [github.com/Havunen/tlsh_benchmark/blob/83a2b81a832608c4bc1bf76c1157…](https://github.com/Havunen/tlsh_benchmark/blob/83a2b81a832608c4bc1bf76c11576703bb63765e/README.md)

> ├─ diff_fast_tlsh      4.593 ms      │ 5.878 ms      │ 4.68 ms       │ 4.709 ms      │ 100     │ 100
>
> — [github.com/Havunen/tlsh_benchmark/blob/83a2b81a832608c4bc1bf76c1157…](https://github.com/Havunen/tlsh_benchmark/blob/83a2b81a832608c4bc1bf76c11576703bb63765e/README.md)

> ├─ diff_tlsh2          15.43 ms      │ 16.65 ms      │ 15.52 ms      │ 15.56 ms      │ 100     │ 100
>
> — [github.com/Havunen/tlsh_benchmark/blob/83a2b81a832608c4bc1bf76c1157…](https://github.com/Havunen/tlsh_benchmark/blob/83a2b81a832608c4bc1bf76c11576703bb63765e/README.md)

> ╰─ diff_tlsh_orig      25.46 ms      │ 26.5 ms       │ 25.71 ms      │ 25.8 ms       │ 100     │ 100
>
> — [github.com/Havunen/tlsh_benchmark/blob/83a2b81a832608c4bc1bf76c1157…](https://github.com/Havunen/tlsh_benchmark/blob/83a2b81a832608c4bc1bf76c11576703bb63765e/README.md)

> tlsh2 = { version = "1.0.0", features = ["diff", "fast"] }
>
> — [github.com/Havunen/tlsh_benchmark/blob/83a2b81a832608c4bc1bf76c1157…](https://github.com/Havunen/tlsh_benchmark/blob/83a2b81a832608c4bc1bf76c11576703bb63765e/Cargo.toml)

> tlsh_orig = { git = "https://github.com/dkrisman/tlsh-rs", branch = "main", package = "tlsh" }
>
> — [github.com/Havunen/tlsh_benchmark/blob/83a2b81a832608c4bc1bf76c1157…](https://github.com/Havunen/tlsh_benchmark/blob/83a2b81a832608c4bc1bf76c11576703bb63765e/Cargo.toml)

> [build] rustflags = ["-C", "target-cpu=native"]
>
> — [github.com/Havunen/tlsh_benchmark/blob/83a2b81a832608c4bc1bf76c1157…](https://github.com/Havunen/tlsh_benchmark/blob/83a2b81a832608c4bc1bf76c11576703bb63765e/Cargo.toml)

> This is a Rust port of Trend Micro Locality Sensitive Hash (TLSH)
>
> — [raw.githubusercontent.com/dkrisman/tlsh-rs/main/README.md](https://raw.githubusercontent.com/dkrisman/tlsh-rs/main/README.md)

</details>
