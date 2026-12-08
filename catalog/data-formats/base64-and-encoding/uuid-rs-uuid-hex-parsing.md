# uuid 1.23.5+ (branchless hex parsing and formatting)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Base64, hex and encoding](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `Apache-2.0 OR MIT` · 🟢 active

> uuid 1.23.5 replaced table-driven hex parsing with branchless auto-vectorized code: about half the instructions to parse a UUID string, no API change.

| | |
|---|---|
| **Beats** | uuid 1.23.4 and earlier, which parsed and formatted UUID strings a byte at a time through hex lookup tables; uuid-simd 0.8 as the SIMD alternative |
| **Claimed result** | uuid pull request for 1.23.5, before -> after, instructions: parse_random 261 -> 112, parse_random_hyphenated 271 -> 134, parse_urn 290 -> 152, encode_simple 131 -> 61, encode_hyphen 139 -> 81, encode_urn 152 -> 127, Display (simple) 296 -> 236, Display (hyphenated) 304 -> 252, Display (urn) 303 -> 254; time (ns/iter): parse_random 40 -> 14, parse_random_hyphenated 37 -> 29, parse_urn 38 -> 30, encode_simple 12.4 -> 0.7, encode_hyphen 6.6 -> 1.8, encode_urn 7.1 -> 2.0, Display (simple) 25.0 -> 16.5, Display (hyphenated) 26 -> 22, Display (urn) 29 -> 27. simd-benches, AMD EPYC 7763, July 2024, uuid-simd vs uuid before the change: parse simple 16.253 vs 29.497 ns, hyphenated 17.395 vs 30.080 ns; format simple 19.084 vs 26.190 ns, hyphenated 22.809 vs 28.923 ns. Ratios: parsing 2.3x, 2.0x and 1.9x fewer instructions and 2.9x, 1.3x and 1.3x less time; formatting 1.2x to 2.1x fewer instructions; uuid-simd parsed 1.8x and 1.7x faster than the old uuid (derived from page data) |
| **Workload** | Uuid::parse_str on one fixed 32-character, 36-character hyphenated and URN string; encode_lower into a stack buffer and write! through Display for the simple, hyphenated and URN forms. Instruction counts from Callgrind with inputs and outputs passed through black_box; times from libtest #[bench], where the parse inputs are string literals not hidden from the optimizer. |
| **Metric** | instructions and time per call |
| **Hardware** | Not stated for the PR; AMD EPYC 7763 (GitHub Actions runner) for simd-benches |
| **OS** | Linux for simd-benches; not stated for the PR |
| **Toolchain** | gungraun 0.19.2 under Valgrind Callgrind and libtest #[bench] (nightly), rustc version not stated; simd-benches: rustc 1.81.0-nightly (ed7e35f34 2024-07-06) with a uuid 1.x requirement and no lockfile |
| **Measured** | 2026-07-10 |
| **Last commit** | 2026-11-22 |
| **Platforms** | Any target; the loops auto-vectorize to SSE2 on x86_64 and NEON on aarch64; no_std; MSRV 1.85 at 1.23.5, 1.89 at 1.29 |
| **Install** | cargo update -p uuid (1.23.5 or later) |
| **Links** | [repository](https://github.com/uuid-rs/uuid) · [documentation](https://docs.rs/uuid) · [benchmark](https://patch-diff.githubusercontent.com/raw/uuid-rs/uuid/pull/894.patch) |

## Verdict

The change merged for uuid 1.23.5 (July 2026) cut Callgrind instruction counts 2.3x for parsing a simple UUID, 2.0x for hyphenated and 1.9x for URN strings, and 1.2x to 2.1x for formatting, with wall-clock parse times of 40 to 14 ns (simple) and 37 to 29 ns (hyphenated). It needs no code change: Uuid::parse_str, FromStr and Display all use the new paths. The 0.7 ns encode_simple figure looks like a benchmark artifact, but the instruction counts carry the claim.

**Why tier C:** Numbers from the contributor's own pull request, using public Callgrind (gungraun) and libtest benchmarks added in the same change; the machine and rustc version are not stated.

## Use it when

- Services parse or print many UUIDs (request IDs, database keys, JSON payloads): upgrading within uuid 1.x is enough
- You considered uuid-simd for parsing speed: its 1.7-1.8x lead was measured against the old uuid code and has not been rerun

## Skip it when

- You need the oldest toolchains: uuid's MSRV rose from 1.85 at 1.23.5 to 1.89 at 1.29
- Parsing is not on a hot path: the saving in the PR's timings was 8-26 ns per string

## How it is fast

The parser first gathers the 32 hex characters into a fixed 32-byte array (skipping hyphens or the urn:uuid: prefix), then decodes every character with the same branch-free arithmetic: subtract '0', fold to lowercase and subtract 'a', select the valid range and OR an error flag. Fixed bounds and no data-dependent branches let LLVM vectorize the loop with SSE2 or NEON. Formatting uses the same arithmetic in reverse. Both stay const fn and use no unsafe.

## What it costs

- None for users: same API, still const fn, no unsafe added
- The parser always copies the characters into a 32-byte scratch array before decoding

## Problems with the evidence

- Measured by the contributor who wrote the change, on an unstated machine and toolchain
- The libtest parse benchmarks pass string literals without black_box and the new code is const-evaluable, so the 2.9x wall-clock parse gain and the 0.7 ns encode_simple time may include work the optimizer hoisted out of the loop; the Callgrind counts use black_box
- Instruction counts do not capture the benefit or cost of vector instructions directly; there is no wall-clock run on named hardware
- The uuid-simd comparison comes from Nugine's 2024 simd-benches on an EPYC 7763 with a uuid version resolved without a lockfile; no one has compared uuid-simd with uuid 1.23.5

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-08</summary>

> Replace the byte-at-a-time lookup-table hex encode/decode in the parser and formatter with branchless arithmetic. Both stay const-evaluable and free of unsafe, and the loops now auto-vectorize (e.g. SSE2 on x86_64, NEON on aarch64), roughly halving instruction counts on the hot paths.
>
> — [patch-diff.githubusercontent.com/raw/uuid-rs/uuid/pull/894.patch](https://patch-diff.githubusercontent.com/raw/uuid-rs/uuid/pull/894.patch)

> Benchmarks below compare before/after using the gungraun (Callgrind instruction counts) and libtest (wall-clock) harnesses added here.
>
> — [patch-diff.githubusercontent.com/raw/uuid-rs/uuid/pull/894.patch](https://patch-diff.githubusercontent.com/raw/uuid-rs/uuid/pull/894.patch)

> Benchmark                  Instructions       Time (ns/iter)                              before  after      before  after   ------------------------  -------  -----      ------  -----   parse_random                  261    112          40     14   parse_nil                     261    113          40     14   parse_random_hyphenated       271    134          37     29   parse_nil_hyphenated       …
>
> — [patch-diff.githubusercontent.com/raw/uuid-rs/uuid/pull/894.patch](https://patch-diff.githubusercontent.com/raw/uuid-rs/uuid/pull/894.patch)

> Date: Fri, 10 Jul 2026 22:49:53 +0000
>
> — [patch-diff.githubusercontent.com/raw/uuid-rs/uuid/pull/894.patch](https://patch-diff.githubusercontent.com/raw/uuid-rs/uuid/pull/894.patch)

> version = "1.23.5" # remember to update html_root_url in lib.rs rust-version = "1.85.0"
>
> — [github.com/uuid-rs/uuid/blob/5dc6b3d1a995e6244a386740588c8d094ca306…](https://github.com/uuid-rs/uuid/blob/5dc6b3d1a995e6244a386740588c8d094ca30690/Cargo.toml)

> b.iter(|| Uuid::parse_str("67e5504410b1426f9247bb680e5fe0c8"));
>
> — [github.com/uuid-rs/uuid/blob/a6f3723917bc8b40fb740b5a6177514682e24b…](https://github.com/uuid-rs/uuid/blob/a6f3723917bc8b40fb740b5a6177514682e24b80/benches/parse_str.rs)

> black_box(Uuid::parse_str(black_box(             "67e5504410b1426f9247bb680e5fe0c8",         )))
>
> — [github.com/uuid-rs/uuid/blob/a6f3723917bc8b40fb740b5a6177514682e24b…](https://github.com/uuid-rs/uuid/blob/a6f3723917bc8b40fb740b5a6177514682e24b80/benches/gungraun_parse_str.rs)

> let digit = c.wrapping_sub(b'0');         let alpha = (c | 0x20).wrapping_sub(b'a');
>
> — [github.com/uuid-rs/uuid/blob/a6f3723917bc8b40fb740b5a6177514682e24b…](https://github.com/uuid-rs/uuid/blob/a6f3723917bc8b40fb740b5a6177514682e24b80/src/parser.rs)

> rust-version = "1.89.0"
>
> — [github.com/uuid-rs/uuid/blob/a6f3723917bc8b40fb740b5a6177514682e24b…](https://github.com/uuid-rs/uuid/blob/a6f3723917bc8b40fb740b5a6177514682e24b80/Cargo.toml)

> Benchmark Results 2024-07-07T01:27:22Z
>
> — [nugine.github.io/simd-benches/](https://nugine.github.io/simd-benches/)

> uuid-format (ns) dynamic simple hyphenated uuid-simd/auto 19.084 22.809 uuid/fallback 26.190 28.923
>
> — [nugine.github.io/simd-benches/](https://nugine.github.io/simd-benches/)

> uuid-parse (ns) dynamic simple hyphenated guid urn uuid-simd/auto 16.253 17.395 17.796 17.889 uuid/fallback 29.497 30.080 30.441 31.926
>
> — [nugine.github.io/simd-benches/](https://nugine.github.io/simd-benches/)

> model name : AMD EPYC 7763 64-Core Processor
>
> — [nugine.github.io/simd-benches/](https://nugine.github.io/simd-benches/)

> rustc 1.81.0-nightly (ed7e35f34 2024-07-06)
>
> — [nugine.github.io/simd-benches/](https://nugine.github.io/simd-benches/)

</details>
