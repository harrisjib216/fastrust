# gin-tonic (protobuf with native Rust field types)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Protocol Buffers and RPC](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Protobuf code generator and tonic codec that maps fields straight to your own Rust types; 2.1x faster encode and 1.1x faster decode than prost once prost's type conversions are counted.

| | |
|---|---|
| **Beats** | prost 0.14.3 plus the hand-written From conversions between prost's generated structs and idiomatic Rust types (Uuid, Ipv4Addr, PathBuf) |
| **Claimed result** | gin_encode 1.0957 µs vs prost_encode 2.3477 µs; gin_decode 2.4886 µs vs prost_decode 2.7731 µs (Criterion medians). That is 2.14x on encode and 1.11x on decode (derived from page data). |
| **Workload** | One message with a UUID, 10 IPv4 addresses, a 44-byte string and a nested map of 5 entries, encoded into a buffer and decoded from bytes; for prost the time includes converting to and from idiomatic Rust types |
| **Metric** | time per operation (Criterion, µs) |
| **Hardware** | AMD Ryzen AI 7 350 |
| **Toolchain** | rust-toolchain.toml pins Rust 1.96.0 |
| **Measured** | 2026-05 |
| **Last commit** | 2026-07-17 |
| **Platforms** | Any Rust target supported by tonic |
| **Install** | cargo add gin-tonic |
| **Links** | [repository](https://codeberg.org/cemoktra/gin-tonic) · [documentation](https://docs.rs/gin-tonic) · [benchmark](https://codeberg.org/cemoktra/gin-tonic/raw/commit/e31fae4f1f63811b119c3efac805f10a85c600f5/README.md) |

## Verdict

The Criterion numbers are as published: encode 1.0957 µs against prost's 2.3477 µs (2.14x) and decode 2.4886 µs against 2.7731 µs (1.11x). But the prost side is timed with extra work the gin side does not do: each prost encode iteration clones the whole input struct and converts it into prost types before encoding, and the prost map uses std HashMap (SipHash) while gin's uses FxHashMap. The README's own summary (decode slightly better, encode about twice as fast) is therefore a measure of avoiding conversions, not of a faster wire codec.

**Why tier C:** First-party Criterion benches in the repository with the CPU and prost version stated; one message shape, and the two benches are not symmetric.

## Use it when

- Your protobuf messages carry UUIDs, addresses or other types you would otherwise convert by hand after every prost decode
- You use tonic and want generated types that are already idiomatic

## Skip it when

- Your messages map naturally onto prost's String/Vec/u32 types, where the benchmark gives no evidence of a faster codec
- You depend on prost's wider ecosystem (prost-reflect, pbjson, tonic-build defaults)

## How it is fast

A Scalar trait encodes and decodes custom types (Uuid, IpAddr and so on) directly on the wire, so there is no intermediate prost struct to build, clone and convert; encoding works from a borrowed message.

## What it costs

- Requires gin-specific annotations in .proto files and its own code generator
- Much smaller user base than prost

## Problems with the evidence

- The prost encode loop clones the input and runs From conversions each iteration, while gin encodes from a reference
- The prost nested map uses std HashMap with SipHash and PathBuf keys; gin's uses FxHashMap
- One small message, one machine; README bench names (prost_encode) differ from the code (prost_ser)

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> Measured against prost 0.14.3 on an equivalent message with a UUID, 10 IP addresses, a string, and a nested map with 5 entries on AMD Ryzen AI 7 350.
>
> — [codeberg.org/cemoktra/gin-tonic/raw/commit/e31fae4f1f63811b119c3efa…](https://codeberg.org/cemoktra/gin-tonic/raw/commit/e31fae4f1f63811b119c3efac805f10a85c600f5/README.md)

> gin_encode    time:   [1.0944 µs 1.0957 µs 1.0974 µs] gin_decode    time:   [2.4878 µs 2.4886 µs 2.4893 µs]
>
> — [codeberg.org/cemoktra/gin-tonic/raw/commit/e31fae4f1f63811b119c3efa…](https://codeberg.org/cemoktra/gin-tonic/raw/commit/e31fae4f1f63811b119c3efac805f10a85c600f5/README.md)

> **prost** (including `From` conversions to idiomatic Rust types):
>
> — [codeberg.org/cemoktra/gin-tonic/raw/commit/e31fae4f1f63811b119c3efa…](https://codeberg.org/cemoktra/gin-tonic/raw/commit/e31fae4f1f63811b119c3efac805f10a85c600f5/README.md)

> prost_encode  time:   [2.3426 µs 2.3477 µs 2.3568 µs] prost_decode  time:   [2.7674 µs 2.7731 µs 2.7772 µs]
>
> — [codeberg.org/cemoktra/gin-tonic/raw/commit/e31fae4f1f63811b119c3efa…](https://codeberg.org/cemoktra/gin-tonic/raw/commit/e31fae4f1f63811b119c3efac805f10a85c600f5/README.md)

> Decode performance is slightly better while encoding is about twice as fast.
>
> — [codeberg.org/cemoktra/gin-tonic/raw/commit/e31fae4f1f63811b119c3efa…](https://codeberg.org/cemoktra/gin-tonic/raw/commit/e31fae4f1f63811b119c3efac805f10a85c600f5/README.md)

> c.bench_function("prost_ser", |b| {         let data = data.clone();         b.iter(|| {             let prost_data: Prost = data.clone().into();             prost_data.encode(buffer_ref)
>
> — [codeberg.org/cemoktra/gin-tonic/raw/commit/e31fae4f1f63811b119c3efa…](https://codeberg.org/cemoktra/gin-tonic/raw/commit/e31fae4f1f63811b119c3efac805f10a85c600f5/gin/benches/prost.rs)

> pub counts: HashMap<PathBuf, u64>,
>
> — [codeberg.org/cemoktra/gin-tonic/raw/commit/e31fae4f1f63811b119c3efa…](https://codeberg.org/cemoktra/gin-tonic/raw/commit/e31fae4f1f63811b119c3efac805f10a85c600f5/gin/benches/prost.rs)

> data.encode_message(&mut Encoder::new(&mut buffer));
>
> — [codeberg.org/cemoktra/gin-tonic/raw/commit/e31fae4f1f63811b119c3efa…](https://codeberg.org/cemoktra/gin-tonic/raw/commit/e31fae4f1f63811b119c3efac805f10a85c600f5/gin/benches/gin_tonic.rs)

> let mut counts = FxHashMap::with_capacity_and_hasher(8, Default::default());
>
> — [codeberg.org/cemoktra/gin-tonic/raw/commit/e31fae4f1f63811b119c3efa…](https://codeberg.org/cemoktra/gin-tonic/raw/commit/e31fae4f1f63811b119c3efac805f10a85c600f5/gin/benches/gin_tonic.rs)

> channel = "1.96.0"
>
> — [codeberg.org/cemoktra/gin-tonic/raw/commit/e31fae4f1f63811b119c3efa…](https://codeberg.org/cemoktra/gin-tonic/raw/commit/e31fae4f1f63811b119c3efac805f10a85c600f5/rust-toolchain.toml)

> Measured against prost 0.14.3 on an equivalent message with a UUID, 10 IP addresses, a string, and a nested map with 5 entries on AMD Ryzen AI 7 350.
>
> — [users.rust-lang.org/t/try-out-gin-tonic-prost-alternative/140124](https://users.rust-lang.org/t/try-out-gin-tonic-prost-alternative/140124)

</details>
