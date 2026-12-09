# Base64, hex and encoding

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md)</sub>

**The default:** The base64 and hex crates.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**base32-simd**](nugine-simd-base32-simd.md) | SIMD base32 codec measured 2-8.7x faster decoding and 1.8-5.1x faster encoding than data-encoding, but never published to crates.io. | A | ✅ Holds up |
| [**base64-codec (SIMD Base64 with MIME line wrapping)**](pimalaya-base64-codec.md) | SIMD Base64 codec with MIME line handling: 12x to 34x the base64 crate on AVX-512 and about 8x on AVX2. | A | ✅ Holds up |
| [**const-hex**](danipopes-const-hex.md) | Drop-in replacement for the hex crate with SIMD and const-eval, measured 6x-99x faster than hex and up to 158x faster than std formatting. | A | ✅ Holds up |
| [**faster-hex**](nervosnetwork-faster-hex.md) | SIMD hex encoding and decoding, measured 6x-71x faster than the hex crate by a third party. | A | ✅ Holds up |
| [**muhex (SIMD hex encoding, against the hex crate)**](cfcosta-muhex.md) | Nightly-only SIMD hex encoder/decoder: 100-200x faster than the hex crate on large buffers and 1.2-7.8x faster than faster-hex. | A | ✅ Holds up |
| [**quoted-printable-codec (SIMD quoted-printable for MIME)**](pimalaya-quoted-printable-codec.md) | SIMD quoted-printable encoder and decoder: 10x to 63x the quoted_printable crate on AVX-512. | A | ✅ Holds up |
| [**yolow64 (SIMD Base64, against the base64 crate)**](yolow92-yolow64.md) | SIMD Base64 codec that encoded and decoded 1 MiB about 10x faster than the base64 crate's default engine and 2x-2.5x faster than its SIMD engine on an AVX2 desktop, with strict RFC 4648 validation. | A | ✅ Holds up |
| [**base58-turbo**](tee-git-com-hacer-bark-base58-turbo.md) | Safe-Rust base58 codec for any length and alphabet that takes ~80-95% less time per operation than bs58 (about 5x-20x) on 16-128 byte inputs in its own benchmark. | C | ✅ Holds up |
| [**base64 0.23 (Simd engine)**](marshallpierce-rust-base64-simd-engine.md) | The base64 crate's own SIMD engine (0.23+): 3.7x faster encode and up to 7.1x faster decode than its scalar engine, if you opt in. | C | ✅ Holds up |
| [**base64-turbo (SIMD Base64 codec)**](tee-git-com-hacer-bark-base64-turbo.md) | Base64 codec with runtime-dispatched AVX-512 VBMI, AVX2 and NEON kernels; 2-6x faster than the base64 crate's SIMD engine, level with C Turbo-Base64 on Zen 5. | C | ✅ Holds up |
| [**base85-simd**](cipherstash-base85-simd.md) | SIMD RFC 1924 base85 codec, a drop-in for the base85 crate, that decodes about 9-10x and encodes 1.6-2.7x faster on buffers of 1 KiB and up. | C | ✅ Holds up |
| [**bs64 (SIMD Base64 encoding and decoding)**](ozgb-bs64.md) | AVX2 Base64 codec about 5-6x faster than the base64 crate on one 2023 laptop benchmark. | C | ✅ Holds up |
| [**encodify (Base64, Base32 and quoted-printable)**](stalwartlabs-encodify.md) | Mail-stack codec library (Base64, Base32, quoted-printable, RFC 2047, UTF-7, PEM) measured 9.6-11x faster than base64's default engine and 3.9-4.8x faster than data-encoding at Base32. | C | ✅ Holds up |
| [**five8 (base58 for 32- and 64-byte arrays)**](kevinheavey-five8.md) | Firedancer's base58 algorithm for 32- and 64-byte arrays: 6.5-8.8x faster decoding and 9.6-27x faster encoding than bs58 in its own benchmark. | C | ✅ Holds up |
| [**hex-simd**](nugine-simd-hex-simd.md) | SIMD hex encoder/decoder measured 18x-23x faster than the hex crate on 1-4 KiB inputs by its author. | C | ✅ Holds up |
| [**uuid 1.23.5+ (branchless hex parsing and formatting)**](uuid-rs-uuid-hex-parsing.md) | uuid 1.23.5 replaced table-driven hex parsing with branchless auto-vectorized code: about half the instructions to parse a UUID string, no API change. | C | ✅ Holds up |
| [**vlen (length-prefixed varint, against LEB128)**](harrychin-vlen.md) | Varint with the length in the first byte: bulk decode 2.5-14x faster than LEB128 on Apple silicon, byte-for-byte as compact below 2^28. | C | ✅ Holds up |
| [**varint-simd (SIMD LEB128 varints)**](as-com-varint-simd.md) | SSSE3/AVX2 varint (LEB128) encoder and decoder measured 2x to 4x faster than prost's varint decoding, on x86_64 built with target-cpu only. | A | 🟡 Holds up in part |
| [**array-bytes (Hexify / Dehexify)**](hack-ink-array-bytes.md) | Hex and byte-array helpers from the Substrate ecosystem; hex encoding 7.8x and decoding 4.8x faster than the hex crate, but well behind const-hex at encoding. | C | 🟡 Holds up in part |
| [**base100 (base💯 emoji encoding)**](adamniederer-base100.md) | Encodes each byte as one emoji; it piped 247 MiB/s against GNU base64's 232 MiB/s, and 2.4x base64 with 2017 AVX2 code since replaced. | C | 🟡 Holds up in part |
| [**base64-simd**](nugine-simd-base64-simd.md) | SIMD base64 encoder/decoder; 6x-8.5x faster than the base64 crate in 2023, a gap base64 0.23's own SIMD engine has mostly closed. | C | 🟡 Holds up in part |
| [**bs58 (Base58 codec)**](nullus157-bs58-rs.md) | The most-used Rust Base58 codec: about 2.4x faster than the base58 crate at decoding and 10-40x faster than rust-base58, by its 2016 README; newer crates now beat it. | C | 🟡 Holds up in part |
| [**hyper64 (SIMD Base64 encoder/decoder)**](glastor-core-hyper64.md) | SIMD Base64 crate with a base64::Engine-compatible API, measured 3-4x faster than the base64 crate's 0.22 scalar engine, but not against base64 0.23's own SIMD engine or other SIMD crates. | C | 🟡 Holds up in part |
| [**rbase64**](uhmarcel-rbase64.md) | Base64 crate whose 4x to 5x wins over base64 0.20 on large buffers come from rayon multithreading; below 128 KiB, single-threaded, it is 1.2x to 4.5x faster. | C | 🟡 Holds up in part |
| [**simd-yenc (yEnc decoding and CRC-32, against rapidyenc)**](infinidysk-simd-yenc.md) | Pure-Rust port of rapidyenc's SIMD yEnc decoder with the same output; its README reports 1.6x-2x rapidyenc's decode speed, from a harness that is not published. | C | 🟡 Holds up in part |
| [**vb64**](mcy-vb64.md) | Portable-SIMD base64 codec; 2x to 2.5x faster decoding than base64 on Zen 2 with AVX2, even with SSSE3 only; nightly-only and unmaintained. | C | 🟡 Holds up in part |
| [**base-x-native (base-x with a Neon/Rust encoder, against the JavaScript base-x)**](orkon-base-x-native.md) | A 2017 Rust-backed fork of base-x whose only evidence is a screenshot: encoding about 5.5x faster, decoding about 1.26x. | D | 🟡 Holds up in part |
| [**corncobs (COBS encoder and decoder)**](cbiffle-corncobs.md) | Small no_std COBS codec that its author measured at about 60x faster decode and 3x faster encode than postcard-cobs in 2022. | D | 🟡 Holds up in part |
| [**fast32 (base32/base64 for integers, UUIDs and bytes)**](rogusdev-fast32.md) | Integer-aware Crockford base32/base64 claiming 15-100% over crockford and data-encoding, without published numbers. | D | 🟡 Holds up in part |
| [**uuidtoa (hyphenated UUID printing to io::Write)**](jwilm-uuidtoa.md) | 2018 crate that printed hyphenated UUIDs about 10x faster than uuid 0.6's Display; uuid 1.x now does the same itself, and uuidtoa only works with uuid <= 0.6. | C | ❌ Doesn't hold up |
