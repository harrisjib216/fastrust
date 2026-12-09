# xtce-rs (XTCE spacecraft telemetry decoder)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [HTTP, DNS and wire-protocol parsing](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Rust XTCE loader and CCSDS packet decoder; 10-100x faster than the Python space_packet_parser depending on which of its published tables you read.

| | |
|---|---|
| **Beats** | lasp/space_packet_parser, the Python reference implementation of OMG XTCE packet decoding (pinned commit 6de220ff) |
| **Claimed result** | README (criterion, same inputs): load the 1.6 MB CTIM definition 10.5 ms vs 120 ms (11×); decode 1499 CTIM packets 48 ms vs 5109 ms (106×); decode 7200 JPSS packets 9.3 ms vs 954 ms (102×); generated decoder 84 µs vs 954 ms (11 400×). Launch post: JPSS load 61.4x (0.1 ms vs 7.0 ms) and decode 28.2x; CTIM load 29.0x (12.9 ms vs 374.6 ms) and decode 17.6x; SUDA load 103.1x and decode 9.1x; MIL-STD-1750A decode 42.5x. Harness output for CTIM: load 17.6x, decode 9.8x |
| **Workload** | Load an XTCE 1.2 mission database into memory and decode CCSDS space packets from real mission downlinks (NOAA JPSS-1 geolocation, CTIM with 9,493 parameters, SUDA, IDEX) and synthetic cases, compared field by field and by SHA-256 digest against space_packet_parser's output |
| **Metric** | load and decode time (ms) |
| **Toolchain** | release and bench profiles with thin LTO and codegen-units = 1; rustc version not stated |
| **Measured** | 2026-11 |
| **Last commit** | 2026-11-21 |
| **Platforms** | Any Rust target; the generated decoders are no_std, and there are Python (PyO3) and WebAssembly bindings |
| **Install** | cargo install xtce-cli (crates xtce-model, xtce-decode, xtce-codegen) |
| **Links** | [repository](https://github.com/RustSpaceLab/xtce-rs) · [documentation](https://docs.rs/xtce-decode) · [benchmark](https://github.com/RustSpaceLab/xtce-rs/blob/5c3042812727ec13822c78c6977d977ad761436a/README.md) |

## Verdict

The speed-up over the Python reference is real and large, with bit-for-bit agreement checked on nine streams, but its size depends on which page you read: the README's criterion table says 106x for CTIM decoding, the launch post says 17.6x, and the differential harness prints 9.8x, while the committed Python timings (22.5 s for CTIM, 3.85 s for JPSS) are four to five times the README's 5109 ms and 954 ms. The 11 400x figure is for a generated decoder that only supports a subset of XTCE.

**Why tier C:** First-party. The criterion benches, the differential harness and the Python reference timings are in the repository, but no machine, OS or rustc version is given and the published ratios disagree with each other.

## Use it when

- Ground-segment or test-bench tools that decode large CCSDS captures against big XTCE databases
- Python pipelines that can call decode_stream on a whole buffer (7200 JPSS packets in 38 ms including dictionaries)

## Skip it when

- Mission databases that use XTCE features outside what the interpreter or generator supports (see SUPPORTED.md)
- Per-packet calls from Python, which give the speed-up back to the interpreter

## How it is fast

The XML definition is lowered once into a flat arena-backed intermediate representation, and decoding walks that arena instead of a graph of Python objects; the code generator goes further and emits a struct per container whose decode is fixed loads, shifts and masks with every bit offset a compile-time constant.

## What it costs

- Agreement with the reference is proven on nine streams, not on every XTCE construct
- The generated decoder trades flexibility for speed: definitions must be recompiled into Rust

## Problems with the evidence

- Three different speed-ups are published for the same CTIM case (106x, 17.6x and 9.8x)
- The committed reference timings for the Python decoder are much slower than the README's criterion figures for it, so the baseline was measured differently in each place
- No hardware is stated for any figure
- The 11 400x generated-decoder figure covers a narrower subset of XTCE than the interpreter

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-08</summary>

> | Load a 1.6 MB definition (CTIM, 9 493 parameters) | 10.5 ms | 120 ms | **11×** | | Decode 1499 CTIM packets | 48 ms | 5109 ms | **106×** | | Decode 7200 JPSS packets | 9.3 ms | 954 ms | **102×** | | The same, through a **generated** decoder | 84 µs | 954 ms | **11 400×** |
>
> — [github.com/RustSpaceLab/xtce-rs/blob/5c3042812727ec13822c78c6977d97…](https://github.com/RustSpaceLab/xtce-rs/blob/5c3042812727ec13822c78c6977d977ad761436a/README.md)

> Measured with criterion against the same reference on the same inputs (`testdata/golden/reference_timings.json`):
>
> — [github.com/RustSpaceLab/xtce-rs/blob/5c3042812727ec13822c78c6977d97…](https://github.com/RustSpaceLab/xtce-rs/blob/5c3042812727ec13822c78c6977d977ad761436a/README.md)

> 1499 packets (0 not described)   load 17.6x   decode 9.8x   digest ok
>
> — [github.com/RustSpaceLab/xtce-rs/blob/5c3042812727ec13822c78c6977d97…](https://github.com/RustSpaceLab/xtce-rs/blob/5c3042812727ec13822c78c6977d977ad761436a/README.md)

> The `load`/`decode` multipliers in that output include the harness's own bookkeeping. They are a floor, not a benchmark; use `cargo bench` for real numbers.
>
> — [github.com/RustSpaceLab/xtce-rs/blob/5c3042812727ec13822c78c6977d97…](https://github.com/RustSpaceLab/xtce-rs/blob/5c3042812727ec13822c78c6977d977ad761436a/README.md)

> 7200 JPSS packets take 38 ms including building every Python dictionary, against the reference's 954 ms.
>
> — [github.com/RustSpaceLab/xtce-rs/blob/5c3042812727ec13822c78c6977d97…](https://github.com/RustSpaceLab/xtce-rs/blob/5c3042812727ec13822c78c6977d977ad761436a/README.md)

> "case": "ctim",   "packet_count": 1499,   "load_seconds": 0.374608,   "parse_seconds": 22.534184
>
> — [github.com/RustSpaceLab/xtce-rs/blob/5c3042812727ec13822c78c6977d97…](https://github.com/RustSpaceLab/xtce-rs/blob/5c3042812727ec13822c78c6977d977ad761436a/testdata/golden/reference_timings.json)

> "case": "jpss_geolocation",   "packet_count": 7200,   "load_seconds": 0.007034,   "parse_seconds": 3.85035
>
> — [github.com/RustSpaceLab/xtce-rs/blob/5c3042812727ec13822c78c6977d97…](https://github.com/RustSpaceLab/xtce-rs/blob/5c3042812727ec13822c78c6977d977ad761436a/testdata/golden/reference_timings.json)

> NOAA JPSS-1 Geolocation 7,200 61.4x faster (0.1 ms vs 7.0 ms) 28.2x faster ✅ Exact match CTIM (9,493 parameters) 1,499 29.0x faster (12.9 ms vs 374.6 ms) 17.6x faster ✅ Exact match SUDA 13 103.1x faster (0.7 ms vs 74.2 ms) 9.1x faster ✅ Exact match MIL-STD-1750A Floats 512 4.9x faster 42.5x faster
>
> — [dev.to/maciej_myszkiewicz_c7b148/testing-satellite-software-without…](https://dev.to/maciej_myszkiewicz_c7b148/testing-satellite-software-without-a-satellite-building-a-nostd-ecss-pus-c-simulator-100x-5dij)

</details>
