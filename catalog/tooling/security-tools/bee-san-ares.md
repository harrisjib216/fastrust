# Ares (project_ares, now ciphey in Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Security scanning and forensics](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Rust rewrite of the Ciphey auto-decoder, claimed to do ~7 decodes per Ciphey decode; no benchmark or inputs are published.

| | |
|---|---|
| **Beats** | Ciphey, the Python automated decoding tool by the same authors |
| **Claimed result** | For every 1 decode Ciphey can do, ciphey can do ~7 (a 700% increase in speed) |
| **Workload** | Automatic decoding of encoded or enciphered text (unspecified inputs) |
| **Metric** | Decodes per unit time (unspecified) |
| **Measured** | 2022 |
| **Last commit** | 2026-12-01 |
| **Platforms** | Linux, macOS and Windows |
| **Install** | cargo install project_ares (the newer crate is ciphey: cargo install ciphey) |
| **Links** | [repository](https://github.com/bee-san/Ares) · [documentation](https://docs.rs/project_ares) · [benchmark](https://github.com/bee-san/Ares/blob/3b06c07f06ccf113aa20984e8ce5686d2cdaa983/README.md) |

## Verdict

The README claims "for every 1 decode Ciphey can do, ciphey can do ~7", but gives no benchmark, inputs or timings, and the same README says the Rust tool has 16 decoders against about 50 in Ciphey, so the two do not search the same space. A Rust rewrite with Rayon is very likely faster than the Python original, but the 7x figure is unsupported.

**Why tier D:** A single directional multiplier from the authors with no measurements; benchmark files exist in the repository but no results are published.

## Use it when

- CTF-style decoding of layered encodings where the supported decoders suffice

## Skip it when

- You need ciphers only Python Ciphey implements

## How it is fast

Native decoders run in parallel with Rayon and a cheap plaintext checker (lemmeknow, gibberish detection) decides when to stop, instead of Python decoders driven by a search heuristic.

## What it costs

- Fewer decoders than Ciphey

## Problems with the evidence

- No numbers, inputs or hardware behind the 7x
- Different decoder sets (16 vs about 50) make the comparison unlike-for-like
- The project_ares crate is superseded by the ciphey crate

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> For every 1 decode Ciphey can do, ciphey can do ~7. That's a 700% increase in speed.
>
> — [github.com/bee-san/Ares/blob/3b06c07f06ccf113aa20984e8ce5686d2cdaa9…](https://github.com/bee-san/Ares/blob/3b06c07f06ccf113aa20984e8ce5686d2cdaa983/README.md)

> ciphey currently supports 16 decoders and it is growing
>
> — [github.com/bee-san/Ares/blob/3b06c07f06ccf113aa20984e8ce5686d2cdaa9…](https://github.com/bee-san/Ares/blob/3b06c07f06ccf113aa20984e8ce5686d2cdaa983/README.md)

> Ciphey supports around ~50, and we are adding more everyday.
>
> — [github.com/bee-san/Ares/blob/3b06c07f06ccf113aa20984e8ce5686d2cdaa9…](https://github.com/bee-san/Ares/blob/3b06c07f06ccf113aa20984e8ce5686d2cdaa983/README.md)

> Ciphey did not support multi-threading, it was quite slow. ciphey supports it natively using [Rayon]
>
> — [github.com/bee-san/Ares/blob/3b06c07f06ccf113aa20984e8ce5686d2cdaa9…](https://github.com/bee-san/Ares/blob/3b06c07f06ccf113aa20984e8ce5686d2cdaa983/README.md)

</details>
