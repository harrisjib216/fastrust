# lz4rip (safe-Rust LZ4, derived from lz4_flex)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Zstandard, LZ4, Snappy and Brotli](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Safe-Rust LZ4 forked from lz4_flex; its own table shows compression 1.15x faster than C lz4 for 8% larger output, not the 1.5-1.6x its README headline claims.

| | |
|---|---|
| **Beats** | C lz4 1.10.0 (bundled through the lzzzz bindings, LZ4_compress_fast_continue) and lz4_flex 0.14.2 with default (safe) features, LZ4 block format |
| **Claimed result** | README: Fast compression '1.5-1.6x as fast as C lz4, for about 9% larger output'; Standard has 'lz4_flex's output size, 1.3-1.4x as fast'; decoding '1.4x as fast as lz4_flex' and on an Apple M5 '1.25x as fast as C lz4'; small messages 2-3x as fast as C lz4 from 256 B to 8 KiB. Table, 12 Silesia files, one core: Fast 584 MB/s compress and 3136 MB/s decompress on the i7, 1207 MB/s compress on the M5, 51.5% output; Standard 516 / 3061 / 1097 MB/s, 48.0%; lz4_flex 0.14.2 440 / 2385 / 936 MB/s, 47.7%; C lz4 1.10.0 507 / 3332 / 1022 MB/s, 47.6%. Fast vs C lz4 compression 1.15x on the i7 and 1.18x on the M5, decompression 0.94x on the i7; Standard vs lz4_flex compression 1.17x on both machines; Fast vs lz4_flex decompression 1.31x (ratios derived from page data) |
| **Workload** | The 12 Silesia corpus files compressed whole as LZ4 blocks on one core, compressor state reused, each codec decoding its own output; MB/s over the whole corpus. Separate charts cover slices from 64 B to 1 MiB, 2 KiB dictionaries and incompressible files. |
| **Metric** | throughput |
| **Hardware** | Intel Core i7-8700B @ 3.20 GHz (performance governor, turbo off); Apple M5 in a Debian 13 VM |
| **OS** | Debian 13 (VM on the Apple M5); x86_64 Linux on the i7 |
| **Toolchain** | Release build with RUSTFLAGS="-C llvm-args=-x86-branches-within-32B-boundaries" (JCC erratum mitigation) for the x86_64 charts; rustc version not stated |
| **Measured** | 2026-12 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Any Rust target; no_std without alloc, 32-bit and wasm32 (also published to npm and JSR); MSRV 1.88 |
| **Install** | cargo add lz4rip |
| **Links** | [repository](https://github.com/paddor/lz4rip) · [documentation](https://docs.rs/lz4rip) · [benchmark](https://github.com/paddor/lz4rip/blob/cf0147600b05fe6cb8fd5c8a0247ca76b5f92a91/README.md) |

## Verdict

The README's headline says lz4rip compresses '1.5-1.6x as fast as C lz4', but its own whole-corpus table shows the Fast profile at 584 vs 507 MB/s on an i7-8700B (1.15x) and 1207 vs 1022 MB/s on an Apple M5 (1.18x), for 51.5% output against 47.6%. It decodes slower than C lz4 on the i7 (3136 vs 3332 MB/s). Against lz4_flex the lead holds but is smaller than stated: Standard compresses 1.17x faster to about the same size, where the README says 1.3-1.4x, and Fast decodes 1.31x faster, where it says 1.4x (ratios derived from page data). The larger multiples come from small slices and incompressible files.

**Why tier C:** First-party numbers in a text table, with the CPUs, governor settings, RUSTFLAGS and a public bench example in the repository; no rustc version is stated and nobody outside the project has rerun it.

## Use it when

- You compress many small messages (256 B to 32 KiB), where the README reports 1.3-1.6x over lz4_flex and 2-3x over C lz4
- You need LZ4 with no unsafe code and no C toolchain, and lz4_flex's safe build is too slow
- Your data contains incompressible stretches, which the Fast profile's quicker skipping passes through several times faster

## Skip it when

- You mostly decompress large blocks on x86_64: C lz4 decoded 3332 MB/s against lz4rip's 3136 MB/s in the same table
- Output size matters: the default Fast profile wrote 51.5% of input against 47.6% for C lz4
- You need a long track record: the crate's history starts in June 2026

## How it is fast

After a failed match the compressor skips ahead faster than C lz4 or lz4_flex (skip shift 3 in the Fast profile against 6 and 5), so incompressible input passes through several times faster at a few points of ratio. It hashes 5 bytes of an 8-byte load for fewer collisions in its small 8 KB tables, reuses and zeroes tables by writing instead of reallocating, and compiles one specialized encoder loop per combination of table, dictionary and skip settings through const generics. The decoder has a fast loop modelled on C lz4's LZ4_FAST_DEC_LOOP that copies fixed-size chunks, written in safe Rust with each read placed under a test the compiler can use to drop bounds checks. The x86_64 numbers also use LLVM's JCC-erratum alignment flag, which the README credits with up to 26% on Skylake-family CPUs.

## What it costs

- Faster compression in the default profile comes with a worse ratio than C lz4 and lz4_flex
- Profiles (Fast, Standard, Ratio) are a speed/size choice the caller has to make
- Very young project with frequent releases (0.12.18 at this check)

## Problems with the evidence

- No source in the repository shows how the '1.5-1.6x as fast as C lz4' headline was computed; the whole-corpus table in the same README shows 1.15x (i7) and 1.18x (M5)
- The Fast profile buys its compression speed with about 8% larger output (51.5% vs 47.6%)
- All numbers are the author's, on one Intel and one Apple machine, with the M5 run inside a Debian VM
- The x86_64 charts are built with the JCC-erratum flag; applications that build without it on Skylake-family CPUs will see less
- The README says each codec decodes its own output, so decode speeds compare different compressed streams
- Cmdr, an application that switched from lz4_flex to lz4rip 0.12.10 (a user, not a competitor), measured it in November 2026 on an M3 Max in lz4rip's ratio profile rather than Fast or Standard: output 4-10% smaller than lz4_flex, compression 1-26% slower (478 vs 649 MB/s on a source tarball, best of three), decompression 2.5 vs 2.0 GB/s, and no measurable end-to-end gain for ADB file transfers to a phone.

## Evidence

<details>
<summary>24 quotes from the sources, checked 2026-12-10</summary>

> Fast LZ4 compression for Rust with no `unsafe`. Originally derived from [lz4_flex](https://github.com/PSeitz/lz4_flex).
>
> — [github.com/paddor/lz4rip/blob/cf0147600b05fe6cb8fd5c8a0247ca76b5f92…](https://github.com/paddor/lz4rip/blob/cf0147600b05fe6cb8fd5c8a0247ca76b5f92a91/README.md)

> - **Fast compression.** 1.5-1.6x as fast as C lz4, for about 9% larger output.
>
> — [github.com/paddor/lz4rip/blob/cf0147600b05fe6cb8fd5c8a0247ca76b5f92…](https://github.com/paddor/lz4rip/blob/cf0147600b05fe6cb8fd5c8a0247ca76b5f92a91/README.md)

> - **Small messages.** 2-3x as fast as C lz4 from 256 B to 8 KiB, with or   without a dictionary.
>
> — [github.com/paddor/lz4rip/blob/cf0147600b05fe6cb8fd5c8a0247ca76b5f92…](https://github.com/paddor/lz4rip/blob/cf0147600b05fe6cb8fd5c8a0247ca76b5f92a91/README.md)

> - **lz4_flex's ratio, faster.** The `Standard` profile writes lz4_flex's   output size, 1.3-1.4x as fast.
>
> — [github.com/paddor/lz4rip/blob/cf0147600b05fe6cb8fd5c8a0247ca76b5f92…](https://github.com/paddor/lz4rip/blob/cf0147600b05fe6cb8fd5c8a0247ca76b5f92a91/README.md)

> - **Fast decoding.** 1.4x as fast as lz4_flex. On an Apple M5, 1.25x as fast   as C lz4.
>
> — [github.com/paddor/lz4rip/blob/cf0147600b05fe6cb8fd5c8a0247ca76b5f92…](https://github.com/paddor/lz4rip/blob/cf0147600b05fe6cb8fd5c8a0247ca76b5f92a91/README.md)

> Single core, i7-8700B and Apple M5 (Debian 13 VM), state reused between messages. Each codec decodes its own output.
>
> — [github.com/paddor/lz4rip/blob/cf0147600b05fe6cb8fd5c8a0247ca76b5f92…](https://github.com/paddor/lz4rip/blob/cf0147600b05fe6cb8fd5c8a0247ca76b5f92a91/README.md)

> On Skylake through Comet Lake, build with the JCC erratum mitigation: up to 26% faster, same output. The x86_64 charts use it.
>
> — [github.com/paddor/lz4rip/blob/cf0147600b05fe6cb8fd5c8a0247ca76b5f92…](https://github.com/paddor/lz4rip/blob/cf0147600b05fe6cb8fd5c8a0247ca76b5f92a91/README.md)

> RUSTFLAGS="-C llvm-args=-x86-branches-within-32B-boundaries" cargo build --release
>
> — [github.com/paddor/lz4rip/blob/cf0147600b05fe6cb8fd5c8a0247ca76b5f92…](https://github.com/paddor/lz4rip/blob/cf0147600b05fe6cb8fd5c8a0247ca76b5f92a91/README.md)

> 12 Silesia files, whole, one core:
>
> — [github.com/paddor/lz4rip/blob/cf0147600b05fe6cb8fd5c8a0247ca76b5f92…](https://github.com/paddor/lz4rip/blob/cf0147600b05fe6cb8fd5c8a0247ca76b5f92a91/README.md)

> | | output | compress, i7 | decompress, i7 | compress, M5 |
>
> — [github.com/paddor/lz4rip/blob/cf0147600b05fe6cb8fd5c8a0247ca76b5f92…](https://github.com/paddor/lz4rip/blob/cf0147600b05fe6cb8fd5c8a0247ca76b5f92a91/README.md)

> | lz4rip `Fast` | 51.5% | 584 MB/s | 3136 MB/s | 1207 MB/s |
>
> — [github.com/paddor/lz4rip/blob/cf0147600b05fe6cb8fd5c8a0247ca76b5f92…](https://github.com/paddor/lz4rip/blob/cf0147600b05fe6cb8fd5c8a0247ca76b5f92a91/README.md)

> | lz4rip `Standard` | 48.0% | 516 MB/s | 3061 MB/s | 1097 MB/s |
>
> — [github.com/paddor/lz4rip/blob/cf0147600b05fe6cb8fd5c8a0247ca76b5f92…](https://github.com/paddor/lz4rip/blob/cf0147600b05fe6cb8fd5c8a0247ca76b5f92a91/README.md)

> | lz4_flex 0.14.2 | 47.7% | 440 MB/s | 2385 MB/s | 936 MB/s |
>
> — [github.com/paddor/lz4rip/blob/cf0147600b05fe6cb8fd5c8a0247ca76b5f92…](https://github.com/paddor/lz4rip/blob/cf0147600b05fe6cb8fd5c8a0247ca76b5f92a91/README.md)

> | C lz4 1.10.0 | 47.6% | 507 MB/s | 3332 MB/s | 1022 MB/s |
>
> — [github.com/paddor/lz4rip/blob/cf0147600b05fe6cb8fd5c8a0247ca76b5f92…](https://github.com/paddor/lz4rip/blob/cf0147600b05fe6cb8fd5c8a0247ca76b5f92a91/README.md)

> On 256 B-32 KiB slices it compresses   1.3-1.6x and decodes 1.3-1.6x as fast.
>
> — [github.com/paddor/lz4rip/blob/cf0147600b05fe6cb8fd5c8a0247ca76b5f92…](https://github.com/paddor/lz4rip/blob/cf0147600b05fe6cb8fd5c8a0247ca76b5f92a91/README.md)

> - **No `unsafe`.** Every crate is `#![forbid(unsafe_code)]`.
>
> — [github.com/paddor/lz4rip/blob/cf0147600b05fe6cb8fd5c8a0247ca76b5f92…](https://github.com/paddor/lz4rip/blob/cf0147600b05fe6cb8fd5c8a0247ca76b5f92a91/README.md)

> Intel Core i7-8700B @ 3.20GHz, performance governor, turbo off
>
> — [github.com/paddor/lz4rip/blob/cf0147600b05fe6cb8fd5c8a0247ca76b5f92…](https://github.com/paddor/lz4rip/blob/cf0147600b05fe6cb8fd5c8a0247ca76b5f92a91/doc/charts/x86_64/tradeoff.svg)

> lzzzz = "2.0.0"
>
> — [github.com/paddor/lz4rip/blob/cf0147600b05fe6cb8fd5c8a0247ca76b5f92…](https://github.com/paddor/lz4rip/blob/cf0147600b05fe6cb8fd5c8a0247ca76b5f92a91/Cargo.toml)

> rust-version = "1.88"
>
> — [github.com/paddor/lz4rip/blob/cf0147600b05fe6cb8fd5c8a0247ca76b5f92…](https://github.com/paddor/lz4rip/blob/cf0147600b05fe6cb8fd5c8a0247ca76b5f92a91/Cargo.toml)

> byte every `1 << SKIP` misses. C lz4 uses 6, lz4_flex 5. The `Fast` profile uses 3, so incompressible input passes through several times faster, for a few points of ratio.
>
> — [github.com/paddor/lz4rip/blob/cf0147600b05fe6cb8fd5c8a0247ca76b5f92…](https://github.com/paddor/lz4rip/blob/cf0147600b05fe6cb8fd5c8a0247ca76b5f92a91/DESIGN.md)

> Cmdr's codec is now `lz4rip` (0.12.10), with pushes in its ratio profile, 2026-11-28.
>
> — [github.com/getcmdr/cmdr/blob/a73111af6ea9d824a382f738438c84c51f87aa…](https://github.com/getcmdr/cmdr/blob/a73111af6ea9d824a382f738438c84c51f87aa2d/docs/notes/adb-sendrecv-compression-2026-10-30.md)

> across larger compressible inputs on an M3 Max it was 4–10% smaller than `lz4_flex` and compressed 1–14% slower.
>
> — [github.com/getcmdr/cmdr/blob/a73111af6ea9d824a382f738438c84c51f87aa…](https://github.com/getcmdr/cmdr/blob/a73111af6ea9d824a382f738438c84c51f87aa2d/docs/notes/adb-sendrecv-compression-2026-10-30.md)

> **Codec alone on this Mac** (same files, best of three, in memory): `lz4rip` encodes the tarball at 478 MB/s against `lz4_flex`'s 649 (26% slower, more than the 1–14% above) and decodes it at 2.5 GB/s against 2.0.
>
> — [github.com/getcmdr/cmdr/blob/a73111af6ea9d824a382f738438c84c51f87aa…](https://github.com/getcmdr/cmdr/blob/a73111af6ea9d824a382f738438c84c51f87aa2d/docs/notes/adb-sendrecv-compression-2026-10-30.md)

> Verdict: no measurable speedup on the phone.
>
> — [github.com/getcmdr/cmdr/blob/a73111af6ea9d824a382f738438c84c51f87aa…](https://github.com/getcmdr/cmdr/blob/a73111af6ea9d824a382f738438c84c51f87aa2d/docs/notes/adb-sendrecv-compression-2026-10-30.md)

</details>
