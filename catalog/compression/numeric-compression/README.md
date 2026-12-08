# Integer and float compression

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md)</sub>

**The default:** zstd on raw bytes.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**pco (Pcodec numerical compression)**](pcodec-pcodec.md) | Numerical-column codec that compresses 1.4x-3.5x smaller than zstd or Parquet+zstd and decompresses 1.5x-3.7x faster, at similar compression speed. | A | ✅ Holds up |
| [**bitpacking (SIMD integer bit-packing)**](quickwit-oss-bitpacking.md) | Rust port of Lemire's simdcomp: SIMD bit-packing of u32 blocks, 3x-5x faster than its own scalar format in a 2018 benchmark. | C | 🟡 Holds up in part |
