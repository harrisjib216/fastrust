# modular-bitfield (#[bitfield] macro)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Bitfield structs](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Attribute macro that generates bitfield structs and accessors; its benchmarks show the generated getters and setters running at the same speed as hand-written shift-and-mask code.

| | |
|---|---|
| **Beats** | Hand-written shift-and-mask getters and setters over a [u8; N] for the same layout |
| **Claimed result** | Sum of 10 runs, generated vs hand-written: get_a 3.1119 vs 3.1189 ns; get_f 3.1164 vs 3.1221 ns; set_a 15.855 vs 15.907 ns; set_b 20.567 vs 20.384 ns; set_d 12.376 vs 12.472 ns; set_f 6.1769 vs 6.1962 ns (Criterion medians). |
| **Workload** | A 64-bit #[bitfield] struct with fields of 9, 6, 13, 1, 3 and 32 bits (fields spanning byte boundaries); each getter and setter called 10 times per sample against an equivalent hand-written struct |
| **Metric** | time (ns per 10 calls, Criterion) |
| **Toolchain** | cargo bench (rustc version not stated) |
| **Measured** | 2020-10-18 |
| **Last commit** | 2025-12-06 |
| **Platforms** | All Rust targets; no_std; MSRV 1.76 |
| **Install** | cargo add modular-bitfield |
| **Links** | [repository](https://github.com/modular-bitfield/modular-bitfield) · [documentation](https://docs.rs/modular-bitfield) · [benchmark](https://github.com/modular-bitfield/modular-bitfield/blob/3eb7cfce96abc4f0ec2ce05e534d54365e271703/README.md) |

## Verdict

The claim is parity, not a speedup, and the published Criterion runs back it: the six generated getters and six setters were within about 1% of the hand-written ones (for example get_a 3.1119 vs 3.1189 ns, set_b 20.567 vs 20.384 ns), so the macro costs nothing at run time on this struct.

**Why tier C:** First-party Criterion results with the hand-written comparison code in the repository; no CPU, OS or rustc version alongside the README figures, which date from October 2020.

## Use it when

- You define packed register, protocol or file-format layouts and want typed accessors without writing the masks by hand
- You want compile-time checking of field widths at no runtime cost

## Skip it when

- You expect it to be faster than hand-written code: the claim and the data are parity
- Compile time matters and you have only one or two small layouts: the proc macro adds build time

## How it is fast

The macro expands to the same byte-array storage and shift/mask arithmetic a person would write, with field widths and offsets known at compile time, so LLVM optimises both versions to the same instructions; there is no runtime layout description to interpret.

## What it costs

- Proc-macro dependency (syn and quote) at build time
- Setters on the generated API check value ranges, as the hand-written code here does with assert!, so both pay for a bounds check

## Problems with the evidence

- The README figures are from October 2020 and an older version; the comparison benchmark in the repository now uses its own harness rather than Criterion
- One struct layout; no CPU or compiler named
- The README also claims parity or better against the bitfield crate, but the linked results gist holds only the crate's own benchmarks, not that comparison
- Independent run (2026, by the author of the competing bitcram crate; Criterion, modular-bitfield 0.13, one unnamed machine, a 32-bit struct of 4-, 4-, 8- and 16-bit fields): modular-bitfield packed in 967 ps, unpacked in 1.54 ns and round-tripped in 1.99 ns, level with bitfield-struct (970 ps, 1.55 ns, 2.00 ns) and bitcram (934 ps, 1.61 ns, 2.00 ns); it has no hand-written baseline, so it supports parity with peer crates rather than with hand-written code.

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-10</summary>

> - **Speed:** Generated code is as fast as handwritten code. (See benchmarks below.)
>
> — [github.com/modular-bitfield/modular-bitfield/blob/3eb7cfce96abc4f0e…](https://github.com/modular-bitfield/modular-bitfield/blob/3eb7cfce96abc4f0ec2ce05e534d54365e271703/README.md)

> We can conclude that the macro-generated code is as fast as hand-written code would be.
>
> — [github.com/modular-bitfield/modular-bitfield/blob/3eb7cfce96abc4f0e…](https://github.com/modular-bitfield/modular-bitfield/blob/3eb7cfce96abc4f0ec2ce05e534d54365e271703/README.md)

> **Note:** All benchmarks timing results sum 10 runs each.
>
> — [github.com/modular-bitfield/modular-bitfield/blob/3eb7cfce96abc4f0e…](https://github.com/modular-bitfield/modular-bitfield/blob/3eb7cfce96abc4f0ec2ce05e534d54365e271703/README.md)

> get_a/generated     time:   [3.0990 ns 3.1119 ns 3.1263 ns] get_a/handwritten   time:   [3.1072 ns 3.1189 ns 3.1318 ns]
>
> — [github.com/modular-bitfield/modular-bitfield/blob/3eb7cfce96abc4f0e…](https://github.com/modular-bitfield/modular-bitfield/blob/3eb7cfce96abc4f0ec2ce05e534d54365e271703/README.md)

> get_f/generated     time:   [3.1064 ns 3.1164 ns 3.1269 ns] get_f/handwritten   time:   [3.1067 ns 3.1221 ns 3.1404 ns]
>
> — [github.com/modular-bitfield/modular-bitfield/blob/3eb7cfce96abc4f0e…](https://github.com/modular-bitfield/modular-bitfield/blob/3eb7cfce96abc4f0ec2ce05e534d54365e271703/README.md)

> set_a/generated     time:   [15.784 ns 15.855 ns 15.932 ns] set_a/handwritten   time:   [15.841 ns 15.907 ns 15.980 ns]  set_b/generated     time:   [20.496 ns 20.567 ns 20.643 ns] set_b/handwritten   time:   [20.319 ns 20.384 ns 20.454 ns]
>
> — [github.com/modular-bitfield/modular-bitfield/blob/3eb7cfce96abc4f0e…](https://github.com/modular-bitfield/modular-bitfield/blob/3eb7cfce96abc4f0ec2ce05e534d54365e271703/README.md)

> set_d/generated     time:   [12.325 ns 12.376 ns 12.429 ns] set_d/handwritten   time:   [12.416 ns 12.472 ns 12.541 ns]
>
> — [github.com/modular-bitfield/modular-bitfield/blob/3eb7cfce96abc4f0e…](https://github.com/modular-bitfield/modular-bitfield/blob/3eb7cfce96abc4f0ec2ce05e534d54365e271703/README.md)

> set_f/generated     time:   [6.1466 ns 6.1769 ns 6.2127 ns] set_f/handwritten   time:   [6.1467 ns 6.1962 ns 6.2670 ns]
>
> — [github.com/modular-bitfield/modular-bitfield/blob/3eb7cfce96abc4f0e…](https://github.com/modular-bitfield/modular-bitfield/blob/3eb7cfce96abc4f0ec2ce05e534d54365e271703/README.md)

> pub a: B9,  // Spans 2 bytes.
>
> — [github.com/modular-bitfield/modular-bitfield/blob/3eb7cfce96abc4f0e…](https://github.com/modular-bitfield/modular-bitfield/blob/3eb7cfce96abc4f0ec2ce05e534d54365e271703/README.md)

> assert!(new_val < (0x01 << 9));
>
> — [github.com/modular-bitfield/modular-bitfield/blob/3eb7cfce96abc4f0e…](https://github.com/modular-bitfield/modular-bitfield/blob/3eb7cfce96abc4f0ec2ce05e534d54365e271703/benches/utils/handwritten.rs)

> Compared against similar crates packing 4 fields (4-bit + 4-bit + 8-bit + 16-bit = 32 bits total):
>
> — [raw.githubusercontent.com/malt03/bitcram/cbd44686161fd91cf460c8f26e…](https://raw.githubusercontent.com/malt03/bitcram/cbd44686161fd91cf460c8f26e1547d0cfcedb5b/README.md)

> | modular-bitfield | 967 ps | 1.54 ns | 1.99 ns | 4 bytes |
>
> — [raw.githubusercontent.com/malt03/bitcram/cbd44686161fd91cf460c8f26e…](https://raw.githubusercontent.com/malt03/bitcram/cbd44686161fd91cf460c8f26e1547d0cfcedb5b/README.md)

> | bitfield-struct | 970 ps | 1.55 ns | 2.00 ns | 4 bytes |
>
> — [raw.githubusercontent.com/malt03/bitcram/cbd44686161fd91cf460c8f26e…](https://raw.githubusercontent.com/malt03/bitcram/cbd44686161fd91cf460c8f26e1547d0cfcedb5b/README.md)

> The three bit-packers are essentially equivalent.
>
> — [raw.githubusercontent.com/malt03/bitcram/cbd44686161fd91cf460c8f26e…](https://raw.githubusercontent.com/malt03/bitcram/cbd44686161fd91cf460c8f26e1547d0cfcedb5b/README.md)

> modular-bitfield = "0.13"
>
> — [github.com/malt03/bitcram/blob/cbd44686161fd91cf460c8f26e1547d0cfce…](https://github.com/malt03/bitcram/blob/cbd44686161fd91cf460c8f26e1547d0cfcedb5b/bitcram_bench/Cargo.toml)

</details>
