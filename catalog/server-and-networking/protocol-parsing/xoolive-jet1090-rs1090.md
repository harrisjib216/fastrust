# rs1090 (Mode S / ADS-B decoder, with Python bindings)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [HTTP, DNS and wire-protocol parsing](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Mode S/ADS-B decoder: 2.2x Cython pyModeS on one core from Python, 21x pure-Python pyModeS with all cores in Rust.

| | |
|---|---|
| **Beats** | pyModeS, the standard Python Mode S/ADS-B decoding library, in pure-Python and Cython-compiled modes |
| **Claimed result** | Per message: rs1090 from Python, single core 24.0675 µs vs pyModeS compiled 53.7603 µs and pure Python 92.7902 µs; rs1090 from Python, all cores 8.46711 µs; Rust, all cores 4.37854 µs |
| **Workload** | Decoding every Mode S/ADS-B message of a recorded gate-to-gate European flight |
| **Metric** | decoding time per message |
| **Hardware** | Intel Core i7-10850H @ 2.70GHz (laptop) |
| **Last commit** | 2026-12-02 |
| **Platforms** | Linux, macOS, Windows; Python and WebAssembly bindings |
| **Install** | cargo add rs1090 (pip install rs1090) |
| **Links** | [repository](https://github.com/xoolive/jet1090) · [documentation](https://docs.rs/rs1090) · [benchmark](https://github.com/xoolive/jet1090/blob/cf64520ec5f4519d8bafae98650b11b23773cf79/crates/rs1090/readme.md) |

## Verdict

Decoding a full gate-to-gate flight, rs1090 called from Python on one core takes 24.07 µs per message against 53.76 µs for Cython-compiled pyModeS and 92.79 µs for pure Python (2.2x and 3.9x, derived from page data). The larger factors use all cores: 8.47 µs from Python and 4.38 µs from Rust by default. The README includes the single-core row explicitly for a fair comparison.

**Why tier C:** First-party; the Python benchmark script and cargo bench are public and the CPU is named, but there is no toolchain or date and the numbers sit in an SVG chart.

## Use it when

- Decoding large ADS-B/Mode S archives from Python or Rust

## Skip it when

- You depend on pyModeS-specific functions not ported to rs1090

## How it is fast

Declarative bit-level decoding with deku compiled to native code, and batches of messages decoded in parallel across cores by default, including through the Python bindings.

## Problems with the evidence

- Headline gains use all laptop cores; single-core gain over compiled pyModeS is 2.2x
- Numbers only in an SVG chart
- No date or toolchain

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> - `rs1090` with Python bindings on a single core (for a fair comparison);
>
> — [github.com/xoolive/jet1090/blob/cf64520ec5f4519d8bafae98650b11b2377…](https://github.com/xoolive/jet1090/blob/cf64520ec5f4519d8bafae98650b11b23773cf79/crates/rs1090/readme.md)

> Both scripts are run on an Intel(R) Core(TM) i7-10850H CPU @ 2.70GHz.
>
> — [github.com/xoolive/jet1090/blob/cf64520ec5f4519d8bafae98650b11b2377…](https://github.com/xoolive/jet1090/blob/cf64520ec5f4519d8bafae98650b11b23773cf79/crates/rs1090/readme.md)

> Benchmarking performed on the decoding of a gate-to-gate European flight:
>
> — [github.com/xoolive/jet1090/blob/cf64520ec5f4519d8bafae98650b11b2377…](https://github.com/xoolive/jet1090/blob/cf64520ec5f4519d8bafae98650b11b23773cf79/crates/rs1090/readme.md)

> Decoding time (in μs per message): 4.37854µ; type: rs1090 (Rust, default)
>
> — [github.com/xoolive/jet1090/blob/cf64520ec5f4519d8bafae98650b11b2377…](https://github.com/xoolive/jet1090/blob/cf64520ec5f4519d8bafae98650b11b23773cf79/python/examples/benchmark.svg)

> Decoding time (in μs per message): 8.46711µ; type: rs1090 (Python, default)
>
> — [github.com/xoolive/jet1090/blob/cf64520ec5f4519d8bafae98650b11b2377…](https://github.com/xoolive/jet1090/blob/cf64520ec5f4519d8bafae98650b11b23773cf79/python/examples/benchmark.svg)

> Decoding time (in μs per message): 24.0675µ; type: rs1090 (Python, single core)
>
> — [github.com/xoolive/jet1090/blob/cf64520ec5f4519d8bafae98650b11b2377…](https://github.com/xoolive/jet1090/blob/cf64520ec5f4519d8bafae98650b11b23773cf79/python/examples/benchmark.svg)

> Decoding time (in μs per message): 53.7603µ; type: pyModeS (compiled)
>
> — [github.com/xoolive/jet1090/blob/cf64520ec5f4519d8bafae98650b11b2377…](https://github.com/xoolive/jet1090/blob/cf64520ec5f4519d8bafae98650b11b23773cf79/python/examples/benchmark.svg)

> Decoding time (in μs per message): 92.7902µ; type: pyModeS (Python)
>
> — [github.com/xoolive/jet1090/blob/cf64520ec5f4519d8bafae98650b11b2377…](https://github.com/xoolive/jet1090/blob/cf64520ec5f4519d8bafae98650b11b23773cf79/python/examples/benchmark.svg)

</details>
