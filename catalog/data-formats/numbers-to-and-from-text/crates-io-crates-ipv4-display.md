# ipv4-display (Display for Ipv4Addr)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Numbers to and from text](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🔴 abandoned

> Wrapper type that formats an Ipv4Addr through a hand-written digit loop, measured 2.6x to 3.4x faster than std's Display on Rust 1.59.

| | |
|---|---|
| **Beats** | std's Display impl for std::net::Ipv4Addr (Rust 1.59) |
| **Claimed result** | Rust 1.59, target-cpu=broadwell: 23.24.25.26 std 115.94 ns vs ipv4-display 43.791 ns (ufmt 49.307 ns); 213.2.33.213 std 119.85 ns vs ipv4-display 35.096 ns (ufmt 43.505 ns). The README calls it almost 3x. |
| **Workload** | Ipv4Addr to String (to_string) for two fixed addresses |
| **Metric** | time per conversion (criterion) |
| **Toolchain** | cargo 1.59.0, RUSTFLAGS="-C target-cpu=broadwell", release profile with thin LTO |
| **Measured** | 2022-03 |
| **Platforms** | Any Rust target with std |
| **Install** | cargo add ipv4-display |
| **Links** | [documentation](https://docs.rs/ipv4-display) · [benchmark](https://static.crates.io/readmes/ipv4-display/ipv4-display-0.2.1.html) |

## Verdict

The README's criterion run shows to_string on two addresses taking 43.8 and 35.1 ns instead of 115.9 and 119.9 ns with std on Rust 1.59 (2.6x to 3.4x). std's Ipv4Addr Display still formats the four octets through write! today, so a gap likely remains, but the numbers are four years and many compiler releases old, and the wrapper writes its buffer with write_str, so width, fill and alignment flags such as {:>15} are ignored. It is a single 2022 release with no repository.

**Why tier C:** First-party criterion output with the cargo version and target-cpu flag stated and benchmark source in the published crate, but no CPU model.

## Use it when

- Logging or serializing very large numbers of IPv4 addresses where formatting shows up in profiles

## Skip it when

- You format addresses with width or alignment ({:>15}), which the wrapper ignores
- You want a maintained dependency: the digit loop is small enough to copy

## How it is fast

A const fn writes each octet's digits into a 15-byte stack array with byte arithmetic and emits it with one write_str, instead of four integer Display calls through the formatting machinery.

## What it costs

- Width, fill and alignment flags are not honoured

## Problems with the evidence

- Measured once on Rust 1.59 (February 2022); not re-run against current std
- No CPU model given
- Benchmarks include the String allocation of to_string

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> Rough benchmarks (using Rust 1.59.0) show almost 3x improvements:
>
> — [static.crates.io/readmes/ipv4-display/ipv4-display-0.2.1.html](https://static.crates.io/readmes/ipv4-display/ipv4-display-0.2.1.html)

> $ RUSTFLAGS="-C target-cpu=broadwell" cargo bench --features ufmt
>
> — [static.crates.io/readmes/ipv4-display/ipv4-display-0.2.1.html](https://static.crates.io/readmes/ipv4-display/ipv4-display-0.2.1.html)

> std 23.24.25.26         time:   [113.38 ns 115.94 ns 118.48 ns]
>
> — [static.crates.io/readmes/ipv4-display/ipv4-display-0.2.1.html](https://static.crates.io/readmes/ipv4-display/ipv4-display-0.2.1.html)

> ipv4-display 23.24.25.26                         time:   [42.332 ns 43.791 ns 45.442 ns]
>
> — [static.crates.io/readmes/ipv4-display/ipv4-display-0.2.1.html](https://static.crates.io/readmes/ipv4-display/ipv4-display-0.2.1.html)

> ufmt 23.24.25.26        time:   [47.831 ns 49.307 ns 50.811 ns]
>
> — [static.crates.io/readmes/ipv4-display/ipv4-display-0.2.1.html](https://static.crates.io/readmes/ipv4-display/ipv4-display-0.2.1.html)

> std 213.2.33.213        time:   [117.14 ns 119.85 ns 122.56 ns]
>
> — [static.crates.io/readmes/ipv4-display/ipv4-display-0.2.1.html](https://static.crates.io/readmes/ipv4-display/ipv4-display-0.2.1.html)

> ipv4-display 213.2.33.213                         time:   [34.021 ns 35.096 ns 36.313 ns]
>
> — [static.crates.io/readmes/ipv4-display/ipv4-display-0.2.1.html](https://static.crates.io/readmes/ipv4-display/ipv4-display-0.2.1.html)

> ufmt 213.2.33.213       time:   [42.231 ns 43.505 ns 44.739 ns]
>
> — [static.crates.io/readmes/ipv4-display/ipv4-display-0.2.1.html](https://static.crates.io/readmes/ipv4-display/ipv4-display-0.2.1.html)

> if fmt.precision().is_none() && fmt.width().is_none() {             write!(fmt, "{}.{}.{}.{}", octets[0], octets[1], octets[2], octets[3])
>
> — [github.com/rust-lang/rust/blob/dc658f12508b07c607491bf9f8c9e63f441c…](https://github.com/rust-lang/rust/blob/dc658f12508b07c607491bf9f8c9e63f441c6832/library/core/src/net/ip_addr.rs)

</details>
