# Compression

<sub>[fastrust](../../README.md) › [Catalog](../README.md)</sub>

## [Deflate, zlib and gzip](deflate-and-gzip/README.md)

**The default:** flate2 with its default miniz_oxide backend.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**@r1ck404/fast-pako (pako's zlib ported to Rust/WebAssembly, against pako)**](deflate-and-gzip/r1ck404-fast-packages-fast-pako.md) | pako's zlib ported to Rust/WebAssembly with byte-identical output; ungzip 5-6x, inflate 4x and level-1 deflate 3x faster than pako, default-level deflate about 2x. | A | ✅ Holds up |
| [**gzp (parallel gzip compression)**](deflate-and-gzip/sstadick-gzp.md) | Parallel gzip, zlib, deflate and Snappy writer built on flate2; about 15x faster gzip compression on 16 threads than on one, with standard gzip output. | A | ✅ Holds up |
| [**rflate (@deandret/rflate: fflate's API on zlib-rs compiled to WebAssembly)**](deflate-and-gzip/deandret-rflate.md) | fflate's exact API over zlib-rs in wasm: about 3x faster compression and 5-10x faster decompression than fflate, at six times the bundle size. | A | ✅ Holds up |
| [**sirocco (pure-Rust DEFLATE, zlib and gzip)**](deflate-and-gzip/srijs-sirocco.md) | Pure-Rust port of libdeflate's design with zlib's levels and streaming: 2.3x to 6.4x zlib's compression speed at the same ratio, and 15% to 82% faster inflate than zlib-rs. | A | ✅ Holds up |
| [**zlib-rs (flate2 zlib-rs backend)**](deflate-and-gzip/trifectatechfoundation-zlib-rs.md) | Rust port of zlib-ng as a flate2 backend; inflates about 1.3x and deflates 1.9x to 2.6x faster than flate2's default miniz_oxide. | A | ✅ Holds up |
| [**libdeflater (libdeflate bindings)**](deflate-and-gzip/libdeflater-libdeflater.md) | Bindings to libdeflate for whole-buffer gzip/zlib; 2019 README shows 2-3x over flate2's old C miniz default. | B | ✅ Holds up |
| [**compression-rspack-plugin (Rust parallel gzip/brotli asset compression for Rspack, against compression-webpack-plugin)**](deflate-and-gzip/ramon-villain-compression-rspack-plugin.md) | A drop-in Rust replacement for compression-webpack-plugin in Rspack: 3x faster compression phase and 2.2x faster build on a 1,400-asset production app. | C | ✅ Holds up |
| [**deflate-turbo (safe-Rust DEFLATE/zlib/gzip with libdeflate's algorithms)**](deflate-and-gzip/tee-git-com-hacer-bark-deflate-turbo.md) | Safe-Rust port of libdeflate's algorithms: 2.6x miniz_oxide's compression speed at level 6 and 1.7x its decoding. | C | ✅ Holds up |
| [**fastgzip (one-pass gzip for streams of small, similar payloads)**](deflate-and-gzip/aryehlev-fastgzip.md) | gzip for streams of small similar payloads at about 30% of libdeflate level 1's time, for 1-3% larger output. | C | ✅ Holds up |
| [**fdeflate (safe-Rust inflate, PNG-tuned)**](deflate-and-gzip/image-rs-fdeflate.md) | Safe-Rust deflate decoder from image-rs; inflated 1.5x to 1.6x faster than miniz_oxide in a flate2 prototype. | A | 🟡 Holds up in part |
| [**noflate (no_std sans-io DEFLATE/zlib/gzip)**](deflate-and-gzip/sile-noflate.md) | Dependency-free, no_std, safe-Rust DEFLATE/zlib/gzip codec; decodes 1.9x to 2.5x faster than flate2 (miniz_oxide), but encodes slower than flate2 on newer CPUs and on small inputs. | A | 🟡 Holds up in part |
| [**zlib-ng via flate2 (libz-ng-sys backend)**](deflate-and-gzip/rust-lang-libz-sys-zlib-ng.md) | flate2's zlib-ng C backend: level-6 deflate 2.1x to 2.7x faster than miniz_oxide; inflate gains are small to none. | A | 🟡 Holds up in part |
| [**zune-inflate (DEFLATE/zlib/gzip decoder)**](deflate-and-gzip/etemesi254-zune-image-zune-inflate.md) | Pure-Rust whole-buffer inflate modelled on libdeflate: about 1.85x faster than flate2/miniz_oxide on zlib data, level on gzip, and 1.5x to 2.5x slower than libdeflate. | B | 🟡 Holds up in part |
| [**@medicomind/rolldown-compression (Rust gzip/brotli/zstd asset compression for Rolldown and Vite, against node:zlib)**](deflate-and-gzip/medico-mind-rolldown-compression.md) | A Rust build-time compression plugin for Rolldown and Vite: 1.4x to 3.2x faster than node:zlib on a synthetic dist, and 5.4x on one real build, mostly by using every core. | C | 🟡 Holds up in part |
| [**isal-rs (Intel ISA-L gzip bindings, against flate2)**](deflate-and-gzip/milesgranger-isal-rs.md) | Rust bindings to Intel ISA-L's igzip; committed benchmarks show 1.2-2.8x over zlib-ng flate2, not the README's 5-10x over default flate2. | C | 🟡 Holds up in part |
| [**wasm-fast-compress (@addmaple/gzip, lz4 and brotli in Rust/WebAssembly, against pako, lz4js and brotli)**](deflate-and-gzip/addmaple-wasm-fast-compress.md) | Rust/WebAssembly gzip, LZ4 and Brotli for the browser: gzip 3.1-5.0x faster than pako and LZ4 2.9x faster than lz4js on 1.28 MB of JSON; its 90x Brotli claim doesn't add up. | C | 🟡 Holds up in part |
| [**zenflate (pure-Rust libdeflate port)**](deflate-and-gzip/imazen-zenflate.md) | Safe pure-Rust libdeflate port: 2x faster than miniz_oxide at level 6 and faster on decode, but flate2 on zlib-rs still decodes Silesia files faster. | C | 🟡 Holds up in part |
| [**zopfli-rs (bindings to Google's C zopfli)**](deflate-and-gzip/dfrankland-zopfli-rs.md) | 2018 bindings to Google's C zopfli; 1.04x to 2.06x faster than the then-current pure-Rust zopfli 0.3.7 on random bytes, a gap that shrinks with input size and has not been remeasured. | C | 🟡 Holds up in part |
| [**libflate (pure-Rust DEFLATE, zlib and gzip)**](deflate-and-gzip/sile-libflate.md) | A pure-Rust DEFLATE/zlib/gzip implementation whose own benchmark has it decoding 1.41x slower than flate2 and encoding faster only by compressing less; not a speed upgrade. | B | ❌ Doesn't hold up |
| [**gzippy (parallel gzip, against pigz and GNU gzip)**](deflate-and-gzip/jackdanger-gzippy.md) | Rust gzip/pigz drop-in billed as 'the fastest parallel gzip' whose only published pigz comparison has it 5.5% slower at -9 on 4 threads. | C | ❌ Doesn't hold up |

## [Zstandard, LZ4, Snappy and Brotli](other-codecs/README.md)

**The default:** flate2, or the C library bindings.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**@r1ck404/fast-brotli-wasm (rewritten Rust brotli hot paths, against brotli-wasm)**](other-codecs/r1ck404-fast-packages-fast-brotli-wasm.md) | The Rust brotli crates with rewritten encoder hot paths and a new decoder, as a byte-identical brotli-wasm drop-in: compression 2.4-3.4x and decompression 2.0-2.3x faster. | A | ✅ Holds up |
| [**bzip2-turbo (BZip2 codec translated from 7-Zip)**](other-codecs/scryer-media-bzip2-turbo.md) | BZip2 codec translated from 7-Zip with the bzip2 crate's API; 1.5-1.8x faster encoding and 1.25-1.3x faster decoding on one thread, and it scales across threads. | A | ✅ Holds up |
| [**draco-rust (draco-core, pure-Rust Draco codec)**](other-codecs/filyus-draco-rust.md) | Pure-Rust Draco mesh and point-cloud codec, bitstream-compatible with Google's; 1.67-3.14x faster encode and 1.30-2.02x faster decode than C++ Draco 1.5.9. | A | ✅ Holds up |
| [**gdelta (GDelta delta compression in Rust, against VCDIFF)**](other-codecs/imgajeed76-gdelta.md) | Pure-Rust GDelta delta encoder: about 5x faster encoding than open-vcdiff with slightly better compression on its synthetic suite; bsdiff still compresses smaller. | A | ✅ Holds up |
| [**lzfse_rust (pure Rust LZFSE codec)**](other-codecs/shampoofactory-lzfse-rust.md) | Pure Rust LZFSE encoder and decoder; its author's benchmark has Apple's C reference 1.07-1.28x slower at decoding and 1.11-5.10x slower at encoding on the Snappy corpus. | A | ✅ Holds up |
| [**lzma-turbo (LZMA, LZMA2 and .xz codec)**](other-codecs/scryer-media-lzma-turbo.md) | Port of 7-Zip's LZMA/LZMA2/.xz codec; compresses about 1.9x faster than xz at identical output and decodes at 7-Zip speed, 1.5-3x faster than other Rust LZMA crates. | A | ✅ Holds up |
| [**zstd-native (pure-Rust Zstandard, against C libzstd)**](other-codecs/zcsizmadia-zstd-native.md) | Dependency-free pure-Rust zstd whose output is byte-identical to libzstd 1.6.0; on one Zen 3 core it compressed 1.06x-1.41x and decompressed about 1.03x as fast as the C library. | A | ✅ Holds up |
| [**bzip2 0.6 (libbz2-rs-sys Rust backend)**](other-codecs/trifectatechfoundation-bzip2-rs.md) | bzip2 crate 0.6 swapped C libbzip2 for a Rust port: 10-15% fewer cycles to compress, 4-10% fewer to decompress. | B | ✅ Holds up |
| [**bidiff 2.0 (parallel bsdiff-style binary diff and patch)**](other-codecs/divvun-bidiff.md) | Parallel bsdiff-style binary differ: sub-second to 2 s diffs where bsdiff 4.3 takes 3-15 minutes, at the cost of patches up to about 2.3x larger. | C | ✅ Holds up |
| [**bzip2-turbo-rs (safe-Rust bzip2 codec, against libbzip2)**](other-codecs/tee-git-com-hacer-bark-bzip2-turbo.md) | bzip2 codec in forbid(unsafe) Rust that sorts with SA-IS: about 1.2-1.3x libbzip2's compression speed and 1.67x its decode speed on Silesia, with the same output size. | C | ✅ Holds up |
| [**density-rs (Density compression rewritten in Rust, against LZ4 and Snappy)**](other-codecs/g1mv-density.md) | Pure-Rust port of the Density codec: chameleon compresses dickens about 4.6x faster than lz4_flex at a better ratio, with equal decompression speed. | C | ✅ Holds up |
| [**draco-oxide (Draco mesh codec, against Google Draco)**](other-codecs/reearth-draco-oxide.md) | Pure-Rust Draco codec, bitstream-compatible with Google Draco: decode 1.4-1.9x faster with less peak memory, encode at parity. | C | ✅ Holds up |
| [**fast_rsync (pure-Rust librsync, MD4 format)**](other-codecs/dropbox-fast-rsync.md) | Pure-Rust librsync (MD4 format) whose SIMD signature calculation was 5.5x faster than the C library; deltas were only about 10% faster. | C | ✅ Holds up |
| [**logjar (searchable compressed log archives)**](other-codecs/zaydmulani09-logjar.md) | Template-based log archiver: 20-165x compression, smaller than xz -9 on all 12 LogHub sets, and grep without full decompression ~9-23x faster than gzip -dc \| grep. | C | ✅ Holds up |
| [**palmdoc-compression (PalmDoc/MOBI LZ77)**](other-codecs/codetheweb-palmdoc-compression.md) | PalmDoc LZ77 for MOBI/AZW ebooks: compresses 314-443x faster than Calibre's C code; decompresses about 15% slower. | C | ✅ Holds up |
| [**pbz2 (parallel bzip2)**](other-codecs/soof-golan-pbz2.md) | A pure-Rust bzip2 compressor and decompressor whose single-core compression is 2.2-2.4x the speed of the reference bzip2 and whose all-core speed beats lbzip2 by 1.3-1.8x. | C | ✅ Holds up |
| [**snap (pure-Rust Snappy)**](other-codecs/burntsushi-rust-snappy.md) | Pure-Rust Snappy with raw and frame formats; measured within about 10% of C++ Snappy either way on x86_64. | C | ✅ Holds up |
| [**snappy 7+ (Snappy compression for Node.js, against snappy 6)**](other-codecs/brooooooklyn-snappy.md) | The npm snappy package since version 7, a napi-rs binding of BurntSushi's rust-snappy that compressed 2.1x faster than the C++ binding it replaced. | C | ✅ Holds up |
| [**lz4_flex (pure-Rust LZ4)**](other-codecs/pseitz-lz4-flex.md) | Pure-Rust LZ4 that matches the C library when unsafe features are on; the default safe build is up to 20% slower than C. | A | 🟡 Holds up in part |
| [**mbrotli (safe-Rust Brotli encoder and decoder)**](other-codecs/m-compressors-mbrotli.md) | Safe-Rust Brotli port; in its own sweep it decodes about 4.5x and encodes about 2.3x faster than the brotli crate at q5, and edges past Google's C library on large inputs. | A | 🟡 Holds up in part |
| [**shiguredo_zstd (pure-Rust Zstandard for WebAssembly)**](other-codecs/shiguredo-zstd-rs.md) | A dependency-free, unsafe-free Zstandard for WebAssembly that compresses about 3.7x and decodes about 2x faster than ruzstd in the browser; the Emscripten C build stays somewhat faster. | A | 🟡 Holds up in part |
| [**simd-brotli**](other-codecs/mnwa-rust-brotli.md) | SIMD fork of the Rust brotli crate whose q10/q11 encoder beats Google's C Brotli by about 1.8x on one file, while C stays faster at q0-q9. | A | 🟡 Holds up in part |
| [**szs (Yaz0/SZS compression for Nintendo GameCube/Wii data)**](other-codecs/riidefi-riistudio-szs.md) | Yaz0/SZS encoder library with many game-matching algorithms; its ULTRA preset beats wszst ultra by about a third, but its fast preset trails oead. | A | 🟡 Holds up in part |
| [**yolowzstd (pure-Rust Zstandard codec)**](other-codecs/yolow92-yolowzstd.md) | Pure-Rust zstd codec; beats C libzstd's zstdmt about 3x on multi-core level 3/9 encode by framing independently, but libzstd stays faster on one core. | A | 🟡 Holds up in part |
| [**kompressor (rANS entropy coder for CompressAI, against its Python/C++ coder)**](other-codecs/npow-kompressor.md) | Byte-exact Rust port of CompressAI's rANS coder: about 4x faster on one thread, 56x on 24; no Python bindings yet. | C | 🟡 Holds up in part |
| [**lz4-napi (LZ4 for Node.js)**](other-codecs/antoniomuso-lz4-napi.md) | napi-rs binding of lz4_flex whose 'fastest LZ4 in Node.js' claim is untested; its benchmark only shows LZ4 is 8x-17x faster than gzip and level with snappy. | C | 🟡 Holds up in part |
| [**lz4rip (safe-Rust LZ4, derived from lz4_flex)**](other-codecs/paddor-lz4rip.md) | Safe-Rust LZ4 forked from lz4_flex; its own table shows compression 1.15x faster than C lz4 for 8% larger output, not the 1.5-1.6x its README headline claims. | C | 🟡 Holds up in part |
| [**minlz (S2 and MinLZ codecs)**](other-codecs/karpeleslab-minlz-rs.md) | Pure-Rust S2 (Snappy-compatible) and MinLZ codec whose decoder is reported 6x to 25x faster than Go's s2 per core, while its standard encoder is up to 2x slower. | C | 🟡 Holds up in part |
| [**mzstd**](other-codecs/m-compressors-mzstd.md) | Safe-Rust Zstandard writing byte-identical frames to C zstd; roughly C speed on large inputs, much faster on tiny ones, slightly slower to decompress. | C | 🟡 Holds up in part |
| [**orz (ROLZ compressor)**](other-codecs/richox-orz.md) | A ROLZ + Huffman compressor that matches xz -6 and zstd -19 sizes on enwik8 while encoding about 13x faster, but decodes about 7x slower than zstd. | C | 🟡 Holds up in part |
| [**oxidelta (VCDIFF delta encoder)**](other-codecs/sockudo-oxidelta.md) | Pure-Rust VCDIFF (xdelta3-format) encoder/decoder; one 1 MiB synthetic encode is 13% faster than xdelta3, and decode is never compared. | C | 🟡 Holds up in part |
| [**safelz4 (Python bindings for the lz4_flex Rust crate)**](other-codecs/lvivona-safelz4.md) | Pure-Rust LZ4 for Python whose '2x faster streaming' claim is half benchmark artifact; on whole buffers it is level with or slower than python-lz4. | C | 🟡 Holds up in part |
| [**ziso (multithreaded ZSO/CSO disc-image compressor, Rust)**](other-codecs/danixu-ziso-compressor-rust.md) | Multithreaded LZ4 ZSO/CSO disc-image converter; 4.8x-6.1x faster compression than the author's single-threaded C++ predecessor on a 12-thread laptop, decompression 0.8x-1.7x. | C | 🟡 Holds up in part |
| [**zx0 (Rust ZX0 compressor)**](other-codecs/thedjinn-zx0-rs.md) | Pure-Rust port of the ZX0 8-bit compressor, said to be about 40% faster than the C original; salvador is orders of magnitude faster still. | C | 🟡 Holds up in part |
| [**Bürli (burli)**](other-codecs/paddor-burli.md) | Pure-Rust, unsafe-free Brotli codec with a q0-q5 encoder that its charts show ahead of Google's C Brotli on small inputs, with no numbers given in text. | D | 🟡 Holds up in part |
| [**tmf (compact 3D mesh format)**](other-codecs/fractalfir-tmf.md) | Pure-Rust lossy mesh format that reads about 10x faster than Draco on a small test mesh, at several times Draco's file size. | D | 🟡 Holds up in part |
| [**zrip (pure-Rust zstd codec, levels -7 to 4)**](other-codecs/paddor-zrip.md) | Safe pure-Rust zstd for levels -7 to 4; its charts put it level with C zstd, not ahead, and about 4x faster than ruzstd. | D | 🟡 Holds up in part |
| [**lz-fear (safe pure-Rust LZ4)**](other-codecs/main-rust-lz-fear.md) | Safe pure-Rust LZ4 whose "as fast as C" decompression measured 5.7x to 7.5x slower than C lz4 in lz4_flex's benchmark. | A | ❌ Doesn't hold up |
| [**lzma-rs (pure-Rust LZMA/xz decoder)**](other-codecs/gendx-lzma-rs.md) | Pure-Rust LZMA, LZMA2 and .xz decoder written for clarity; decompresses 3.5x to 4.1x slower than C liblzma through xz2. | A | ❌ Doesn't hold up |
| [**oxiarc-zstd (pure-Rust Zstandard decoder)**](other-codecs/cool-japan-oxiarc.md) | Hardened pure-Rust Zstandard decoder and encoder that decodes at roughly half to four-fifths of libzstd's speed on typical data. | B | ❌ Doesn't hold up |
| [**ruzstd (pure-Rust zstd)**](other-codecs/killingspark-zstd-rs.md) | Pure-Rust zstd decoder and partial encoder; 1.4x to 3.5x slower than the C library behind the zstd crate. | B | ❌ Doesn't hold up |
| [**brotli (rust-brotli, pure-Rust Brotli)**](other-codecs/dropbox-rust-brotli.md) | Pure-Rust Brotli encoder and decoder ported from Google's C library; measured slower than C, from 72% of its decode speed (2016) to about 3x its time (2026 chart). | C | ❌ Doesn't hold up |
| [**xsnappy (Snappy port)**](other-codecs/blackredscarf-xsnappy.md) | Rust Snappy port whose 2.5-5x lead over C++ rests on a prebuilt DLL that runs several times slower than C++ Snappy measured elsewhere; snap is faster than xsnappy. | C | ❌ Doesn't hold up |
| [**ziftsieve (search LZ-compressed data via literals)**](other-codecs/santhreal-ziftsieve.md) | Bloom-filter index over LZ literals to skip blocks when searching compressed data; its '5x' and '10-100x' are arithmetic its own audit calls unmeasured. | D | ❌ Doesn't hold up |

## [Archives (zip, tar)](archives/README.md)

**The default:** The zip crate (zip2) and tar.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**rarpar (RAR extraction and PAR2/PAR3 repair CLI, with the par2-rs and reedsolomon-rs crates)**](archives/scryer-media-rarpar.md) | RAR extractor and PAR2/PAR3 repair tool; 1.3x to 3.1x faster than UnRAR and 1.4x to 3.1x faster than par2cmdline-turbo on heavy repairs across ten machines, with a few PAR2 shapes still slower. | A | ✅ Holds up |
| [**sevenz-turbo (7z archive reader and writer; fork of sevenz-rust2)**](archives/scryer-media-sevenz-turbo.md) | Performance fork of sevenz-rust2: 1.5x to 3.1x faster than it, LZMA2 decode at 7-Zip parity, with C, assembly and unsafe code. | A | ✅ Holds up |
| [**@electron-internal/extract-zip (Rust zip extraction for Electron's tooling, against extract-zip)**](archives/electron-extract-zip.md) | Electron's Rust replacement for the extract-zip npm package, about 1.9x faster on archives with many entries and up to 9.4x on large compressible files. | C | ✅ Holds up |
| [**node-zip-rs (zip reading and writing for Node.js on the Rust zip crate via napi-rs)**](archives/seokju-na-node-zip-rs.md) | A napi-rs zip reader that reads a whole archive about 1.9x faster than yauzl in its one benchmark. | C | ✅ Holds up |
| [**rarchive (pure-Rust RAR 1.5-5, ZIP and 7z reader with parallel, low-priority decoding)**](archives/gelenmedya-rarchive.md) | A pure-Rust RAR/ZIP/7z reader that decodes RAR 5 1.8-4.5x faster than UnRAR on one thread and up to 16x with its parallel mode. | C | ✅ Holds up |
| [**@jvitormelo/anyzip (in-memory zip/7z/rar extraction in Rust for Node and Bun, against fflate, libarchive-wasm and bsdtar)**](archives/jvitormelo-anyzip.md) | Hardened in-memory zip, 7z and rar extraction in Rust for Node and Bun: about 3x fflate on zips under Node, 4x libarchive-wasm on 7z, without spawning bsdtar. | A | 🟡 Holds up in part |
| [**backhand (unsquashfs-backhand, SquashFS extraction)**](archives/wcampbell0x2a-backhand.md) | Pure-Rust SquashFS reader/writer whose unsquashfs is up to 1.7x faster than squashfs-tools on small firmware images and uses about 40-50% less heap, but slower on an AppImage. | A | 🟡 Holds up in part |
| [**Cram (multi-format archiver with a deduplicating .cram format)**](archives/lukr54-cram.md) | Archiver with a deduplicating native format: 6-11x faster than 7-Zip's default to create, smaller only when the data repeats. | A | 🟡 Holds up in part |
| [**tar-codec (Astral's tar reader and writer)**](archives/astral-sh-astral-codec.md) | Strict tar parser and writer used by uv; about 2x to 8x faster than astral-tokio-tar, but against the tar crate only faster on many small files and slower on a single large one. | A | 🟡 Holds up in part |
| [**arx (mountable, random-access file archive on the Jubako container format)**](archives/jubako-arx.md) | tar alternative whose archives list and extract single files 10x to 75x faster than tar.zst and mount directly, but take longer to create. | C | 🟡 Holds up in part |
| [**LRGEX Compress (Windows right-click zstd archiver)**](archives/lrgex-compress.md) | Explorer right-click zstd archiver; 1.7x 7-Zip's fastest preset on average, but only ahead on data that does not compress. | C | 🟡 Holds up in part |
| [**rawzip (zip archive reader and writer)**](archives/nickbabcock-rawzip.md) | Zero-dependency zip archive reader and writer; 9x faster than the zip crate at reading 100,000 tiny entries and 5.3x at writing, in its author's benchmark. | C | 🟡 Holds up in part |
| [**rust-par2 (PAR2 verify and repair)**](archives/thedancingdeveloper-org-rust-par2.md) | Pure-Rust PAR2 verify and repair library; verifies damaged sets 1.5x faster than par2cmdline-turbo, but a full repair is slower unless verify was already run. | C | 🟡 Holds up in part |
| [**exarch (secure archive extraction in Rust, with Python and Node bindings)**](archives/bug-ops-exarch.md) | Rust archive extractor with built-in zip-bomb and path-traversal checks; about as fast as Python's tarfile/zipfile (1.10x on average), not meaningfully faster. | D | 🟡 Holds up in part |

## [Content-defined chunking](content-defined-chunking/README.md)

**The default:** FastCDC (the fastcdc crate's v2020 chunker).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**MinCDC (content-defined chunking, against FastCDC)**](content-defined-chunking/orlp-mincdc.md) | Minimum-of-window content-defined chunker: 5-9x faster than FastCDC with about the same deduplication and a bounded chunk-size distribution. | A | ✅ Holds up |

## [Integer and float compression](numeric-compression/README.md)

**The default:** zstd on raw bytes.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**pco (Pcodec numerical compression)**](numeric-compression/pcodec-pcodec.md) | Numerical-column codec that compresses 1.4x-3.5x smaller than zstd or Parquet+zstd and decompresses 1.5x-3.7x faster, at similar compression speed. | A | ✅ Holds up |
| [**shrewd (shrewd-rs, compressed read-only i64/f64 vectors with random access)**](numeric-compression/mrtankus-shrewd-rs.md) | Read-only packed i64/f64 vector with O(1) random access: up to 8x smaller than Vec<i64>, about 2x faster for lookups only when that moves the data into a faster cache level. | A | ✅ Holds up |
| [**fastpfor (pure-Rust FastPFor integer compression)**](numeric-compression/fast-pack-fastpfor-rs.md) | Pure-Rust FastPFor that encodes in 1.26x to 1.54x fewer cycles than the C++ original and decodes in 1.06x to 1.53x fewer, with compatible output. | C | ✅ Holds up |
| [**fastalp (ALP float compression)**](numeric-compression/webc-site-fastalp.md) | Pure-Rust ALP float codec; its README shows ~22x zstd's decode speed and 3.8x C++ ALP's compression speed, but the ratio claim dropped from +60% to +28% since launch. | A | 🟡 Holds up in part |
| [**bitpacking (SIMD integer bit-packing)**](numeric-compression/quickwit-oss-bitpacking.md) | Rust port of Lemire's simdcomp: SIMD bit-packing of u32 blocks, 3x-5x faster than its own scalar format in a 2018 benchmark. | C | 🟡 Holds up in part |
| [**alp (Adaptive Lossless floating-Point compression in Rust)**](numeric-compression/spiraldb-alp.md) | Pure-Rust ALP and ALP-RD floating-point encoders used by Vortex; said to compress 20-50% faster than the C++ original, with no data shown. | D | 🟡 Holds up in part |
