# lorawan (lora-rs LoRaWAN frame encoding, formerly lorawan-encoding)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [HTTP, DNS and wire-protocol parsing](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Zero-allocation LoRaWAN frame parser that reads, MIC-checks and decrypts an uplink 3x to 5.6x faster than ChirpStack's lrwn.

| | |
|---|---|
| **Beats** | ChirpStack's lrwn crate (v4.20.0-test.2) |
| **Claimed result** | 18-byte data uplink: parse + header 14.9 ns vs lrwn 83.0 ns (5.6x, derived from page data); MIC validation 152 ns vs 508 ns (3.3x, derived from page data); decrypt 70.8 ns vs 210 ns (3.0x, derived from page data) |
| **Workload** | Parse one 18-byte unconfirmed data uplink, read its header fields, validate the MIC and decrypt the FRMPayload |
| **Metric** | time per operation, inputs and outputs wrapped in black_box |
| **Hardware** | AMD EPYC 7302 (AES-NI) |
| **Toolchain** | rustc 1.97.1 |
| **Last commit** | 2026-12-09 |
| **Platforms** | no_std; embedded MCUs and hosts |
| **Install** | cargo add lorawan |
| **Links** | [repository](https://github.com/lora-rs/lora-rs) · [documentation](https://docs.rs/lorawan) · [benchmark](https://github.com/lora-rs/lora-rs/blob/5a5069235060fe55d6aea1ddc422f2425d47e2b2/lorawan-encoding/benches/README.md) |

## Verdict

On an AMD EPYC 7302 with rustc 1.97.1, parsing an 18-byte uplink and reading its header takes 14.9 ns against lrwn's 83.0 ns, MIC validation 152 ns against 508 ns, and FRMPayload decryption 70.8 ns against 210 ns. The README says the gap is structural: lrwn decodes every frame into owned structs and re-serializes for the MIC, while lorawan validates once and reads through borrowed views. That holds up. The head-to-head harness is not in the repository, though the single-crate benchmarks are.

**Why tier C:** First-party, hardware and rustc version stated; the cross-crate harness is described but not published.

## Use it when

- LoRaWAN end-device stacks on microcontrollers (no_std, no heap)
- Network-server ingest paths parsing very high uplink rates

## Skip it when

- You want owned, mutable frame structs as ChirpStack uses them

## How it is fast

Validates the frame once and exposes borrowed views over the byte buffer, computing the MIC over the original bytes; lrwn allocates owned structs per frame and re-serializes the payload for the MIC. The crypto backend can cache the AES key schedule per session key.

## What it costs

- Borrowed-view API ties frames to their input buffer

## Problems with the evidence

- Cross-crate harness not published
- One 18-byte frame
- lrwn version is a test pre-release

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> Measured with a separate harness running both crates on the same vector on an AMD EPYC 7302 with `rustc 1.97.1`, inputs and outputs wrapped in `black_box`:
>
> — [github.com/lora-rs/lora-rs/blob/5a5069235060fe55d6aea1ddc422f2425d4…](https://github.com/lora-rs/lora-rs/blob/5a5069235060fe55d6aea1ddc422f2425d47e2b2/lorawan-encoding/benches/README.md)

> | parse + read header fields | 14.9 ns | 83.0 ns |
>
> — [github.com/lora-rs/lora-rs/blob/5a5069235060fe55d6aea1ddc422f2425d4…](https://github.com/lora-rs/lora-rs/blob/5a5069235060fe55d6aea1ddc422f2425d47e2b2/lorawan-encoding/benches/README.md)

> | MIC validation | 152 ns | 508 ns |
>
> — [github.com/lora-rs/lora-rs/blob/5a5069235060fe55d6aea1ddc422f2425d4…](https://github.com/lora-rs/lora-rs/blob/5a5069235060fe55d6aea1ddc422f2425d47e2b2/lorawan-encoding/benches/README.md)

> | decrypt FRMPayload | 70.8 ns | 210 ns |
>
> — [github.com/lora-rs/lora-rs/blob/5a5069235060fe55d6aea1ddc422f2425d4…](https://github.com/lora-rs/lora-rs/blob/5a5069235060fe55d6aea1ddc422f2425d47e2b2/lorawan-encoding/benches/README.md)

> (v4.20.0-test.2) is ChirpStack's Rust LoRaWAN framing library; it decodes frames into owned structs.
>
> — [github.com/lora-rs/lora-rs/blob/5a5069235060fe55d6aea1ddc422f2425d4…](https://github.com/lora-rs/lora-rs/blob/5a5069235060fe55d6aea1ddc422f2425d47e2b2/lorawan-encoding/benches/README.md)

> The gap is structural rather than a code-quality difference: `lrwn` allocates owned structures per frame and re-serializes the payload for MIC computation
>
> — [github.com/lora-rs/lora-rs/blob/5a5069235060fe55d6aea1ddc422f2425d4…](https://github.com/lora-rs/lora-rs/blob/5a5069235060fe55d6aea1ddc422f2425d47e2b2/lorawan-encoding/benches/README.md)

> The code is in `benches/lorawan.rs`; run with `cargo bench -p lorawan`. The benchmarks work on the same 18-byte unconfirmed data uplink
>
> — [github.com/lora-rs/lora-rs/blob/5a5069235060fe55d6aea1ddc422f2425d4…](https://github.com/lora-rs/lora-rs/blob/5a5069235060fe55d6aea1ddc422f2425d47e2b2/lorawan-encoding/benches/README.md)

</details>
