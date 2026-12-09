# Zstandard, LZ4, Snappy and Brotli

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md)</sub>

**The default:** flate2, or the C library bindings.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**bzip2-turbo (BZip2 codec translated from 7-Zip)**](scryer-media-bzip2-turbo.md) | BZip2 codec translated from 7-Zip with the bzip2 crate's API; 1.5-1.8x faster encoding and 1.25-1.3x faster decoding on one thread, and it scales across threads. | A | ✅ Holds up |
| [**draco-rust (draco-core, pure-Rust Draco codec)**](filyus-draco-rust.md) | Pure-Rust Draco mesh and point-cloud codec, bitstream-compatible with Google's; 1.67-3.14x faster encode and 1.30-2.02x faster decode than C++ Draco 1.5.9. | A | ✅ Holds up |
| [**lzma-turbo (LZMA, LZMA2 and .xz codec)**](scryer-media-lzma-turbo.md) | Port of 7-Zip's LZMA/LZMA2/.xz codec; compresses about 1.9x faster than xz at identical output and decodes at 7-Zip speed, 1.5-3x faster than other Rust LZMA crates. | A | ✅ Holds up |
| [**zstd-native (pure-Rust Zstandard, against C libzstd)**](zcsizmadia-zstd-native.md) | Dependency-free pure-Rust zstd whose output is byte-identical to libzstd 1.6.0; on one Zen 3 core it compressed 1.06x-1.41x and decompressed about 1.03x as fast as the C library. | A | ✅ Holds up |
| [**bzip2 0.6 (libbz2-rs-sys Rust backend)**](trifectatechfoundation-bzip2-rs.md) | bzip2 crate 0.6 swapped C libbzip2 for a Rust port: 10-15% fewer cycles to compress, 4-10% fewer to decompress. | C | ✅ Holds up |
| [**bzip2-turbo-rs (safe-Rust bzip2 codec, against libbzip2)**](tee-git-com-hacer-bark-bzip2-turbo.md) | bzip2 codec in forbid(unsafe) Rust that sorts with SA-IS: about 1.2-1.3x libbzip2's compression speed and 1.67x its decode speed on Silesia, with the same output size. | C | ✅ Holds up |
| [**fast_rsync (pure-Rust librsync, MD4 format)**](dropbox-fast-rsync.md) | Pure-Rust librsync (MD4 format) whose SIMD signature calculation was 5.5x faster than the C library; deltas were only about 10% faster. | C | ✅ Holds up |
| [**logjar (searchable compressed log archives)**](zaydmulani09-logjar.md) | Template-based log archiver: 20-165x compression, smaller than xz -9 on all 12 LogHub sets, and grep without full decompression ~9-23x faster than gzip -dc \| grep. | C | ✅ Holds up |
| [**pbz2 (parallel bzip2)**](soof-golan-pbz2.md) | A pure-Rust bzip2 compressor and decompressor whose single-core compression is 2.2-2.4x the speed of the reference bzip2 and whose all-core speed beats lbzip2 by 1.3-1.8x. | C | ✅ Holds up |
| [**snap (pure-Rust Snappy)**](burntsushi-rust-snappy.md) | Pure-Rust Snappy with raw and frame formats; measured within about 10% of C++ Snappy either way on x86_64. | C | ✅ Holds up |
| [**snappy 7+ (Snappy compression for Node.js, against snappy 6)**](brooooooklyn-snappy.md) | The npm snappy package since version 7, a napi-rs binding of BurntSushi's rust-snappy that compressed 2.1x faster than the C++ binding it replaced. | C | ✅ Holds up |
| [**lz4_flex (pure-Rust LZ4)**](pseitz-lz4-flex.md) | Pure-Rust LZ4 that matches the C library when unsafe features are on; the default safe build is up to 20% slower than C. | A | 🟡 Holds up in part |
| [**mbrotli (safe-Rust Brotli encoder and decoder)**](m-compressors-mbrotli.md) | Safe-Rust Brotli port; in its own sweep it decodes about 4.5x and encodes about 2.3x faster than the brotli crate at q5, and edges past Google's C library on large inputs. | A | 🟡 Holds up in part |
| [**shiguredo_zstd (pure-Rust Zstandard for WebAssembly)**](shiguredo-zstd-rs.md) | A dependency-free, unsafe-free Zstandard for WebAssembly that compresses about 3.7x and decodes about 2x faster than ruzstd in the browser; the Emscripten C build stays somewhat faster. | A | 🟡 Holds up in part |
| [**yolowzstd (pure-Rust Zstandard codec)**](yolow92-yolowzstd.md) | Pure-Rust zstd codec; beats C libzstd's zstdmt about 3x on multi-core level 3/9 encode by framing independently, but libzstd stays faster on one core. | A | 🟡 Holds up in part |
| [**kompressor (rANS entropy coder for CompressAI, against its Python/C++ coder)**](npow-kompressor.md) | Byte-exact Rust port of CompressAI's rANS coder: about 4x faster on one thread, 56x on 24; no Python bindings yet. | C | 🟡 Holds up in part |
| [**lz4-napi (LZ4 for Node.js)**](antoniomuso-lz4-napi.md) | napi-rs binding of lz4_flex whose 'fastest LZ4 in Node.js' claim is untested; its benchmark only shows LZ4 is 8x-17x faster than gzip and level with snappy. | C | 🟡 Holds up in part |
| [**lz4rip (safe-Rust LZ4, derived from lz4_flex)**](paddor-lz4rip.md) | Safe-Rust LZ4 forked from lz4_flex; its own table shows compression 1.15x faster than C lz4 for 8% larger output, not the 1.5-1.6x its README headline claims. | C | 🟡 Holds up in part |
| [**minlz (S2 and MinLZ codecs)**](karpeleslab-minlz-rs.md) | Pure-Rust S2 (Snappy-compatible) and MinLZ codec whose decoder is reported 6x to 25x faster than Go's s2 per core, while its standard encoder is up to 2x slower. | C | 🟡 Holds up in part |
| [**orz (ROLZ compressor)**](richox-orz.md) | A ROLZ + Huffman compressor that matches xz -6 and zstd -19 sizes on enwik8 while encoding about 13x faster, but decodes about 7x slower than zstd. | C | 🟡 Holds up in part |
| [**oxidelta (VCDIFF delta encoder)**](sockudo-oxidelta.md) | Pure-Rust VCDIFF (xdelta3-format) encoder/decoder; one 1 MiB synthetic encode is 13% faster than xdelta3, and decode is never compared. | C | 🟡 Holds up in part |
| [**zrip (pure-Rust zstd codec, levels -7 to 4)**](paddor-zrip.md) | Safe pure-Rust zstd for levels -7 to 4; its charts put it level with C zstd, not ahead, and about 4x faster than ruzstd. | D | 🟡 Holds up in part |
| [**lz-fear (safe pure-Rust LZ4)**](main-rust-lz-fear.md) | Safe pure-Rust LZ4 whose "as fast as C" decompression measured 5.7x to 7.5x slower than C lz4 in lz4_flex's benchmark. | A | ❌ Doesn't hold up |
| [**lzma-rs (pure-Rust LZMA/xz decoder)**](gendx-lzma-rs.md) | Pure-Rust LZMA, LZMA2 and .xz decoder written for clarity; decompresses 3.5x to 4.1x slower than C liblzma through xz2. | A | ❌ Doesn't hold up |
| [**brotli (rust-brotli, pure-Rust Brotli)**](dropbox-rust-brotli.md) | Pure-Rust Brotli encoder and decoder ported from Google's C library; measured slower than C, from 72% of its decode speed (2016) to about 3x its time (2026 chart). | C | ❌ Doesn't hold up |
| [**oxiarc-zstd (pure-Rust Zstandard decoder)**](cool-japan-oxiarc.md) | Hardened pure-Rust Zstandard decoder and encoder that decodes at roughly half to four-fifths of libzstd's speed on typical data. | C | ❌ Doesn't hold up |
| [**ruzstd (pure-Rust zstd)**](killingspark-zstd-rs.md) | Pure-Rust zstd decoder and partial encoder; 1.4x to 3.5x slower than the C library behind the zstd crate. | C | ❌ Doesn't hold up |
| [**ziftsieve (search LZ-compressed data via literals)**](santhreal-ziftsieve.md) | Bloom-filter index over LZ literals to skip blocks when searching compressed data; its '5x' and '10-100x' are arithmetic its own audit calls unmeasured. | D | ❌ Doesn't hold up |
