# abomonation (memcpy serialization with in-place pointer fix-up)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Binary serialization](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🔴 abandoned

> Unsafe memcpy-style serializer that was 2.6x-22x faster to encode and 1.4x-24x faster to decode than bincode 1.3 in the 2024 run, at the price of undefined behavior and no releases since 2019.

| | |
|---|---|
| **Beats** | bincode 1.3.3 and 2.0.0-rc.3 in the 2024-09-16 run |
| **Claimed result** | Crate description: high performance; README: things may go really fast, with its own cargo bench at 8,964 ns/iter (4886 MB/s) to encode and 1,232 ns/iter (35551 MB/s) to decode a Vec<Vec<(u64, String)>>. 2024-09-16 run (abomonation 0.7.3) vs bincode 1.3.3: serialize 201.81 µs vs 523.19 µs (log), 237.06 µs vs 5.1936 ms (mesh), 192.53 µs vs 598.65 µs (minecraft_savedata), 485.46 µs vs 3.7112 ms (mk48); deserialize (decode, then clone to owned) 1.4153 ms vs 2.2482 ms, 237.98 µs vs 5.6053 ms, 1.3061 ms vs 1.8552 ms, 2.3052 ms vs 3.9832 ms. bincode 2.0.0-rc: serialize 287.66 µs, 507.90 µs, 308.91 µs, 700.50 µs; deserialize 2.4988 ms, 821.89 µs, 2.1054 ms, 3.8992 ms. Ratios vs bincode 1.3.3: serialize 2.59x-21.91x, deserialize 1.42x-23.55x faster; vs bincode 2: serialize 1.43x-2.14x, deserialize 1.61x-3.45x faster (ratios derived from page data) |
| **Workload** | rust_serialization_benchmark log, mesh, minecraft_savedata and mk48 datasets: abomonation::encode into a cleared, preallocated Vec; 'deserialize' is abomonation::decode (in-place pointer fix-up, unvalidated) followed by a clone into owned values; against bincode through serde (1.3.3) and bincode 2's serde path. |
| **Metric** | time |
| **Hardware** | AMD EPYC 7763 GitHub Actions runner (4 vCPUs) |
| **OS** | Linux (x86_64-unknown-linux-gnu) |
| **Toolchain** | rustc 1.83.0-nightly (2024-09-15); bench profile lto = true; no target-cpu flag |
| **Measured** | 2024-09-16 |
| **Last commit** | 2020-08-29 |
| **Platforms** | same architecture and build on both ends; relies on undefined behavior (padding bytes, unaligned access) |
| **Install** | cargo add abomonation abomonation_derive |
| **Links** | [repository](https://github.com/TimelyDataflow/abomonation) · [documentation](https://docs.rs/abomonation) · [benchmark](https://github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d9cc01f9c5eb0467fe42febee76bc/README.md) |

## Verdict

In the last independent run that included it (2024-09-16) it serialized 2.6x-22x faster than bincode 1.3.3 and decoded plus cloned into owned values 1.4x-24x faster, and it beat bincode 2 on every dataset too. The speed is real, but it comes from undefined behavior the README itself warns about, and the crate has had no release since 2019.

**Why tier A:** Third-party benchmark with public code; rustc nightly, the CPU and lto = true are stated. The numbers are from 2024-09, its last appearance in that benchmark.

## Use it when

- You move trusted data between processes running the same binary on the same architecture, and raw throughput matters more than safety

## Skip it when

- The data could ever be untrusted or read by a different build: decoding is unvalidated and the README says it may be undefined behavior
- You want a maintained, safe crate: in the same run bitcode 0.6.0 serialized log faster (146.18 µs) and deserialized it within 6% (1.4952 ms) with a validating decoder
- Size matters: output was 1.6x bincode's on log (1705800 vs 1045784 bytes)

## How it is fast

Encoding copies each value's in-memory bytes, then follows pointers and appends what they point to; decoding fixes up the internal pointers in place so the buffer can be used as the typed value without parsing. Primitive-only data (like mesh's f32 triangles) needs almost no work.

## What it costs

- Every encode and decode call is unsafe; padding bytes are written out and alignment is not respected on decode
- Not portable: the format is the in-memory layout of one build
- Larger output than compact formats, since strings and vectors keep their 24-byte headers

## Problems with the evidence

- abomonation was removed from rust_serialization_benchmark right after the 2024-09-16 run, so these are its last independent numbers, on a different runner CPU from today's runs
- The 'deserialize' column is unvalidated: abomonation trusts the buffer completely
- The README's own throughput figures count bytes moved, not payload ('not goodput'), and come from an old, undated cargo bench
- Shared cloud runner; single run

## Evidence

<details>
<summary>24 quotes from the sources, checked 2026-12-08</summary>

> description = "A high performance and very unsafe serialization library"
>
> — [github.com/TimelyDataflow/abomonation/blob/c2b23534549a5aa09a70bb47…](https://github.com/TimelyDataflow/abomonation/blob/c2b23534549a5aa09a70bb471379bd436a2f27e1/Cargo.toml)

> When you use Abomonation things may go really fast. That is because it does so little work, and mostly just copies large hunks of memory.
>
> — [github.com/TimelyDataflow/abomonation/blob/c2b23534549a5aa09a70bb47…](https://github.com/TimelyDataflow/abomonation/blob/c2b23534549a5aa09a70bb471379bd436a2f27e1/README.md)

> test vec_u_s_enc    ... bench:       8,964 ns/iter (+/- 1,439) = 4886 MB/s
>
> — [github.com/TimelyDataflow/abomonation/blob/c2b23534549a5aa09a70bb47…](https://github.com/TimelyDataflow/abomonation/blob/c2b23534549a5aa09a70bb471379bd436a2f27e1/README.md)

> test vec_u_s_dec    ... bench:       1,232 ns/iter (+/- 223) = 35551 MB/s
>
> — [github.com/TimelyDataflow/abomonation/blob/c2b23534549a5aa09a70bb47…](https://github.com/TimelyDataflow/abomonation/blob/c2b23534549a5aa09a70bb471379bd436a2f27e1/README.md)

> The `encode` and `decode` methods do things that may be undefined behavior, and you shouldn't stand for that.
>
> — [github.com/TimelyDataflow/abomonation/blob/c2b23534549a5aa09a70bb47…](https://github.com/TimelyDataflow/abomonation/blob/c2b23534549a5aa09a70bb471379bd436a2f27e1/README.md)

> Specifically, `encode` exposes padding bytes to `memcpy`, and `decode` doesn't much respect alignment.
>
> — [github.com/TimelyDataflow/abomonation/blob/c2b23534549a5aa09a70bb47…](https://github.com/TimelyDataflow/abomonation/blob/c2b23534549a5aa09a70bb471379bd436a2f27e1/README.md)

> | [abomonation 0.7.3][abomonation] | 201.81 µs | <span title="unvalidated">*1.4153 ms\**</span> | 1705800 | 520076 | 413395 | 6.7826 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d…](https://github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d9cc01f9c5eb0467fe42febee76bc/README.md)

> | [bincode 1.3.3][bincode1] | 523.19 µs | 2.2482 ms | 1045784 | 373127 | 311761 | 4.8117 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d…](https://github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d9cc01f9c5eb0467fe42febee76bc/README.md)

> | [bincode 2.0.0-rc][bincode] | 287.66 µs | 2.4988 ms | 741295 | 303944 | 257153 | 4.0066 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d…](https://github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d9cc01f9c5eb0467fe42febee76bc/README.md)

> | [abomonation 0.7.3][abomonation] | 237.06 µs | <span title="unvalidated">*237.98 µs\**</span> | 6000024 | 5378514 | 5345890 | 7.5382 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d…](https://github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d9cc01f9c5eb0467fe42febee76bc/README.md)

> | [bincode 1.3.3][bincode1] | 5.1936 ms | 5.6053 ms | 6000008 | 5378500 | 5345890 | 7.3466 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d…](https://github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d9cc01f9c5eb0467fe42febee76bc/README.md)

> | [bincode 2.0.0-rc][bincode] | 507.90 µs | 821.89 µs | 6000005 | 5378497 | 5345897 | 7.4159 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d…](https://github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d9cc01f9c5eb0467fe42febee76bc/README.md)

> | [abomonation 0.7.3][abomonation] | 192.53 µs | <span title="unvalidated">*1.3061 ms\**</span> | 1290592 | 397700 | 339999 | 4.9486 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d…](https://github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d9cc01f9c5eb0467fe42febee76bc/README.md)

> | [bincode 1.3.3][bincode1] | 598.65 µs | 1.8552 ms | 569975 | 240525 | 232423 | 2.8975 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d…](https://github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d9cc01f9c5eb0467fe42febee76bc/README.md)

> | [bincode 2.0.0-rc][bincode] | 308.91 µs | 2.1054 ms | 367413 | 221291 | 206273 | 2.4684 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d…](https://github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d9cc01f9c5eb0467fe42febee76bc/README.md)

> | [abomonation 0.7.3][abomonation] | 485.46 µs | <span title="unvalidated">*2.3052 ms\**</span> | 2984682 | 1398800 | 1264717 | 13.895 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d…](https://github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d9cc01f9c5eb0467fe42febee76bc/README.md)

> | [bincode 1.3.3][bincode1] | 3.7112 ms | 3.9832 ms | 1811011 | 1115281 | 1025627 | 9.8478 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d…](https://github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d9cc01f9c5eb0467fe42febee76bc/README.md)

> | [bincode 2.0.0-rc][bincode] | 700.50 µs | 3.8992 ms | 1372381 | 1091486 | 1037296 | 8.9246 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d…](https://github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d9cc01f9c5eb0467fe42febee76bc/README.md)

> | [abomonation 0.7.3][abomonation] | <span title="unvalidated">*22.740 µs\**</span> | <span title="unvalidated">*40.134 µs\**</span> | ‡ |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d…](https://github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d9cc01f9c5eb0467fe42febee76bc/README.md)

> | [abomonation 0.7.3][abomonation] | <span title="unvalidated">*37.268 µs\**</span> | <span title="unvalidated">*37.242 µs\**</span> | ‡ |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d…](https://github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d9cc01f9c5eb0467fe42febee76bc/README.md)

> black_box((*data).clone());
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d…](https://github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d9cc01f9c5eb0467fe42febee76bc/src/bench_abomonation.rs)

> rustc 1.83.0-nightly (04a318787 2024-09-15)
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d…](https://github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d9cc01f9c5eb0467fe42febee76bc/README.md)

> Model name: AMD EPYC 7763 64-Core Processor
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d…](https://github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d9cc01f9c5eb0467fe42febee76bc/README.md)

> ## Last updated: 2024-9-16 22:40:8
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d…](https://github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d9cc01f9c5eb0467fe42febee76bc/README.md)

</details>
