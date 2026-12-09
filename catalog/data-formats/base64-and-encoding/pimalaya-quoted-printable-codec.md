# quoted-printable-codec (SIMD quoted-printable for MIME)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Base64, hex and encoding](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> SIMD quoted-printable encoder and decoder: 10x to 63x the quoted_printable crate on AVX-512.

| | |
|---|---|
| **Beats** | The quoted_printable crate 0.5.2 (Robust mode); also encodify 1.0.2 and mail-parser 0.11.9's decoder |
| **Claimed result** | README: up to 44x faster than encodify and 63x faster than the quoted_printable crate. Zen 5, AVX-512: binary encoding 10 MiB 9.139 GiB/s vs quoted_printable 0.145 and encodify 0.217; binary encoding 1 MiB 9.584 vs encodify 0.217 and quoted_printable 0.158; ASCII text decoding 1 MiB 11.867 vs quoted_printable 0.487, encodify 1.199 and mail-parser 0.534 GiB/s; ASCII encoding 1 MiB 5.763 vs 0.580 |
| **Workload** | Encoding and decoding ASCII text, accented UTF-8 text and pseudo-random binary of 64 B to 10 MiB in 76-character CRLF lines; each decoder must give back the raw bytes. |
| **Metric** | throughput (GiB/s, median of three Criterion runs, one pinned core) |
| **Hardware** | AMD Ryzen AI Max+ 395 (Zen 5, AVX-512 VBMI2), shared machine |
| **OS** | Linux x86_64 |
| **Toolchain** | rustc 1.99 |
| **Measured** | 2026-11-01 |
| **Last commit** | 2026-11-27 |
| **Platforms** | x86_64 (AVX-512 VBMI2, AVX2), aarch64 (NEON), portable fallback; no_std |
| **Install** | cargo add quoted-printable-codec |
| **Links** | [repository](https://github.com/pimalaya/quoted-printable-codec) · [documentation](https://docs.rs/quoted-printable-codec) · [benchmark](https://github.com/pimalaya/quoted-printable-codec/blob/7b8cade27562b666128721be5c009ad2def71a0c/benches/README.md) |

## Verdict

On AVX-512 VBMI2 it encodes 10 MiB of binary at 9.139 GiB/s against 0.145 for quoted_printable (the 63x) and 0.217 for encodify (the 44x is the 1 MiB binary cell), and decodes 1 MiB of ASCII text at 11.867 against 0.487 GiB/s (about 24x, derived from page data). Text encoding gains are smaller, about 10x over quoted_printable at 1 MiB (derived). Only the AVX-512 backend is measured; the AVX2 and NEON backends are not benchmarked yet.

**Why tier A:** First-party, with the Criterion harness in the repository, rustc version, CPU, pinning, run-to-run spread and perf cycle counts stated.

## Use it when

- Encoding or decoding mail bodies and attachments in quoted-printable at volume
- Binary payloads, where the gap over quoted_printable is largest

## Skip it when

- CPUs without AVX-512 VBMI2, until the AVX2 and NEON backends are measured

## How it is fast

Processes 64-byte blocks with the AVX-512 VBMI2 byte compress and no data-dependent branches, reading the next block ahead of the soft-line-break logic; writes into caller buffers instead of allocating.

## What it costs

- Requires installing CPU features through simd-cpu to get the SIMD backends

## Problems with the evidence

- All throughput numbers are from the AVX-512 VBMI2 backend; the page says the AVX2 and NEON backends are not measured yet
- quoted_printable allocates its output by API design, part of its gap
- First-party, on one shared Zen 5 machine; decoding cells moved by up to 11% between runs
- Built with Claude Code under the Pimalaya AI policy; crate first published November 2026

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> up to 44x faster than encodify and 63x faster than the quoted_printable crate
>
> — [github.com/pimalaya/quoted-printable-codec/blob/7b8cade27562b666128…](https://github.com/pimalaya/quoted-printable-codec/blob/7b8cade27562b666128721be5c009ad2def71a0c/README.md)

> Measured on 2026-11-01, rustc 1.99, Linux x86_64 on an AMD Ryzen AI Max+ 395 (Zen 5), pinned to one core with `taskset -c 13`, all groups in one run, on a machine shared with other work.
>
> — [github.com/pimalaya/quoted-printable-codec/blob/7b8cade27562b666128…](https://github.com/pimalaya/quoted-printable-codec/blob/7b8cade27562b666128721be5c009ad2def71a0c/benches/README.md)

> - quoted_printable 0.5.2: `encode`, `encode_binary` and `decode` in `ParseMode::Robust`; they allocate their output, as their API asks.
>
> — [github.com/pimalaya/quoted-printable-codec/blob/7b8cade27562b666128…](https://github.com/pimalaya/quoted-printable-codec/blob/7b8cade27562b666128721be5c009ad2def71a0c/benches/README.md)

> | input | before | quoted-printable-codec | encodify | quoted_printable |
>
> — [github.com/pimalaya/quoted-printable-codec/blob/7b8cade27562b666128…](https://github.com/pimalaya/quoted-printable-codec/blob/7b8cade27562b666128721be5c009ad2def71a0c/benches/README.md)

> | ascii, 1 MiB | 3.530 | 5.763 | 1.045 | 0.580 |
>
> — [github.com/pimalaya/quoted-printable-codec/blob/7b8cade27562b666128…](https://github.com/pimalaya/quoted-printable-codec/blob/7b8cade27562b666128721be5c009ad2def71a0c/benches/README.md)

> | binary, 1 MiB | 5.526 | 9.584 | 0.217 | 0.158 |
>
> — [github.com/pimalaya/quoted-printable-codec/blob/7b8cade27562b666128…](https://github.com/pimalaya/quoted-printable-codec/blob/7b8cade27562b666128721be5c009ad2def71a0c/benches/README.md)

> | binary, 10 MiB | 4.225 | 9.139 | 0.217 | 0.145 |
>
> — [github.com/pimalaya/quoted-printable-codec/blob/7b8cade27562b666128…](https://github.com/pimalaya/quoted-printable-codec/blob/7b8cade27562b666128721be5c009ad2def71a0c/benches/README.md)

> | input | before | quoted-printable-codec | encodify | quoted_printable | mail-parser |
>
> — [github.com/pimalaya/quoted-printable-codec/blob/7b8cade27562b666128…](https://github.com/pimalaya/quoted-printable-codec/blob/7b8cade27562b666128721be5c009ad2def71a0c/benches/README.md)

> | ascii, 1 MiB | 10.114 | 11.867 | 1.199 | 0.487 | 0.534 |
>
> — [github.com/pimalaya/quoted-printable-codec/blob/7b8cade27562b666128…](https://github.com/pimalaya/quoted-printable-codec/blob/7b8cade27562b666128721be5c009ad2def71a0c/benches/README.md)

> A CPU without AVX-512 VBMI2 runs the AVX2 backend, and aarch64 the NEON one; neither is measured yet.
>
> — [github.com/pimalaya/quoted-printable-codec/blob/7b8cade27562b666128…](https://github.com/pimalaya/quoted-printable-codec/blob/7b8cade27562b666128721be5c009ad2def71a0c/benches/README.md)

</details>
