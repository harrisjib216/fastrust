# Deflate, zlib and gzip

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md)</sub>

**The default:** flate2 with its default miniz_oxide backend.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**@r1ck404/fast-pako (pako's zlib ported to Rust/WebAssembly, against pako)**](r1ck404-fast-packages-fast-pako.md) | pako's zlib ported to Rust/WebAssembly with byte-identical output; ungzip 5-6x, inflate 4x and level-1 deflate 3x faster than pako, default-level deflate about 2x. | A | ✅ Holds up |
| [**gzp (parallel gzip compression)**](sstadick-gzp.md) | Parallel gzip, zlib, deflate and Snappy writer built on flate2; about 15x faster gzip compression on 16 threads than on one, with standard gzip output. | A | ✅ Holds up |
| [**rflate (@deandret/rflate: fflate's API on zlib-rs compiled to WebAssembly)**](deandret-rflate.md) | fflate's exact API over zlib-rs in wasm: about 3x faster compression and 5-10x faster decompression than fflate, at six times the bundle size. | A | ✅ Holds up |
| [**sirocco (pure-Rust DEFLATE, zlib and gzip)**](srijs-sirocco.md) | Pure-Rust port of libdeflate's design with zlib's levels and streaming: 2.3x to 6.4x zlib's compression speed at the same ratio, and 15% to 82% faster inflate than zlib-rs. | A | ✅ Holds up |
| [**zlib-rs (flate2 zlib-rs backend)**](trifectatechfoundation-zlib-rs.md) | Rust port of zlib-ng as a flate2 backend; inflates about 1.3x and deflates 1.9x to 2.6x faster than flate2's default miniz_oxide. | A | ✅ Holds up |
| [**compression-rspack-plugin (Rust parallel gzip/brotli asset compression for Rspack, against compression-webpack-plugin)**](ramon-villain-compression-rspack-plugin.md) | A drop-in Rust replacement for compression-webpack-plugin in Rspack: 3x faster compression phase and 2.2x faster build on a 1,400-asset production app. | C | ✅ Holds up |
| [**deflate-turbo (safe-Rust DEFLATE/zlib/gzip with libdeflate's algorithms)**](tee-git-com-hacer-bark-deflate-turbo.md) | Safe-Rust port of libdeflate's algorithms: 2.6x miniz_oxide's compression speed at level 6 and 1.7x its decoding. | C | ✅ Holds up |
| [**fastgzip (one-pass gzip for streams of small, similar payloads)**](aryehlev-fastgzip.md) | gzip for streams of small similar payloads at about 30% of libdeflate level 1's time, for 1-3% larger output. | C | ✅ Holds up |
| [**fdeflate (safe-Rust inflate, PNG-tuned)**](image-rs-fdeflate.md) | Safe-Rust deflate decoder from image-rs; inflated 1.5x to 1.6x faster than miniz_oxide in a flate2 prototype. | A | 🟡 Holds up in part |
| [**noflate (no_std sans-io DEFLATE/zlib/gzip)**](sile-noflate.md) | Dependency-free, no_std, safe-Rust DEFLATE/zlib/gzip codec; decodes 1.9x to 2.5x faster than flate2 (miniz_oxide), but encodes slower than flate2 on newer CPUs and on small inputs. | A | 🟡 Holds up in part |
| [**zlib-ng via flate2 (libz-ng-sys backend)**](rust-lang-libz-sys-zlib-ng.md) | flate2's zlib-ng C backend: level-6 deflate 2.1x to 2.7x faster than miniz_oxide; inflate gains are small to none. | A | 🟡 Holds up in part |
| [**@medicomind/rolldown-compression (Rust gzip/brotli/zstd asset compression for Rolldown and Vite, against node:zlib)**](medico-mind-rolldown-compression.md) | A Rust build-time compression plugin for Rolldown and Vite: 1.4x to 3.2x faster than node:zlib on a synthetic dist, and 5.4x on one real build, mostly by using every core. | C | 🟡 Holds up in part |
| [**isal-rs (Intel ISA-L gzip bindings, against flate2)**](milesgranger-isal-rs.md) | Rust bindings to Intel ISA-L's igzip; committed benchmarks show 1.2-2.8x over zlib-ng flate2, not the README's 5-10x over default flate2. | C | 🟡 Holds up in part |
| [**libdeflater (libdeflate bindings)**](libdeflater-libdeflater.md) | Bindings to libdeflate for whole-buffer gzip/zlib; 2019 README shows 2-3x over flate2's old C miniz default. | C | 🟡 Holds up in part |
| [**wasm-fast-compress (@addmaple/gzip, lz4 and brotli in Rust/WebAssembly, against pako, lz4js and brotli)**](addmaple-wasm-fast-compress.md) | Rust/WebAssembly gzip, LZ4 and Brotli for the browser: gzip 3.1-5.0x faster than pako and LZ4 2.9x faster than lz4js on 1.28 MB of JSON; its 90x Brotli claim doesn't add up. | C | 🟡 Holds up in part |
| [**zenflate (pure-Rust libdeflate port)**](imazen-zenflate.md) | Safe pure-Rust libdeflate port: 2x faster than miniz_oxide at level 6 and faster on decode, but flate2 on zlib-rs still decodes Silesia files faster. | C | 🟡 Holds up in part |
| [**zopfli-rs (bindings to Google's C zopfli)**](dfrankland-zopfli-rs.md) | 2018 bindings to Google's C zopfli; 1.04x to 2.06x faster than the then-current pure-Rust zopfli 0.3.7 on random bytes, a gap that shrinks with input size and has not been remeasured. | C | 🟡 Holds up in part |
| [**zune-inflate (DEFLATE/zlib/gzip decoder)**](etemesi254-zune-image-zune-inflate.md) | Pure-Rust whole-buffer inflate modelled on libdeflate: about 1.85x faster than flate2/miniz_oxide on zlib data, level on gzip, and 1.5x to 2.5x slower than libdeflate. | C | 🟡 Holds up in part |
| [**gzippy (parallel gzip, against pigz and GNU gzip)**](jackdanger-gzippy.md) | Rust gzip/pigz drop-in billed as 'the fastest parallel gzip' whose only published pigz comparison has it 5.5% slower at -9 on 4 threads. | C | ❌ Doesn't hold up |
| [**libflate (pure-Rust DEFLATE, zlib and gzip)**](sile-libflate.md) | A pure-Rust DEFLATE/zlib/gzip implementation whose own benchmark has it decoding 1.41x slower than flate2 and encoding faster only by compressing less; not a speed upgrade. | C | ❌ Doesn't hold up |
