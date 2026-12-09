# Images

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md)</sub>

**The default:** The image crate.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**fast_image_resize (SIMD image resizing)**](cykooz-fast-image-resize.md) | SIMD image resizer that downsizes 5-27x faster than the image crate's resize, depending on filter, pixel format and CPU. | A | ✅ Holds up |
| [**oxipng (lossless PNG optimizer)**](oxipng-oxipng.md) | Multithreaded lossless PNG optimizer; an independent run found it 1.2x-8.4x faster than optipng at default settings on 14 images, with smaller files on 12. | B | ✅ Holds up |
| [**png (image-rs PNG decoder, 0.18)**](image-rs-image-png.md) | The image crate's safe-Rust PNG codec; decodes about 1.9x faster than libpng and 1.4x-1.9x faster than spng across the 2848-image QOI corpus. | B | ✅ Holds up |
| [**fast-thumbhash (ThumbHash image placeholder encoder and decoder)**](vectorprivacy-fast-thumbhash.md) | Rewrite of the thumbhash crate's ThumbHash encoder and decoder; the author measured both about 12x faster on a 100x75 image, with perceptually identical but not bit-identical hashes. | C | ✅ Holds up |
| [**image 0.25: JPEG decoding switched to zune-jpeg**](image-rs-image-zune-jpeg-decoder.md) | Since 0.25.0 the image crate decodes JPEG with zune-jpeg instead of jpeg-decoder; upgrading gets the 1.5-2x faster decoder for free. | C | ✅ Holds up |
| [**libblur (SIMD Gaussian, stack and box blurs)**](awxkee-libblur.md) | Pure-Rust SIMD blur library whose Gaussian blur ran 2.1x to 4.2x faster than OpenCV's (up to 8.8x in fixed point) and stack blur 1.6x to 2.0x faster, in its author's unnamed-hardware tests. | C | ✅ Holds up |
| [**quantette (Wu and k-means colour quantization)**](ianmanske-quantette.md) | Image colour quantizer whose k-means mode matched imagequant's accuracy at 3.3x to 10.8x its speed without dithering (1.1x to 4.6x with), on its author's unnamed machine. | C | ✅ Holds up |
| [**yuv (yuvutils-rs, YUV and RGB conversion)**](awxkee-yuvutils-rs.md) | Pure-Rust YUV/RGB conversion that matches or beats libyuv: 1.2x-2.4x faster on Apple M3 and roughly at parity (0.88x-1.9x) on AVX2/AVX-512 Linux, without a C build. | C | ✅ Holds up |
| [**blazediff (Rust image diff, core-native binary)**](teimurjan-blazediff.md) | SIMD Rust image differ; 5.1x to 5.9x faster than odiff on differing 4K images, but about 1.5x to 2x on identical or small images. | A | 🟡 Holds up in part |
| [**libjpeg-turbo-rs**](developer0hye-libjpeg-turbo-rs.md) | Pure-Rust port of libjpeg-turbo; decodes up to 23% faster than C at most x86-64 sizes and beats zune-jpeg in 31 of 34 cases, but portable encoding trails C by 0%-8%. | A | 🟡 Holds up in part |
| [**resize (image resampling)**](pistondevelopers-resize.md) | Simple pure-Rust resampler that is 1.3x-2.3x faster than the image crate's resize, but 4x-10x slower than fast_image_resize. | A | 🟡 Holds up in part |
| [**mozjpeg (MozJPEG/libjpeg-turbo bindings, decoding)**](imageoptim-mozjpeg-rust.md) | Rust bindings to MozJPEG's libjpeg-turbo decoder; 1.1-1.3x faster than the image crate's zune-jpeg on baseline JPEGs, about even on progressive ones. | B | 🟡 Holds up in part |
| [**webp (libwebp bindings, decoding)**](jaredforth-webp.md) | Rust bindings to Google's libwebp; decodes lossy WebP faster than the image crate's pure-Rust decoder, by up to 1.4x or by 2.5-3x depending on who measured. | B | 🟡 Holds up in part |
| [**zune-png (PNG decoder)**](etemesi254-zune-image-zune-png.md) | Pure-Rust PNG/APNG decoder; faster than the png crate on 8-bit interlaced images, but png 0.18 is faster on average across a 2,848-image corpus. | B | 🟡 Holds up in part |
| [**heic-rs (pure-Rust HEIC decoder)**](tbraun96-heic-rs.md) | Permissively licensed, unsafe-free HEIC decoder; 1.07x to 4.28x faster than the AGPL heic crate on four synthetic images, mostly from decoding grid tiles in parallel. | C | 🟡 Holds up in part |
| [**moxcms (ICC color management)**](awxkee-moxcms.md) | Pure-Rust ICC color management that its author measured 3x-7x faster than Little CMS, on a benchmark that mostly gives lcms2 a different destination profile and is no longer published. | C | 🟡 Holds up in part |
| [**mozjpeg-rs (safe Rust port of the mozjpeg encoder)**](imazen-mozjpeg-rs.md) | Safe Rust mozjpeg encoder with byte-identical output; 6% faster than C with trellis on one synthetic image, 4.6x slower without it. | C | 🟡 Holds up in part |
| [**mtpng (multithreaded PNG encoder)**](bvibber-mtpng.md) | Parallel PNG encoder; in 2018 it beat libpng 1.5x on one x86 thread and much more with many, but lost single-threaded on 32-bit ARM and was never compared with the png crate. | C | 🟡 Holds up in part |
| [**qoi (QOI image format encoder and decoder)**](aldanor-qoi-rust.md) | Pure-Rust QOI codec; QOI encodes about 29x faster than libpng's PNG, but its decode lead shrinks against today's png crate and files are 16% larger. | C | 🟡 Holds up in part |
| [**zenwebp (pure-Rust WebP, lossy decoding)**](imazen-zenwebp.md) | AGPL-licensed pure-Rust fork of image-webp; measured about 2x faster than image-webp in February 2026 and now reports lossy decoding 10-17% faster than C libwebp. | C | 🟡 Holds up in part |
| [**jxl-rs (JPEG XL decoder in Chrome and Firefox)**](libjxl-jxl-rs.md) | The pure-Rust JPEG XL decoder shipping in Chrome and Firefox; claims parity with C++ libjxl, and the one third-party run on a 100 MP lossless image is consistent with that. | D | 🟡 Holds up in part |
| [**rav1e (AV1 encoder, used for AVIF through ravif and the image crate)**](xiph-rav1e.md) | Rust AV1 encoder billed as "the fastest"; a third-party AVIF test found it about 2.5x slower than libaom and 5x slower than SVT-AV1 at matched quality. | B | ❌ Doesn't hold up |
| [**spng (Rust bindings to libspng)**](aloucks-spng-rs.md) | Rust bindings to the C libspng decoder; its 3-5x lead over the png crate is from png 0.17, and png 0.18 now decodes faster than spng. | B | ❌ Doesn't hold up |
| [**Photon (photon-rs, Rust and WebAssembly image processing)**](silvia-odwyer-photon.md) | Rust/WebAssembly image-effects library advertised as faster than ImageMagick and PIL; its only published comparison has libvips winning on JPEG and no real PIL numbers. | C | ❌ Doesn't hold up |
| [**zune-jpeg (JPEG decoder)**](etemesi254-zune-image-zune-jpeg.md) | Pure-Rust JPEG decoder, 1.5-2x faster than jpeg-decoder per its author; it is now the image crate's default JPEG decoder. | C | ❌ Doesn't hold up |
