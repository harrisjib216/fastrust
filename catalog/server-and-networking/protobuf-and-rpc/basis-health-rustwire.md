# Rustwire (read or replace one protobuf field without decoding, against prost)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Protocol Buffers and RPC](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟡 stale

> Reads or swaps single protobuf fields in the encoded bytes: 1.2x faster than prost on tiny messages, 7.7x at 4 KB, 17x for a rewrite.

| | |
|---|---|
| **Beats** | prost: decoding the whole message into its generated struct to read one field, or decode-modify-encode to replace a nested message |
| **Claimed result** | Read one field: 11 bytes 62 ns vs 83 ns; 75 bytes 207 ns vs 240 ns; 4k bytes 63 ns vs 488 ns. Replace nested message: 31 ns vs 532 ns |
| **Workload** | Extracting a single field from encoded protobuf messages of 11 bytes, 75 bytes and 4 KB, and replacing a nested message with one of its fields |
| **Metric** | time per operation (libtest #[bench]) |
| **Toolchain** | nightly (libtest bench) |
| **Last commit** | 2024-05-21 |
| **Platforms** | Any Rust target; no dependencies |
| **Install** | cargo add rustwire |
| **Links** | [repository](https://github.com/Basis-Health/rustwire) · [documentation](https://docs.rs/rustwire) · [benchmark](https://github.com/Basis-Health/rustwire/blob/3c6dc94c48716dec98808d23f985d16f6b82a4fa/README.md) |

## Verdict

Reading one field from an encoded message took 62 ns vs prost's 83 ns at 11 bytes, 207 ns vs 240 ns at 75 bytes and 63 ns vs 488 ns at 4 KB, and replacing a nested User message with its id took 31 ns vs 532 ns for prost's decode-rebuild-encode, so about 1.2-1.3x on small messages, 7.7x on a 4 KB message and 17x for the rewrite (ratios derived from page data). The gain is skipping work: prost allocates every string and bytes field while rustwire returns a borrowed slice of the still-encoded field, which the caller must decode itself, and it does not validate the result. Hardware is not stated and the crate has not changed since May 2024.

**Why tier C:** First-party; the nightly #[bench] harnesses are public, but hardware, toolchain and prost version are not stated in the README.

## Use it when

- Pulling one or two fields out of large protobuf blobs, e.g. for routing or indexing
- Rewriting nested messages in stored protobuf data without a decode/encode round trip

## Skip it when

- You need most fields of the message: a full prost decode does the work once
- You need schema validation of the rewritten message

## How it is fast

Walks the wire format tag by tag, skipping uninteresting fields by their length prefix, and returns a borrowed slice of the wanted field instead of decoding and allocating the whole message.

## What it costs

- No schema awareness; replacements are not checked for validity

## Problems with the evidence

- Returns still-encoded bytes; varints and strings must be decoded by the caller
- Gain on small messages is about 1.2-1.3x
- No hardware stated; untouched since May 2024

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> This library is designed to manipulate encoded messages, as fast as possible thus without decoding. To understand the impact of this, we created three benchmarks (all benchmarks read one field from a message):
>
> — [github.com/Basis-Health/rustwire/blob/3c6dc94c48716dec98808d23f985d…](https://github.com/Basis-Health/rustwire/blob/3c6dc94c48716dec98808d23f985d16f6b82a4fa/README.md)

> | Benchmark | Rustwire | Prost  | | --------- | -------- | ------ | | 11 bytes  | 62 ns    | 83 ns  | | 75 bytes  | 207 ns   | 240 ns | | 4k bytes  | 63 ns    | 488 ns |
>
> — [github.com/Basis-Health/rustwire/blob/3c6dc94c48716dec98808d23f985d…](https://github.com/Basis-Health/rustwire/blob/3c6dc94c48716dec98808d23f985d16f6b82a4fa/README.md)

> This performance comes mostly from the fact that Rustwire does not decode unintresting fields, while Prost does.
>
> — [github.com/Basis-Health/rustwire/blob/3c6dc94c48716dec98808d23f985d…](https://github.com/Basis-Health/rustwire/blob/3c6dc94c48716dec98808d23f985d16f6b82a4fa/README.md)

> For our benchmark this took **532 ns**.
>
> — [github.com/Basis-Health/rustwire/blob/3c6dc94c48716dec98808d23f985d…](https://github.com/Basis-Health/rustwire/blob/3c6dc94c48716dec98808d23f985d16f6b82a4fa/README.md)

> This took **31 ns**.
>
> — [github.com/Basis-Health/rustwire/blob/3c6dc94c48716dec98808d23f985d…](https://github.com/Basis-Health/rustwire/blob/3c6dc94c48716dec98808d23f985d16f6b82a4fa/README.md)

> Rustwire won't check if the changes you make to the message are valid, it will just replace the field with the new field.
>
> — [github.com/Basis-Health/rustwire/blob/3c6dc94c48716dec98808d23f985d…](https://github.com/Basis-Health/rustwire/blob/3c6dc94c48716dec98808d23f985d16f6b82a4fa/README.md)

> pub fn extract_field_by_tag(encoded_message: &[u8], tag_number: u64) -> Option<&[u8]> {
>
> — [github.com/Basis-Health/rustwire/blob/3c6dc94c48716dec98808d23f985d…](https://github.com/Basis-Health/rustwire/blob/3c6dc94c48716dec98808d23f985d16f6b82a4fa/src/lib.rs)

</details>
