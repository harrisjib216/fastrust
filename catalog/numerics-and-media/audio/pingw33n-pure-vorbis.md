# pure_vorbis (pure-Rust Vorbis decoder)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Audio](README.md)</sub>

**Tier D** (directional only) · ❌ Doesn't hold up · Open source · `Rust` · `BSD-3-Clause` · 🔴 abandoned

> Early pure-Rust Vorbis decoder that its author says runs about 2x slower than the reference libvorbis.

| | |
|---|---|
| **Beats** | libvorbis, the reference Vorbis decoder |
| **Claimed result** | Slower than the default: about 2x slower than the reference decoder, per the README (no figures published). |
| **Workload** | Decoding Vorbis audio packets |
| **Metric** | decode time |
| **Measured** | 2016-09 |
| **Last commit** | 2016-09-07 |
| **Platforms** | Any platform Rust targets |
| **Install** | cargo add pure_vorbis |
| **Links** | [repository](https://github.com/pingw33n/pure_vorbis) · [documentation](https://docs.rs/pure_vorbis) · [benchmark](https://github.com/pingw33n/pure_vorbis/blob/fa039746813118c543777ff2e6c9ffc43d7212a8/README.md) |

## Verdict

Its own README says the decoder is about 2x slower than the reference implementation, and it lacks floor 0 and residue 0 support; it was published once in 2016 and never updated.

**Why tier D:** One first-party sentence with no benchmark data; the bench harness in the repository has no published results.

## Skip it when

- You need speed or full format coverage: it is slower than the reference decoder and lacks floor 0 and residue 0
- You want pure Rust: lewton is the maintained pure-Rust Vorbis decoder

## How it is fast

It is not a speed play: a from-scratch pure-Rust decoder whose appeal is having no C dependency.

## What it costs

- Floor 0 and residue 0 are not implemented

## Problems with the evidence

- The 2x figure is a single sentence with no measurements

## Evidence

<details>
<summary>3 quotes from the sources, checked 2026-12-09</summary>

> This implementation is about 2x slower than the reference.
>
> — [github.com/pingw33n/pure_vorbis/blob/fa039746813118c543777ff2e6c9ff…](https://github.com/pingw33n/pure_vorbis/blob/fa039746813118c543777ff2e6c9ffc43d7212a8/README.md)

> Floor 0 is not supported.
>
> — [github.com/pingw33n/pure_vorbis/blob/fa039746813118c543777ff2e6c9ff…](https://github.com/pingw33n/pure_vorbis/blob/fa039746813118c543777ff2e6c9ffc43d7212a8/README.md)

> Residue 0 is not implemented.
>
> — [github.com/pingw33n/pure_vorbis/blob/fa039746813118c543777ff2e6c9ff…](https://github.com/pingw33n/pure_vorbis/blob/fa039746813118c543777ff2e6c9ffc43d7212a8/README.md)

</details>
