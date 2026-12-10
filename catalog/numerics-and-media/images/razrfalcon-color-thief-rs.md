# color-thief-rs (dominant-colour palette extraction, a port of color-thief)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Images](README.md)</sub>

**Tier B** (independent measurement) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · 🟡 stale

> Rust port of color-thief whose '150x faster than JS' has no JavaScript measurement behind it; an independent 2018 Node.js comparison found about 3x.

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

**Why tier B:** An independent Node.js benchmark (2018, by the author of Node bindings for the crate) compares the Rust port with the JavaScript color-thief package end to end, image decoding included, and finds about 3x; the crate's own 150x has no JavaScript measurement behind it.

## Skip it when

- Choosing it on speed: the only comparison with the JS version is one 2018 Node.js test, which found about 3x, and nothing compares it with other Rust palette crates

## How it is fast

The same modified median-cut quantisation over a pixel histogram, compiled to native code instead of run in a JavaScript engine over canvas pixel data.

## Problems with the evidence

- Palette output differs from the JavaScript version
- The author publishes no JavaScript numbers, engine or hardware
- An independent comparison by meriadec, who wrote Node.js bindings for the crate (README of March 2018, hardware and Node version not stated, benchmark.js on one gradient JPEG with the file decode included on both sides), measured the Rust color-thief 0.1.0 through a neon addon at 186 ops/s against 62.46 ops/s for the npm color-thief package (^2.2.2, published from the null2/color-thief repository), about 3x rather than 150x (ratio derived from page data).

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-10</summary>

> About 150x faster that JS version.
>
> — [github.com/RazrFalcon/color-thief-rs/blob/4cc0b1bbf1b725e8241f90ce5…](https://github.com/RazrFalcon/color-thief-rs/blob/4cc0b1bbf1b725e8241f90ce548a22ce06a84f94/README.md)

> test q1  ... bench:   1,429,800 ns/iter (+/- 21,987) test q10 ... bench:     854,297 ns/iter (+/- 25,468)
>
> — [github.com/RazrFalcon/color-thief-rs/blob/4cc0b1bbf1b725e8241f90ce5…](https://github.com/RazrFalcon/color-thief-rs/blob/4cc0b1bbf1b725e8241f90ce548a22ce06a84f94/README.md)

> - Output colors are a bit different from JS version. See tests for details.
>
> — [github.com/RazrFalcon/color-thief-rs/blob/4cc0b1bbf1b725e8241f90ce5…](https://github.com/RazrFalcon/color-thief-rs/blob/4cc0b1bbf1b725e8241f90ce548a22ce06a84f94/README.md)

> rust color thief x 186 ops/sec ±0.75% (85 runs sampled) node color thief x 62.46 ops/sec ±2.83% (67 runs sampled) Fastest is rust color thief
>
> — [raw.githubusercontent.com/meriadec/node-color-thief-rs/261c354d3a58…](https://raw.githubusercontent.com/meriadec/node-color-thief-rs/261c354d3a58a91ea5fbdc19b233bd04f6c5592d/README.md)

> const p = path.resolve(__dirname, '../__tests__/images/gradient.jpg')
>
> — [raw.githubusercontent.com/meriadec/node-color-thief-rs/261c354d3a58…](https://raw.githubusercontent.com/meriadec/node-color-thief-rs/261c354d3a58a91ea5fbdc19b233bd04f6c5592d/bench/vs-color-thief.js)

> color-thief = "0.1.0" image = "0.18.0"
>
> — [raw.githubusercontent.com/meriadec/node-color-thief-rs/261c354d3a58…](https://raw.githubusercontent.com/meriadec/node-color-thief-rs/261c354d3a58a91ea5fbdc19b233bd04f6c5592d/native/Cargo.toml)

> "color-thief": "^2.2.2"
>
> — [raw.githubusercontent.com/meriadec/node-color-thief-rs/261c354d3a58…](https://raw.githubusercontent.com/meriadec/node-color-thief-rs/261c354d3a58a91ea5fbdc19b233bd04f6c5592d/package.json)

</details>
