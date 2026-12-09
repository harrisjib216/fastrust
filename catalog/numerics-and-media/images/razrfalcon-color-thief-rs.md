# color-thief-rs (dominant-colour palette extraction, a port of color-thief)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Images](README.md)</sub>

**Tier D** (directional only) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · 🟡 stale

> Rust port of color-thief whose '150x faster than JS' has no JavaScript measurement behind it.

| | |
|---|---|
| **Beats** | color-thief, Lokesh Dhakar's JavaScript palette extractor (MMCQ quantisation) |
| **Claimed result** | About 150x faster than the JS version; Rust alone: 1,429,800 ns/iter (quality 1) and 854,297 ns/iter (quality 10) |
| **Workload** | Extracting a 10-colour palette from one JPEG photo's RGB buffer at quality 1 and 10. |
| **Metric** | time per palette |
| **Last commit** | 2023-05-15 |
| **Platforms** | Any |
| **Install** | cargo add color-thief |
| **Links** | [repository](https://github.com/RazrFalcon/color-thief-rs) · [documentation](https://docs.rs/color-thief) · [benchmark](https://github.com/RazrFalcon/color-thief-rs/blob/4cc0b1bbf1b725e8241f90ce548a22ce06a84f94/README.md) |

## Verdict

The README's whole performance section is 'About 150x faster that JS version' followed by two Rust-only bench lines (1,429,800 ns/iter at quality 1 and 854,297 ns/iter at quality 10 on one photo). No JavaScript timing, browser or engine, machine or date is given, and the README says the output colours differ from the JS version, so the two do not even compute the same result. The claim dates from the crate's early releases and has not been re-measured against current JavaScript engines.

**Why tier D:** One unsupported sentence; only the Rust side has numbers, from the old bencher harness, with no hardware stated.

## Skip it when

- Choosing it on speed: nothing compares it with the JS version or with other Rust palette crates

## How it is fast

The same modified median-cut quantisation over a pixel histogram, compiled to native code instead of run in a JavaScript engine over canvas pixel data.

## Problems with the evidence

- Palette output differs from the JavaScript version
- No JavaScript numbers, engine or hardware published

## Evidence

<details>
<summary>3 quotes from the sources, checked 2026-12-09</summary>

> About 150x faster that JS version.
>
> — [github.com/RazrFalcon/color-thief-rs/blob/4cc0b1bbf1b725e8241f90ce5…](https://github.com/RazrFalcon/color-thief-rs/blob/4cc0b1bbf1b725e8241f90ce548a22ce06a84f94/README.md)

> test q1  ... bench:   1,429,800 ns/iter (+/- 21,987) test q10 ... bench:     854,297 ns/iter (+/- 25,468)
>
> — [github.com/RazrFalcon/color-thief-rs/blob/4cc0b1bbf1b725e8241f90ce5…](https://github.com/RazrFalcon/color-thief-rs/blob/4cc0b1bbf1b725e8241f90ce548a22ce06a84f94/README.md)

> - Output colors are a bit different from JS version. See tests for details.
>
> — [github.com/RazrFalcon/color-thief-rs/blob/4cc0b1bbf1b725e8241f90ce5…](https://github.com/RazrFalcon/color-thief-rs/blob/4cc0b1bbf1b725e8241f90ce548a22ce06a84f94/README.md)

</details>
