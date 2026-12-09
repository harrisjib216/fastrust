# Numbers to and from text

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md)</sub>

**The default:** std's Display/format! and str::parse.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**ryu (Ryū float-to-string)**](dtolnay-ryu.md) | Ryū shortest float-to-string: 2.2x-2.4x faster than std's float Display, now overtaken by zmij. | A | ✅ Holds up |
| [**std float parsing (Eisel-Lemire, Rust 1.55)**](std-num-f64-from-str.md) | Since Rust 1.55, str::parse::<f64> uses Eisel-Lemire and runs within about 1.2x of fast-float, down from 7x-8x behind. | A | ✅ Holds up |
| [**zmij (Żmij float-to-string)**](dtolnay-zmij.md) | Rust port of Victor Zverovich's Żmij float printer: 8x-11x faster than std's float Display and about 4x faster than ryu. | A | ✅ Holds up |
| [**b10 (fixed-exponent decimal numbers, formatting and parsing against std)**](pascaldekloe-b10.md) | Decimal counts with compile-time exponents whose Display and FromStr run 1.2-3x faster than formatting u64 or parsing f64. | C | ✅ Holds up |
| [**std integer to_string without the Formatter (Rust 1.89)**](std-fmt-integer-to-string.md) | Since Rust 1.89, integer .to_string() formats into a stack buffer and allocates the String once, skipping the Formatter: about 2x faster for 16- to 128-bit types. | C | ✅ Holds up |
| [**writeable (ICU4X Display alternative with length hints)**](unicode-org-icu4x-writeable.md) | Display-like trait with an exact length hint, so to_string allocates once; 1.2x to 2.5x faster than Display::to_string for composite messages. | C | ✅ Holds up |
| [**atoi_simd (integer parsing)**](rodmitry-atoi-simd.md) | SIMD &[u8]-to-integer parser, 1.7x-4.3x faster than str::parse::<u64>() when built with SSE4.1/AVX2 target features. | A | 🟡 Holds up in part |
| [**dtoa (Grisu2 float-to-string)**](dtolnay-dtoa.md) | Rust port of Milo Yip's Grisu2 dtoa.h: 1.4x-1.7x faster than std's float Display, the slowest of the alternatives in dtoa-benchmark. | A | 🟡 Holds up in part |
| [**fast-float2 (maintained fork of fast-float)**](alexhuszagh-fast-float-rust.md) | Patched fork of fast-float: 1.02x-1.35x faster than std's float parsing on typical data and slower on big integer-valued floats; worth it for its byte-slice and partial-parse API, not for speed. | A | 🟡 Holds up in part |
| [**lexical-core (number parsing and formatting)**](alexhuszagh-rust-lexical.md) | Configurable number parsing and formatting; 2.8x faster than std at printing floats, but no longer the fastest and only 1.1x-1.5x ahead at parsing. | A | 🟡 Holds up in part |
| [**parseint (Rust port of the faster-integer-parsing tricks)**](pickfire-parseint.md) | Demo of fixed-width integer parsing tricks: 16 digits in 1-6 ns vs 17-23 ns for str::parse, by skipping validation and assuming exactly 16 digits. | A | 🟡 Holds up in part |
| [**teju (Tejú Jaguá float-to-string)**](andrepd-teju-jagua-rs.md) | Rust port of Cassio Neri's Tejú Jaguá float printer: 3.2x-3.4x faster than std's float Display and 1.4x faster than ryu, but behind zmij. | A | 🟡 Holds up in part |
| [**ufmt (μfmt, small core::fmt alternative)**](japaric-ufmt.md) | Panic-free, dyn-free replacement for core::fmt's write! and Debug; about 5.9x less flash for integer formatting, with speed gains mostly on constant arguments. | B | 🟡 Holds up in part |
| [**fast_fmt (statically dispatched formatting, against core::fmt)**](kixunil-fast-fmt.md) | A generic, statically dispatched alternative to core::fmt that wrote two strings into a String 4.7x faster than write! in its only benchmark. | C | 🟡 Holds up in part |
| [**float_fast_print (early Ryu port)**](peter-bertok-float-fast-print.md) | Safe-Rust port of Ryu shortest float printing, about 4x faster than std's f32 formatting on its one benchmark value; superseded by the ryu crate. | C | 🟡 Holds up in part |
| [**human-units (integer-only human-readable sizes and durations)**](igankevich-human-units.md) | Integer-only size/duration formatting, 3.6-6.7x faster than human_bytes and human-repr in a single-input benchmark from an old release. | C | 🟡 Holds up in part |
| [**hybrid-format (hformat!, against std format!)**](horacehoff-hybrid-format.md) | format! alternative that folds constant arguments at compile time; 3.25x-8.12x faster than format! in its own benchmarks, but its float output differs from std's. | C | 🟡 Holds up in part |
| [**ipv4-display (Display for Ipv4Addr)**](crates-io-crates-ipv4-display.md) | Wrapper type that formats an Ipv4Addr through a hand-written digit loop, measured 2.6x to 3.4x faster than std's Display on Rust 1.59. | C | 🟡 Holds up in part |
| [**atoi_radix10 (SWAR base-10 integer parsing)**](gilescope-atoi-radix10.md) | A 2021 SWAR integer parser that claims about a third faster than std for u16-u64 and many times faster for u128, with no published measurements. | D | 🟡 Holds up in part |
| [**itoa (integer-to-string)**](dtolnay-itoa.md) | Integer-to-decimal formatting without core::fmt::Formatter; std 1.98's NumBuffer::format_into now offers the same path built in. | D | 🟡 Holds up in part |
| [**itoap (SSE2 integer-to-string)**](kogia-sima-itoap.md) | SSE2 integer formatter that writes straight into a Vec, String or raw pointer; chart-only claims of beating itoa and std, from an unmaintained crate. | D | 🟡 Holds up in part |
| [**fast-float (Eisel-Lemire float parsing)**](aldanor-fast-float-rust.md) | Port of Lemire's fast_float that beat std's float parsing 2-8x on Rust 1.49; std absorbed the algorithm in 1.55 and the gap is now 1.0x-1.3x. | A | ❌ Doesn't hold up |
