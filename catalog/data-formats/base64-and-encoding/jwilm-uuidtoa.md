# uuidtoa (hyphenated UUID printing to io::Write)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Base64, hex and encoding](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `Apache-2.0` · 🔴 abandoned

> 2018 crate that printed hyphenated UUIDs about 10x faster than uuid 0.6's Display; uuid 1.x now does the same itself, and uuidtoa only works with uuid <= 0.6.

| | |
|---|---|
| **Beats** | The uuid crate's fmt::Display for Hyphenated in uuid 0.5/0.6 (2018), through format!("{}", uuid.hyphenated()) |
| **Claimed result** | bench_lower (uuidtoa write_lower into a Vec with capacity 36) 45 ns/iter vs bench_fmt (format!("{}", uuid.hyphenated())) 522 ns/iter; README says approximately 10x. That is 11.6x (derived from page data). Context today: simd-benches (AMD EPYC 7763, 2024) timed the uuid crate's own hyphenated formatting at 28.923 ns |
| **Workload** | Formatting one fixed UUID (e098d1f6-7e49-4c34-99f6-e9c6cef8fcce) as a lower-case hyphenated string per iteration, each iteration allocating its output buffer |
| **Metric** | time (ns/iter) |
| **Toolchain** | nightly Rust with the bench feature (version not stated) |
| **Measured** | 2018-04 |
| **Last commit** | 2018-04-15 |
| **Platforms** | Any Rust target; requires uuid 0.5 or 0.6 |
| **Install** | cargo add uuidtoa |
| **Links** | [repository](https://github.com/jwilm/uuidtoa) · [documentation](https://docs.rs/uuidtoa) · [benchmark](https://github.com/jwilm/uuidtoa/blob/9fabea8c4cc8fb3a51719457317a7b344cb136f7/README.md) |

## Verdict

The 2018 README measured write_lower at 45 ns/iter against 522 ns/iter for format!("{}", uuid.hyphenated()) on uuid 0.5/0.6, about 11.6x (derived from page data). That gap no longer exists to be won: uuid 1.x formats a hyphenated UUID with the same per-nibble loop into a stack [u8; 36] and exposes Hyphenated::encode_lower for allocation-free writes, and uuidtoa pins uuid <= 0.6, so it cannot be used with any current uuid.

**Why tier C:** First-party libtest numbers from a nightly #[bench]; the code is public but no CPU, OS or rustc version is given, and the run is from April 2018.

## Use it when

- You are stuck on uuid 0.5 or 0.6 and format UUIDs in a hot loop

## Skip it when

- You use uuid 1.x: call uuid.hyphenated().encode_lower(&mut buf) for the same allocation-free path, or Display, which now uses the same stack-buffer formatting

## How it is fast

It writes the 36 output bytes directly: each byte's two nibbles are mapped to ASCII hex with a small branch and stored into a stack [u8; 36] with hyphens at fixed offsets, then written with one write_all. The uuid 0.6 Display it was compared with went through the core::fmt machinery a piece at a time.

## What it costs

- Only io::Write sinks, not fmt::Write; no simple, URN or braced formats

## Problems with the evidence

- The baseline is uuid 0.5/0.6 from 2018; uuid's formatter has been rewritten since and the comparison has not been rerun
- Uses mem::uninitialized() for its [u8; 36] buffer, which is deprecated and undefined behaviour for integer arrays under today's rules
- Both sides allocate per iteration (a Vec with capacity 36 against format!'s String), so the measured gap is mostly formatting overhead, not allocation

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-09</summary>

> This performs approximately 10x better than the equivalent `fmt::Display` impl from the _uuid_ crate.
>
> — [github.com/jwilm/uuidtoa/blob/9fabea8c4cc8fb3a51719457317a7b344cb13…](https://github.com/jwilm/uuidtoa/blob/9fabea8c4cc8fb3a51719457317a7b344cb136f7/README.md)

> test benches::bench_fmt   ... bench:         522 ns/iter (+/- 6) test benches::bench_lower ... bench:          45 ns/iter (+/- 0)
>
> — [github.com/jwilm/uuidtoa/blob/9fabea8c4cc8fb3a51719457317a7b344cb13…](https://github.com/jwilm/uuidtoa/blob/9fabea8c4cc8fb3a51719457317a7b344cb136f7/README.md)

> let buf = format!("{}", uuid.hyphenated());
>
> — [github.com/jwilm/uuidtoa/blob/9fabea8c4cc8fb3a51719457317a7b344cb13…](https://github.com/jwilm/uuidtoa/blob/9fabea8c4cc8fb3a51719457317a7b344cb136f7/src/lib.rs)

> let mut buf: Vec<u8> = Vec::with_capacity(36);             write_lower(&mut buf, &uuid).unwrap();             black_box(buf);
>
> — [github.com/jwilm/uuidtoa/blob/9fabea8c4cc8fb3a51719457317a7b344cb13…](https://github.com/jwilm/uuidtoa/blob/9fabea8c4cc8fb3a51719457317a7b344cb136f7/src/lib.rs)

> let mut buf: [u8; 36] = unsafe { mem::uninitialized() };
>
> — [github.com/jwilm/uuidtoa/blob/9fabea8c4cc8fb3a51719457317a7b344cb13…](https://github.com/jwilm/uuidtoa/blob/9fabea8c4cc8fb3a51719457317a7b344cb136f7/src/lib.rs)

> uuid = ">= 0.5, <= 0.6"
>
> — [github.com/jwilm/uuidtoa/blob/9fabea8c4cc8fb3a51719457317a7b344cb13…](https://github.com/jwilm/uuidtoa/blob/9fabea8c4cc8fb3a51719457317a7b344cb136f7/Cargo.toml)

> const fn format_hyphenated(src: &[u8; 16], upper: bool) -> [u8; 36] {
>
> — [github.com/uuid-rs/uuid/blob/a6f3723917bc8b40fb740b5a6177514682e24b…](https://github.com/uuid-rs/uuid/blob/a6f3723917bc8b40fb740b5a6177514682e24b80/src/fmt.rs)

> pub fn encode_lower<'buf>(&self, buffer: &'buf mut [u8]) -> &'buf mut str {         encode_hyphenated(self.0.as_bytes(), buffer, false)
>
> — [github.com/uuid-rs/uuid/blob/a6f3723917bc8b40fb740b5a6177514682e24b…](https://github.com/uuid-rs/uuid/blob/a6f3723917bc8b40fb740b5a6177514682e24b80/src/fmt.rs)

> version = "1.29.3"
>
> — [github.com/uuid-rs/uuid/blob/a6f3723917bc8b40fb740b5a6177514682e24b…](https://github.com/uuid-rs/uuid/blob/a6f3723917bc8b40fb740b5a6177514682e24b80/Cargo.toml)

> This is slightly more efficient than using the formatting infrastructure as it avoids virtual calls, and may avoid double buffering.
>
> — [docs.rs/uuid/1.29.3/uuid/fmt/struct.Hyphenated.html](https://docs.rs/uuid/1.29.3/uuid/fmt/struct.Hyphenated.html)

> uuid-format (ns) dynamic simple hyphenated uuid-simd/auto 19.084 22.809 uuid/fallback 26.190 28.923
>
> — [nugine.github.io/simd-benches/](https://nugine.github.io/simd-benches/)

> model name : AMD EPYC 7763 64-Core Processor
>
> — [nugine.github.io/simd-benches/](https://nugine.github.io/simd-benches/)

> Benchmark Results 2024-07-07T01:27:22Z
>
> — [nugine.github.io/simd-benches/](https://nugine.github.io/simd-benches/)

</details>
