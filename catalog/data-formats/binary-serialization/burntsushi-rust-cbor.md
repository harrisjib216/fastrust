# cbor (rust-cbor)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Binary serialization](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `Unlicense/MIT` · 🔴 abandoned

> BurntSushi's 2015 CBOR codec on rustc-serialize; its rough benchmark against JSON is mixed and the author marks the crate unmaintained.

| | |
|---|---|
| **Beats** | rustc-serialize's JSON encoder and decoder (the 2015 default serialization stack) |
| **Claimed result** | Medium document: encoding 1379671 ns/iter vs 8053979 ns for JSON (289 vs 70 MB/s); decoding 15525074 vs 18356213 ns (25 vs 30 MB/s, CBOR being the smaller input). Small document: encoding 2685 vs 862 ns, decoding 1299 vs 1471 ns |
| **Workload** | Encoding and decoding a small and a medium Rust value to and from CBOR and JSON through rustc-serialize's Encodable/Decodable |
| **Metric** | time per operation (ns/iter) and MB/s |
| **Toolchain** | Nightly rustc of February 2015 (version not stated) |
| **Measured** | 2015-02 |
| **Last commit** | 2026-06-29 |
| **Platforms** | All Rust targets with std |
| **Install** | cargo add cbor (deprecated; 0.4.2, June 2026) |
| **Links** | [repository](https://github.com/BurntSushi/rust-cbor) · [documentation](https://docs.rs/cbor) · [benchmark](https://github.com/BurntSushi/rust-cbor/blob/1d0cef7adeae17c3ea324bc347601136c3bd444e/README.md) |

## Verdict

The author's 'very rough' 2015 numbers show CBOR encoding a medium document 5.8x faster than rustc-serialize JSON but encoding small documents 3.1x slower, and decoding only 1.1-1.2x faster. Both sides are obsolete: the README says the crate is unmaintained and to use serde_cbor, crates.io marks it deprecated, and rustc-serialize has been superseded by serde.

**Why tier C:** First-party cargo bench output that the author calls 'very rough (and too simplistic)'; no hardware or compiler version.

## Skip it when

- Always: the author says to use another crate; serde_cbor, which the README points to, has itself been unmaintained since 2021, so ciborium or minicbor are the current choices.

## How it is fast

CBOR is a binary encoding of JSON's data model, so encoding writes length-prefixed values without escaping or number formatting. Decoding went through an intermediate syntax tree, which the README names as the reason decoding was slow.

## What it costs

- Built on rustc-serialize rather than serde.
- No indefinite-length encoding.

## Problems with the evidence

- The author calls the benchmarks 'very rough (and too simplistic)' and says absolute performance is 'pretty bad'.
- JSON's MB/s figures are over a larger input than CBOR's, so time per operation is the fairer comparison.
- Both libraries in the comparison are obsolete.

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> THIS PROJECT IS UNMAINTAINED. USE [`serde_cbor`](https://github.com/pyfisch/cbor) INSTEAD.
>
> — [github.com/BurntSushi/rust-cbor/blob/1d0cef7adeae17c3ea324bc3476011…](https://github.com/BurntSushi/rust-cbor/blob/1d0cef7adeae17c3ea324bc347601136c3bd444e/README.md)

> Here are some very rough (and too simplistic) benchmarks that compare CBOR with JSON. Absolute performance is pretty bad (sans CBOR encoding), but this should at least give a good ballpark for relative performance with JSON:
>
> — [github.com/BurntSushi/rust-cbor/blob/1d0cef7adeae17c3ea324bc3476011…](https://github.com/BurntSushi/rust-cbor/blob/1d0cef7adeae17c3ea324bc347601136c3bd444e/README.md)

> test decode_medium_cbor   ... bench:  15525074 ns/iter (+/- 348424) = 25 MB/s test decode_medium_json   ... bench:  18356213 ns/iter (+/- 620645) = 30 MB/s test decode_small_cbor    ... bench:      1299 ns/iter (+/- 6) = 30 MB/s test decode_small_json    ... bench:      1471 ns/iter (+/- 11) = 38 MB/s test encode_medium_cbor   ... bench:   1379671 ns/iter (+/- 24828) = 289 MB/s test encode_medium_…
>
> — [github.com/BurntSushi/rust-cbor/blob/1d0cef7adeae17c3ea324bc3476011…](https://github.com/BurntSushi/rust-cbor/blob/1d0cef7adeae17c3ea324bc347601136c3bd444e/README.md)

> test encode_small_cbor    ... bench:      2685 ns/iter (+/- 69) = 14 MB/s test encode_small_json    ... bench:       862 ns/iter (+/- 1) = 64 MB/s
>
> — [github.com/BurntSushi/rust-cbor/blob/1d0cef7adeae17c3ea324bc3476011…](https://github.com/BurntSushi/rust-cbor/blob/1d0cef7adeae17c3ea324bc347601136c3bd444e/README.md)

> Relatedly, a compounding reason why decoding CBOR is so slow is because it is decoded into an intermediate abstract syntax first.
>
> — [github.com/BurntSushi/rust-cbor/blob/1d0cef7adeae17c3ea324bc3476011…](https://github.com/BurntSushi/rust-cbor/blob/1d0cef7adeae17c3ea324bc347601136c3bd444e/README.md)

</details>
