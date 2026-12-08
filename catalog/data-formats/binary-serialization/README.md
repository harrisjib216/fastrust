# Binary serialization

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md)</sub>

**The default:** bincode through serde, or serde_json as the wire or disk format.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**bitcode (compact binary Encode/Decode)**](softbearstudios-bitcode.md) | Binary format with its own derive that serializes 4x-6x and deserializes 1.4x-2.9x faster than bincode 1.3 via serde, with smaller output. | A | ✅ Holds up |
| [**msgpacker (MessagePack-style encoding with its own derives)**](codeberg-org-vlopes11-msgpacker.md) | MessagePack-style encoder with its own derives; 3.6x-20x faster serialize and up to 2.4x faster deserialize than rmp-serde, but derived structs are not standard MessagePack. | A | ✅ Holds up |
| [**rkyv (zero-copy deserialization)**](rkyv-rkyv.md) | Zero-copy archive format: reads data in place in nanoseconds instead of deserializing, and serializes plain-data arrays 35x faster than bincode 1.3. | A | ✅ Holds up |
| [**rmp-serde (MessagePack through serde)**](3hren-msgpack-rust.md) | MessagePack for serde: serializes 1.9x-5.1x and deserializes 1.8x-8.2x faster than serde_json with 2.3x-5.4x smaller output, but trails bincode and newer MessagePack crates. | A | ✅ Holds up |
| [**savefile (versioned binary serialization with raw-memory fast paths)**](avl-savefile.md) | Schema-versioned binary serializer with its own derives; 3x-5x faster serialize than bincode 1.3 and about 26x-34x on plain-data arrays. | A | ✅ Holds up |
| [**wincode (bincode-compatible serializer)**](anza-xyz-wincode.md) | Drop-in for bincode 1's wire format that serializes 3x-33x and deserializes 1.1x-26x faster than bincode 1.3.3 through serde. | A | ✅ Holds up |
| [**zerompk (serde-free MessagePack)**](nuskey8-zerompk.md) | MessagePack with its own derives instead of serde; 3.6x-17.5x faster serialize and 1.2x-3.6x faster deserialize than rmp-serde, same bytes. | A | ✅ Holds up |
| [**bincode 2 (Encode/Decode rewrite with varint config)**](bincode-org-bincode-bincode-2.md) | bincode's 2.x rewrite: serializes 1.6x-5.4x faster than bincode 1.3.3, but deserializes string-heavy data no faster, changes the wire format and is unmaintained. | A | 🟡 Holds up in part |
| [**capnp (Cap'n Proto for Rust)**](capnproto-capnproto-rust.md) | Cap'n Proto runtime that reads messages in place: 13.7x faster than bincode's full deserialize for selected log fields, but no faster to build and 1.4x-2.3x larger. | A | 🟡 Holds up in part |
| [**cbor4ii (CBOR through serde)**](quininer-cbor4ii.md) | CBOR serde format that serializes 2.8x-6x faster than serde_cbor and beats ciborium both ways, though it decodes no faster than serde_cbor. | A | 🟡 Holds up in part |
| [**flatbuffers (FlatBuffers Rust runtime)**](google-flatbuffers-rust.md) | FlatBuffers runtime for Rust: unchecked reads beat bincode's full deserialize 38x-99x, but the safe, verified path was slower than bincode on three of four datasets. | A | 🟡 Holds up in part |
| [**nanoserde (dependency-free SerBin/DeBin binary format)**](not-fl3-nanoserde.md) | Serde-free derive serializer with no dependencies; its binary format serializes 2.5x-3.6x faster than bincode 1.3 but deserializes strings no faster. | A | 🟡 Holds up in part |
| [**postcard (no_std serde binary format)**](jamesmunns-postcard.md) | Compact no_std serde format with a stable wire spec; serializes 1.3x-12x faster than bincode 1.3 but deserializes about 1.14x slower on string-heavy data. | A | 🟡 Holds up in part |
| [**serde-zap (binary format for serde traits)**](xangelix-serde-zap.md) | Binary format for plain serde derives that serializes 3x-12x faster than bincode 1.3 and about 2x faster than postcard, but deserializes owned data no faster. | A | 🟡 Holds up in part |
| [**serde_cbor (CBOR through serde, archived)**](pyfisch-cbor.md) | Archived serde CBOR crate that still beat serde_json in 2026: 1.9x-2.4x faster serialize, 1.35x-2.9x faster deserialize, 1.3x-2x smaller output, but unmaintained since 2021. | A | 🟡 Holds up in part |
| [**speedy (binary serialization)**](koute-speedy.md) | Fast custom-derive binary serializer, 3x-34x faster than bincode 1.3 to serialize, but unmaintained and dropped from the main benchmark. | A | 🟡 Holds up in part |
| [**Müsli (binary serialization)**](udoprog-musli.md) | Serde-like binary serialization framework whose packed mode beats bincode 1 by 1.4x-21x; its default storage and wire formats are slower than bincode. | C | 🟡 Holds up in part |
| [**borsh (Binary Object Representation Serializer for Hashing)**](near-borsh-rs.md) | Canonical binary format from NEAR for hashing and consensus; benchmarks at the same speed as bincode 1.3, not faster. | A | ❌ Doesn't hold up |
| [**ciborium (CBOR through serde)**](enarx-ciborium.md) | The most-used serde CBOR crate, but not faster than serde_json: it deserialized 1.12x-1.60x slower on all four benchmark datasets, with 1.3x-2x smaller output. | A | ❌ Doesn't hold up |
| [**DLHN (schemaless binary format, serde implementation)**](otake84-dlhn.md) | Compact schemaless binary format claiming to be "blazing fast"; it was slower than bincode 1.3 on every dataset of the benchmark it cites, though 1.4x-1.6x smaller. | A | ❌ Doesn't hold up |
| [**nachricht (nachricht-serde self-describing binary format)**](yasammez-nachricht.md) | Self-describing compact binary format whose stated goal of fast (de)serialization doesn't hold: it serialized slower than serde_json and up to 20x slower than bincode 1.3. | A | ❌ Doesn't hold up |
