# fast_qr (QR code generator)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [QR code generation](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> QR code generator that built codes 6.51x to 7.85x faster than the qrcode crate in its own 2022 criterion run.

| | |
|---|---|
| **Beats** | The qrcode crate (0.12 when the README table was made), QrCode::with_version |
| **Claimed result** | Criterion estimates, README (Linux): V03H qrcode 535.02 us vs fast_qr 82.189 us (6.51x), V10H 2.1145 ms vs 269.28 us (7.85x), V40H 18.037 ms vs 2.4362 ms (7.40x). benches/README.md: Windows 10.28x, 13.10x, 14.47x; Mac arm64 7.82x, 10.69x, 10.57x; WSL 6.00x, 7.53x, 7.62x; a second Linux machine 5.73x, 6.75x, 7.01x. |
| **Workload** | Encode b"https://example.com/" into a QR code at a fixed version (3, 10 or 40) and error-correction level H, criterion with 200 samples and 10 s measurement time per case |
| **Metric** | time per QR code |
| **Hardware** | Not named for the README table (Linux x86_64); other runs: an Intel Family 6 Model 158 Windows PC, an arm64 Mac |
| **OS** | Linux (README table); Windows, WSL and macOS in benches/README.md |
| **Toolchain** | criterion 0.3 at the time; bench profile inherits the crate's release profile (lto = true, codegen-units = 1, opt-level = 's'); rustc not stated |
| **Measured** | 2022-08 |
| **Last commit** | 2026-09-01 |
| **Platforms** | Any Rust target; also published to npm as a WebAssembly package |
| **Install** | cargo add fast_qr |
| **Links** | [repository](https://github.com/erwanvivien/fast_qr) · [documentation](https://docs.rs/fast_qr) · [benchmark](https://github.com/erwanvivien/fast_qr/blob/53e8c9930e985ca7f23c1500e887552de085b2cc/README.md) |

## Verdict

In the README's criterion run, building a QR code for a 20-byte URL at error-correction level H took 82.189 µs, 269.28 µs and 2.4362 ms for versions 3, 10 and 40 against 535.02 µs, 2.1145 ms and 18.037 ms for qrcode, 6.51x to 7.85x faster. The other runs in benches/README.md (Windows, WSL, a second Linux box and an arm64 Mac) all show fast_qr ahead, by 5.73x to 14.47x.

**Why tier B:** The README tables are first-party (August 2022, no CPU or rustc stated), but fuqr's author independently re-ran the same V03H/V10H/V40H criterion comparison in 2024 against qrcode 0.14.1 and got a similar 7.8x to 8.8x gap; that run states no hardware either.

## Use it when

- Generating many QR codes server-side or in WebAssembly, where generation time matters

## Skip it when

- You generate a QR code now and then: both crates take well under a millisecond for small versions

## How it is fast

The matrix is a fixed 177x177 array on the stack rather than a Vec, the per-version tables (block groups, generator polynomials, format bits) are const lookup tables, and Reed-Solomon division works on fixed 255-byte arrays with log/antilog tables.

## What it costs

- Every QRCode value carries a 177x177 module array regardless of version, so it is large to move or store

## Problems with the evidence

- The README tables are from 2022 and compare qrcode 0.12.0; the current dev-dependency is qrcode 0.14.1, which only the independent fuqr run below covers
- Only one input string at error-correction level H, with the version fixed by hand; automatic version selection and other levels are not measured
- No CPU or rustc version for the headline table, and the bench profile uses opt-level 's' (size) for both crates
- Independent: the fuqr README (October 2024, fuqr 1.0.0, a competing generator whose author found it slower than fast_qr) ran criterion at V03H, V10H and V40H against qrcode 0.14.1 and fast_qr 0.12.5 and had qrcode about 7.8x, 8.7x and 8.8x slower than fast_qr, with run-to-run variation of about 30% and no CPU stated.

## Evidence

<details>
<summary>24 quotes from the sources, checked 2026-12-10</summary>

> | V03H/qrcode  | 524.30 us | 535.02 us | 547.13 us |                         | | V03H/fast_qr | 82.079 us | 82.189 us | 82.318 us | fast_qr is 6.51x faster | | V10H/qrcode  | 2.1105 ms | 2.1145 ms | 2.1186 ms |                         | | V10H/fast_qr | 268.70 us | 269.28 us | 269.85 us | fast_qr is 7.85x faster | | V40H/qrcode  | 18.000 ms | 18.037 ms | 18.074 ms |                         | | V40…
>
> — [github.com/erwanvivien/fast_qr/blob/53e8c9930e985ca7f23c1500e887552…](https://github.com/erwanvivien/fast_qr/blob/53e8c9930e985ca7f23c1500e887552de085b2cc/README.md)

> According to the following benchmarks, `fast_qr` is approximately 6-7x faster than `qrcode`.
>
> — [github.com/erwanvivien/fast_qr/blob/53e8c9930e985ca7f23c1500e887552…](https://github.com/erwanvivien/fast_qr/blob/53e8c9930e985ca7f23c1500e887552de085b2cc/README.md)

> | V03H/fast_qr             | 113.58 µs | 113.95 µs | 114.37 µs | fast_qr is 10.28x faster |
>
> — [github.com/erwanvivien/fast_qr/blob/53e8c9930e985ca7f23c1500e887552…](https://github.com/erwanvivien/fast_qr/blob/53e8c9930e985ca7f23c1500e887552de085b2cc/benches/README.md)

> | V10H/fast_qr             | 368.77 µs | 369.98 µs | 371.86 µs | fast_qr is 13.10x faster |
>
> — [github.com/erwanvivien/fast_qr/blob/53e8c9930e985ca7f23c1500e887552…](https://github.com/erwanvivien/fast_qr/blob/53e8c9930e985ca7f23c1500e887552de085b2cc/benches/README.md)

> | V40H/fast_qr             | 3.2223 ms | 3.2327 ms | 3.2458 ms | fast_qr is 14.47x faster | - System: Windows - Machine: AMD64 - Processor: Intel64 Family 6 Model 158 Stepping 13, GenuineIntel
>
> — [github.com/erwanvivien/fast_qr/blob/53e8c9930e985ca7f23c1500e887552…](https://github.com/erwanvivien/fast_qr/blob/53e8c9930e985ca7f23c1500e887552de085b2cc/benches/README.md)

> | V03H/fast_qr             | 103.42 µs | 104.06 µs | 104.75 µs | fast_qr is 6.00x faster  |
>
> — [github.com/erwanvivien/fast_qr/blob/53e8c9930e985ca7f23c1500e887552…](https://github.com/erwanvivien/fast_qr/blob/53e8c9930e985ca7f23c1500e887552de085b2cc/benches/README.md)

> | V10H/fast_qr             | 334.00 µs | 334.33 µs | 334.72 µs | fast_qr is 7.53x faster  |
>
> — [github.com/erwanvivien/fast_qr/blob/53e8c9930e985ca7f23c1500e887552…](https://github.com/erwanvivien/fast_qr/blob/53e8c9930e985ca7f23c1500e887552de085b2cc/benches/README.md)

> | V40H/fast_qr             | 2.9143 ms | 2.9166 ms | 2.9190 ms | fast_qr is 7.62x faster  |
>
> — [github.com/erwanvivien/fast_qr/blob/53e8c9930e985ca7f23c1500e887552…](https://github.com/erwanvivien/fast_qr/blob/53e8c9930e985ca7f23c1500e887552de085b2cc/benches/README.md)

> | V03H/fast_qr | 184.70 us | 187.05 us | 189.85 us | fast_qr is 5.73x faster |
>
> — [github.com/erwanvivien/fast_qr/blob/53e8c9930e985ca7f23c1500e887552…](https://github.com/erwanvivien/fast_qr/blob/53e8c9930e985ca7f23c1500e887552de085b2cc/benches/README.md)

> | V10H/fast_qr | 579.63 us | 584.54 us | 589.93 us | fast_qr is 6.75x faster |
>
> — [github.com/erwanvivien/fast_qr/blob/53e8c9930e985ca7f23c1500e887552…](https://github.com/erwanvivien/fast_qr/blob/53e8c9930e985ca7f23c1500e887552de085b2cc/benches/README.md)

> | V40H/fast_qr | 5.0615 ms | 5.1513 ms | 5.2476 ms | fast_qr is 7.01x faster |
>
> — [github.com/erwanvivien/fast_qr/blob/53e8c9930e985ca7f23c1500e887552…](https://github.com/erwanvivien/fast_qr/blob/53e8c9930e985ca7f23c1500e887552de085b2cc/benches/README.md)

> | V03H/fast_qr             | 70.701 µs | 71.788 µs | 73.095 µs | fast_qr is 7.82x faster  |
>
> — [github.com/erwanvivien/fast_qr/blob/53e8c9930e985ca7f23c1500e887552…](https://github.com/erwanvivien/fast_qr/blob/53e8c9930e985ca7f23c1500e887552de085b2cc/benches/README.md)

> | V10H/fast_qr             | 210.11 µs | 210.50 µs | 210.92 µs | fast_qr is 10.69x faster |
>
> — [github.com/erwanvivien/fast_qr/blob/53e8c9930e985ca7f23c1500e887552…](https://github.com/erwanvivien/fast_qr/blob/53e8c9930e985ca7f23c1500e887552de085b2cc/benches/README.md)

> | V40H/fast_qr             | 1.8431 ms | 1.8459 ms | 1.8488 ms | fast_qr is 10.57x faster |  - System: Darwin - Machine: arm64
>
> — [github.com/erwanvivien/fast_qr/blob/53e8c9930e985ca7f23c1500e887552…](https://github.com/erwanvivien/fast_qr/blob/53e8c9930e985ca7f23c1500e887552de085b2cc/benches/README.md)

>         group.measurement_time(Duration::from_secs(10));
>
> — [github.com/erwanvivien/fast_qr/blob/53e8c9930e985ca7f23c1500e887552…](https://github.com/erwanvivien/fast_qr/blob/53e8c9930e985ca7f23c1500e887552de085b2cc/benches/qr.rs)

>         group.sample_size(200);
>
> — [github.com/erwanvivien/fast_qr/blob/53e8c9930e985ca7f23c1500e887552…](https://github.com/erwanvivien/fast_qr/blob/53e8c9930e985ca7f23c1500e887552de085b2cc/benches/qr.rs)

> qrcode = "0.14.1"
>
> — [github.com/erwanvivien/fast_qr/blob/53e8c9930e985ca7f23c1500e887552…](https://github.com/erwanvivien/fast_qr/blob/53e8c9930e985ca7f23c1500e887552de085b2cc/Cargo.toml)

> [dev-dependencies] criterion = "0.3" qrcode = "0.12.0"
>
> — [github.com/erwanvivien/fast_qr/blob/137895956cb45900f052a208a1678eb…](https://github.com/erwanvivien/fast_qr/blob/137895956cb45900f052a208a1678eb97f183adb/Cargo.toml)

> My benchmarks seem to vary ~30% from run to run.
>
> — [docs.rs/crate/fuqr/1.0.0/source/README.md](https://docs.rs/crate/fuqr/1.0.0/source/README.md)

> |          | qrcode         | 541.65 - 569.61 µs | ~7.8x slower          |
>
> — [docs.rs/crate/fuqr/1.0.0/source/README.md](https://docs.rs/crate/fuqr/1.0.0/source/README.md)

> |          | fast_qr        | 262.86 - 270.61 µs | 1.0 (Fastest)         |
>
> — [docs.rs/crate/fuqr/1.0.0/source/README.md](https://docs.rs/crate/fuqr/1.0.0/source/README.md)

> |          | qrcode         | 2.2897 - 2.3480 ms | ~8.7x slower          |
>
> — [docs.rs/crate/fuqr/1.0.0/source/README.md](https://docs.rs/crate/fuqr/1.0.0/source/README.md)

> |          | qrcode         | 21.502 - 21.952 ms | ~8.8x slower          |
>
> — [docs.rs/crate/fuqr/1.0.0/source/README.md](https://docs.rs/crate/fuqr/1.0.0/source/README.md)

> qrcode = "0.14.1" fast_qr = "0.12.5"
>
> — [docs.rs/crate/fuqr/1.0.0/source/Cargo.toml.orig](https://docs.rs/crate/fuqr/1.0.0/source/Cargo.toml.orig)

</details>
