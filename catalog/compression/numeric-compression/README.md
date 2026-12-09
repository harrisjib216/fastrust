# Integer and float compression

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md)</sub>

**The default:** zstd on raw bytes.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**pco (Pcodec numerical compression)**](pcodec-pcodec.md) | Numerical-column codec that compresses 1.4x-3.5x smaller than zstd or Parquet+zstd and decompresses 1.5x-3.7x faster, at similar compression speed. | A | ✅ Holds up |
| [**shrewd (shrewd-rs, compressed read-only i64/f64 vectors with random access)**](mrtankus-shrewd-rs.md) | Read-only packed i64/f64 vector with O(1) random access: up to 8x smaller than Vec<i64>, about 2x faster for lookups only when that moves the data into a faster cache level. | A | ✅ Holds up |
| [**fastpfor (pure-Rust FastPFor integer compression)**](fast-pack-fastpfor-rs.md) | Pure-Rust FastPFor that encodes in 1.26x to 1.54x fewer cycles than the C++ original and decodes in 1.06x to 1.53x fewer, with compatible output. | C | ✅ Holds up |
| [**fastalp (ALP float compression)**](webc-site-fastalp.md) | Pure-Rust ALP float codec; its README shows ~22x zstd's decode speed and 3.8x C++ ALP's compression speed, but the ratio claim dropped from +60% to +28% since launch. | A | 🟡 Holds up in part |
| [**bitpacking (SIMD integer bit-packing)**](quickwit-oss-bitpacking.md) | Rust port of Lemire's simdcomp: SIMD bit-packing of u32 blocks, 3x-5x faster than its own scalar format in a 2018 benchmark. | C | 🟡 Holds up in part |
| [**alp (Adaptive Lossless floating-Point compression in Rust)**](spiraldb-alp.md) | Pure-Rust ALP and ALP-RD floating-point encoders used by Vortex; said to compress 20-50% faster than the C++ original, with no data shown. | D | 🟡 Holds up in part |
