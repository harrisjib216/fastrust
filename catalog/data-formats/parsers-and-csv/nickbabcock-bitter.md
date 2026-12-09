# bitter (bit reader)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Parsers and CSV](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Bit reader 2x to 19x faster than bitstream-io and bitreader on small reads; only bitbuffer keeps up, and it wins at 57 to 63 bits.

| | |
|---|---|
| **Beats** | bitstream-io 4.2.0 and bitreader 0.3.11 (the common Rust bit readers), with bitbuffer 0.11.1, bitvec 1.0.1 and llvm-bitcursor 0.0.3 |
| **Claimed result** | README: "Bitter is the fastest Rust bit reading library even using the safest Auto API". Mean reads per ns from the committed samples (derived from page data), by read size: 1 bit, auto 2.84, manual 4.43, bitstream-io 1.36, bitbuffer 1.13, bitreader 1.08 \| 16 bits, auto 1.86, unchecked 2.30, bitbuffer 1.12, bitstream-io 0.148, bitreader 0.098 \| 32 bits, auto 1.13, bitbuffer 1.12, bitstream-io 0.134, bitreader 0.049 \| 57 bits, auto 0.67, unchecked 0.77, bitbuffer 0.83 \| 64 bits, auto 0.51, unchecked 0.77, bitbuffer 0.38, bitstream-io 0.134. Sample rows: bitter-auto at 16 bits 1835 iterations in 984910 ns, bitstream-io 145 in 971735 ns. |
| **Workload** | Read 1,000 values of N bits (N = 1 to 64) little-endian from a 10,000-byte random buffer per iteration, OR-ing the results; criterion raw samples, plotted as reads per ns. |
| **Metric** | throughput (reads per nanosecond, criterion raw samples) |
| **Toolchain** | criterion 0.6 (rustc version not stated) |
| **Measured** | 2026-06 |
| **Last commit** | 2026-06-25 |
| **Platforms** | Any Rust target; no_std; no dependencies |
| **Install** | cargo add bitter |
| **Links** | [repository](https://github.com/nickbabcock/bitter) · [documentation](https://docs.rs/bitter) · [benchmark](https://github.com/nickbabcock/bitter/blob/573e9afa3d734be0aa7cddb593becceab8138d92/README.md) |

## Verdict

The committed raw criterion samples back the claim against the usual crates: at 16-bit reads even the safe auto API does 1.86 reads/ns against 0.148 for bitstream-io (12.5x) and 0.098 for bitreader (19x), and the manual and unchecked APIs reach 4.4 reads/ns for tiny reads. One overstatement: "fastest even using the safest Auto API" fails for reads of 57 to 63 bits, where bitbuffer beats the auto API (0.83 against 0.67 reads/ns at 57 bits), and the two tie from about 29 bits up.

**Why tier C:** First-party, but the comparison harness and every raw sample are in the repository; the CPU, OS and rustc version are not stated.

## Use it when

- You parse bit-packed formats (game replays, codecs, compressed streams) with many reads under 32 bits
- You can restructure hot loops to refill once and read several fields (manual mode)

## Skip it when

- Most reads are 57 bits or wider, where bitbuffer measured faster than bitter's auto API
- You need std::io::Read-based streaming over non-slice input, which bitstream-io provides

## How it is fast

It keeps a 64-bit lookahead register refilled with one unaligned 8-byte load (variant 4 of Fabian Giesen's bit-reading series), so a read is a mask and a shift. The manual API lets the caller refill once and then peek and consume several fields, and the unchecked refill drops the bounds check when 8 bytes are known to remain, making the loop branch-free.

## What it costs

- Reads are capped at 64 bits; manual mode makes the caller handle lookahead limits (MAX_READ_BITS)
- Unchecked refill is unsafe and needs at least 8 bytes left

## Problems with the evidence

- No hardware, OS or rustc version for the committed data (last updated June 2026)
- The data set is raw samples; the per-size means above were computed from them, as the R script does
- Single benchmark shape: 1,000 reads of the same width in a row, which suits the manual and unchecked APIs
- First-party; no independent benchmark found

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-08</summary>

> * Bitter is the fastest Rust bit reading library even using the safest Auto API
>
> — [github.com/nickbabcock/bitter/blob/573e9afa3d734be0aa7cddb593beccea…](https://github.com/nickbabcock/bitter/blob/573e9afa3d734be0aa7cddb593becceab8138d92/README.md)

> * At large read sizes, differences between the bitter APIs and the next fastest (bitbuffer) start to diminish.
>
> — [github.com/nickbabcock/bitter/blob/573e9afa3d734be0aa7cddb593beccea…](https://github.com/nickbabcock/bitter/blob/573e9afa3d734be0aa7cddb593becceab8138d92/README.md)

> Keep in mind, benchmarks will vary by machine
>
> — [github.com/nickbabcock/bitter/blob/573e9afa3d734be0aa7cddb593beccea…](https://github.com/nickbabcock/bitter/blob/573e9afa3d734be0aa7cddb593becceab8138d92/README.md)

> bit-reading,bitter-auto,16,2000,bytes,984910.0,ns,1835
>
> — [github.com/nickbabcock/bitter/blob/573e9afa3d734be0aa7cddb593beccea…](https://github.com/nickbabcock/bitter/blob/573e9afa3d734be0aa7cddb593becceab8138d92/assets/bitter-benchmark-data.csv)

> bit-reading,bitstream-io,16,2000,bytes,971735.0,ns,145
>
> — [github.com/nickbabcock/bitter/blob/573e9afa3d734be0aa7cddb593beccea…](https://github.com/nickbabcock/bitter/blob/573e9afa3d734be0aa7cddb593becceab8138d92/assets/bitter-benchmark-data.csv)

> bit-reading,bitreader,16,2000,bytes,984749.0,ns,97
>
> — [github.com/nickbabcock/bitter/blob/573e9afa3d734be0aa7cddb593beccea…](https://github.com/nickbabcock/bitter/blob/573e9afa3d734be0aa7cddb593becceab8138d92/assets/bitter-benchmark-data.csv)

> bit-reading,bitbuffer,57,7125,bytes,967036.0,ns,826
>
> — [github.com/nickbabcock/bitter/blob/573e9afa3d734be0aa7cddb593beccea…](https://github.com/nickbabcock/bitter/blob/573e9afa3d734be0aa7cddb593becceab8138d92/assets/bitter-benchmark-data.csv)

> bit-reading,bitter-auto,57,7125,bytes,1016931.0,ns,660
>
> — [github.com/nickbabcock/bitter/blob/573e9afa3d734be0aa7cddb593beccea…](https://github.com/nickbabcock/bitter/blob/573e9afa3d734be0aa7cddb593becceab8138d92/assets/bitter-benchmark-data.csv)

> latency = (iteration_count * 1000) / sample_measured_value,
>
> — [github.com/nickbabcock/bitter/blob/573e9afa3d734be0aa7cddb593beccea…](https://github.com/nickbabcock/bitter/blob/573e9afa3d734be0aa7cddb593becceab8138d92/assets/analysis.R)

> bitreader = "0.3.11" bitstream-io = "4.2.0"
>
> — [github.com/nickbabcock/bitter/blob/573e9afa3d734be0aa7cddb593beccea…](https://github.com/nickbabcock/bitter/blob/573e9afa3d734be0aa7cddb593becceab8138d92/compare/Cargo.toml)

> bitbuffer = "0.11.1"
>
> — [github.com/nickbabcock/bitter/blob/573e9afa3d734be0aa7cddb593beccea…](https://github.com/nickbabcock/bitter/blob/573e9afa3d734be0aa7cddb593becceab8138d92/compare/Cargo.toml)

> const ITER: u64 = 1000;
>
> — [github.com/nickbabcock/bitter/blob/573e9afa3d734be0aa7cddb593beccea…](https://github.com/nickbabcock/bitter/blob/573e9afa3d734be0aa7cddb593becceab8138d92/compare/benches/bench_bits.rs)

> result |= bits.read_var::<u64>(*param)?;
>
> — [github.com/nickbabcock/bitter/blob/573e9afa3d734be0aa7cddb593beccea…](https://github.com/nickbabcock/bitter/blob/573e9afa3d734be0aa7cddb593becceab8138d92/compare/benches/bench_bits.rs)

</details>
