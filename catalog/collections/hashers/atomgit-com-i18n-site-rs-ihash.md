# ihash (AES-based non-cryptographic hash)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Hashers for maps and sets](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MulanPSL-2.0` · 🟢 active

> AES-round hasher that roughly doubles std SipHash on u64 HashMap keys and passes SMHasher3, but FxHash and foldhash match or beat it in HashMaps.

| | |
|---|---|
| **Beats** | std's HashMap hasher (RandomState, SipHash-1-3), plus foldhash, gxhash 4, xxh3, ahash, rapidhash and rustc-hash's FxHash |
| **Claimed result** | HashMap with 10,000 keys, geometric mean across hosts, Mop/s (u64 / short string / URL / overall): ihash 128.6 / 33.3 / 24.9 / 47.4; std 61.6 / 26.3 / 16.4 / 29.9; fxhash 139.0 / 33.6 / 24.6 / 48.6; foldhash_fast 122.4 / 33.0 / 23.7 / 45.7. That is about 1.6x std overall and about 2.1x on u64 keys (derived from page data). Slice hashing geometric mean, GiB/s: ihash 17.66, gxhash4 16.42, foldhash_fast 8.87, xxh3 7.86. The forum announcement reported 19.84 GiB/s against gxhash4 17.74, foldhash_fast 10.07 and xxh3 8.45 on four hosts |
| **Workload** | Hashing byte slices of 4 B to 256 KiB (short, long and random-length sets) and HashMap read/write mixes over 10,000 keys (u64, short strings and 32-59 B URLs), on six hosts: Apple M2 Max, Intel Xeon Platinum 8269CY, AMD EPYC, Qualcomm SDM845, ARM Neoverse-N1 and Intel Core i7-10510U; results are geometric means across hosts. |
| **Metric** | throughput (GiB/s, Mop/s) |
| **Hardware** | Six hosts: Apple M2 Max, Intel Xeon Platinum 8269CY, AMD EPYC, Qualcomm SDM845, ARM Neoverse-N1, Intel Core i7-10510U |
| **Toolchain** | Not stated; the README recommends building with -C target-feature=+aes (+sse2 or +neon) so AES can be inlined |
| **Measured** | 2026-12 |
| **Last commit** | 2026-12-04 |
| **Platforms** | x86_64, x86 and aarch64 with hardware AES; scalar T-table and fearless_simd fallbacks elsewhere (RISC-V, WebAssembly); no_std; C ABI |
| **Install** | cargo add ihash |
| **Links** | [repository](https://atomgit.com/i18n-site/rs) · [documentation](https://docs.rs/ihash) · [benchmark](https://docs.rs/crate/ihash/0.2.5/source/README.md) |

## Verdict

Against std's SipHash the gain is real: 47.4 vs 29.9 Mop/s geometric mean on the HashMap mix across six hosts, about 2x on u64 keys. But 'the fastest' is narrow and conditional: FxHash is faster in that same HashMap table (48.6), foldhash_fast is within 4%, gxhash is within 8% on slice throughput, and the 'fastest' title rests on excluding hashers that fail SMHasher3. The README also tells users to build with -C target-feature=+aes, without saying whether the published numbers used it.

**Why tier C:** First-party, run through the authors' own smhasher3 crate on six named hosts; no rustc version or RUSTFLAGS for the runs are stated, and the repository is on atomgit, which cannot be cloned anonymously (the crate source is on crates.io).

## Use it when

- HashMaps keyed by strings or integers where std's SipHash shows up in profiles and you want a replacement that still passes the SMHasher3 quality suites (FxHash and foldhash_fast don't)
- You need the same digest on every platform (x86, ARM, WebAssembly) or a 128/256-bit or extendable output from one fast hash

## Skip it when

- Integer-keyed maps in trusted code: FxHash was faster in the same table (139.0 vs 128.6 Mop/s on u64)
- You can't set target-feature=+aes and run on older or embedded CPUs, where it falls back to a scalar T-table
- You need HashDoS resistance with a cryptographic argument: it is explicitly non-cryptographic

## How it is fast

Every 16 bytes go through at least one hardware AES round (gxhash's idea), several lanes are processed in parallel (from lanehash) and the state is folded into one register (from foldhash); with +aes enabled at compile time short keys inline to native AES instructions, and on x86_64 long inputs switch at runtime to AVX/VAES paths.

## What it costs

- Relies on hardware AES for its speed; the portable fallback is much slower
- A new hash with no third-party cryptanalysis of its distribution beyond SMHasher3

## Problems with the evidence

- All numbers come from the authors' own smhasher3 crate; the toolchain and whether +aes was enabled for the runs are not stated
- The headline moved between the forum post (19.84 GiB/s, four hosts) and the current README (17.66 GiB/s, six hosts)
- 'Fastest' is defined among hashers that pass SMHasher3; fxhash, foldhash_fast and gxhash4 fail some suites and are excluded from that claim
- Licensed MulanPSL-2.0, which some organisations will need to review

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-08</summary>

> The following summarizes the cross-platform geometric mean performance of 6 tested hosts (Apple M2 Max, Intel Xeon Platinum 8269CY, AMD EPYC, Qualcomm Technologies, Inc SDM845, ARM Neoverse-N1, and Intel Core i7-10510U).
>
> — [docs.rs/crate/ihash/0.2.5/source/README.md](https://docs.rs/crate/ihash/0.2.5/source/README.md)

> | ihash         |                  6.92 |                      39.40 |               4.15 |          17.66 | | gxhash4       |                  6.26 |                      37.50 |               4.02 |          16.42 | | foldhash_fast |                  5.31 |                      13.77 |               3.51 |           8.87 |
>
> — [docs.rs/crate/ihash/0.2.5/source/README.md](https://docs.rs/crate/ihash/0.2.5/source/README.md)

> | xxh3          |                  4.04 |                      13.93 |               2.59 |           7.86 |
>
> — [docs.rs/crate/ihash/0.2.5/source/README.md](https://docs.rs/crate/ihash/0.2.5/source/README.md)

> `HashMap` multi-key cross-host geometric mean throughput (10,000 keys, including 32..=59 B URLs, unit: Mop/s; higher is faster):
>
> — [docs.rs/crate/ihash/0.2.5/source/README.md](https://docs.rs/crate/ihash/0.2.5/source/README.md)

> | Hasher           | u64 R/W | Short string R/W | URL R/W | Overall geometric mean |
>
> — [docs.rs/crate/ihash/0.2.5/source/README.md](https://docs.rs/crate/ihash/0.2.5/source/README.md)

> | fxhash           |   139.0 |             33.6 |    24.6 |                   48.6 | | ihash            |   128.6 |             33.3 |    24.9 |                   47.4 | | foldhash_fast    |   122.4 |             33.0 |    23.7 |                   45.7 |
>
> — [docs.rs/crate/ihash/0.2.5/source/README.md](https://docs.rs/crate/ihash/0.2.5/source/README.md)

> | std              |    61.6 |             26.3 |    16.4 |                   29.9 |
>
> — [docs.rs/crate/ihash/0.2.5/source/README.md](https://docs.rs/crate/ihash/0.2.5/source/README.md)

> - `fxhash` and `foldhash_fast` omit or simplify the avalanche finalization to accelerate short-key read/write operations and therefore failed the `SMHasher3` checks.
>
> — [docs.rs/crate/ihash/0.2.5/source/README.md](https://docs.rs/crate/ihash/0.2.5/source/README.md)

> - Rust compiles to the lowest common instruction baseline by default; without `+aes`, hardware AES must be dispatched through a runtime function-pointer table, and the compiler cannot inline it into `HashMap` probe loops or `<= 128 B` short-key call sites.
>
> — [docs.rs/crate/ihash/0.2.5/source/README.md](https://docs.rs/crate/ihash/0.2.5/source/README.md)

> `ihash` combines [gxhash](https://docs.rs/gxhash)'s single-instruction AES round-function diffusion, [lanehash](https://crates.io/crates/lanehash)'s multi-lane parallel striding, and [foldhash](https://docs.rs/foldhash)'s single-register state folding, ensuring every 16 bytes of input undergo at least one full AES state transformation.
>
> — [docs.rs/crate/ihash/0.2.5/source/README.md](https://docs.rs/crate/ihash/0.2.5/source/README.md)

> In a 4-host benchmark (Apple M2 Max, Intel Xeon Platinum 8269CY, AMD EPYC, ARM Neoverse-N1), geometric-mean slice throughput is 19.84 GiB/s (gxhash4 17.74, foldhash_fast 10.07, xxh3 8.45).
>
> — [users.rust-lang.org/t/ihash-the-fastest-high-quality-non-cryptograp…](https://users.rust-lang.org/t/ihash-the-fastest-high-quality-non-cryptographic-hash/143791)

</details>
