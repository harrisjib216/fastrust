# Ares (project_ares, now ciphey in Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Security scanning and forensics](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Rust rewrite of the Ciphey auto-decoder, claimed to do ~7 decodes per Ciphey decode; no benchmark or inputs are published.

| | |
|---|---|
| **Beats** | Ciphey, the Python automated decoding tool by the same authors |
| **Claimed result** | Old README: for every 1 decode Ciphey can do, ciphey can do ~7 (a 700% increase in speed). Current Ciphey README: where both get the right answer, Ciphey is 1.9 to 8.6 times faster than Python Ciphey 5.14 (Base64 0.11 s vs 0.92 s; Base64 ×4 0.41 s vs 0.78 s); on two layered inputs Python Ciphey gave no answer within 60 s |
| **Workload** | Automatic decoding of encoded or enciphered text (unspecified inputs) |
| **Metric** | Decodes per unit time (unspecified) |
| **Measured** | 2022 |
| **Last commit** | 2026-12-01 |
| **Platforms** | Linux, macOS and Windows |
| **Install** | cargo install project_ares (the newer crate is ciphey: cargo install ciphey) |
| **Links** | [repository](https://github.com/bee-san/Ares) · [documentation](https://docs.rs/project_ares) · [benchmark](https://github.com/bee-san/Ciphey/blob/c500baffc02b281669626356253bcc8861aeaae3/README.md) |

## Verdict

The old ~7x claim had no measurements. The project (now published as Ciphey) has since benchmarked it against Python Ciphey 5.14: where both get the right answer it is 1.9x to 8.6x faster, and Python Ciphey timed out at 60 s on two layered inputs. The ~7x is near the top of that range, not typical: the gap shrinks to 1.9x on four Base64 layers, and the two tools still search different decoder sets.

**Why tier C:** First-party. The current Ciphey README publishes medians of 10 runs (3 for Python Ciphey) on seven inputs, with the script and raw numbers on a branch, but on a shared 16-CPU machine with no CPU model stated.

## Use it when

- CTF-style decoding of layered encodings where the supported decoders suffice

## Skip it when

- You need ciphers only Python Ciphey implements

## How it is fast

Native decoders run in parallel with Rayon and a cheap plaintext checker (lemmeknow, gibberish detection) decides when to stop, instead of Python decoders driven by a search heuristic.

## What it costs

- Fewer decoders than Ciphey

## Problems with the evidence

- The ~7x is near the top of the measured 1.9x to 8.6x range
- Different decoder sets make the comparison unlike-for-like
- Seven hand-picked inputs on a shared machine; Python Ciphey was run 3 times per input, Ciphey 10
- The project_ares crate is superseded by the ciphey crate

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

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

> Where both get the right answer, Ciphey is 1.9 to 8.6 times faster.
>
> — [github.com/bee-san/Ciphey/blob/c500baffc02b281669626356253bcc8861ae…](https://github.com/bee-san/Ciphey/blob/c500baffc02b281669626356253bcc8861aeaae3/README.md)

> | Base64 | 0.11 s | 0.92 s |
>
> — [github.com/bee-san/Ciphey/blob/c500baffc02b281669626356253bcc8861ae…](https://github.com/bee-san/Ciphey/blob/c500baffc02b281669626356253bcc8861aeaae3/README.md)

> | ROT13 → Hex → Base64 | 0.19 s | no answer within 60 s |
>
> — [github.com/bee-san/Ciphey/blob/c500baffc02b281669626356253bcc8861ae…](https://github.com/bee-san/Ciphey/blob/c500baffc02b281669626356253bcc8861aeaae3/README.md)

> | Base64 ×4 | 0.41 s | 0.78 s |
>
> — [github.com/bee-san/Ciphey/blob/c500baffc02b281669626356253bcc8861ae…](https://github.com/bee-san/Ciphey/blob/c500baffc02b281669626356253bcc8861aeaae3/README.md)

> Wall-clock median of 10 runs per input (Python Ciphey: 3) on a shared 16-CPU Linux machine
>
> — [github.com/bee-san/Ciphey/blob/c500baffc02b281669626356253bcc8861ae…](https://github.com/bee-san/Ciphey/blob/c500baffc02b281669626356253bcc8861aeaae3/README.md)

> Here is the same comparison for more inputs, against Python Ciphey 5.14, the version Ciphey replaces:
>
> — [github.com/bee-san/Ciphey/blob/c500baffc02b281669626356253bcc8861ae…](https://github.com/bee-san/Ciphey/blob/c500baffc02b281669626356253bcc8861aeaae3/README.md)

</details>
