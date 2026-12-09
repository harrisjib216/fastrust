# jxl-rs (JPEG XL decoder in Chrome and Firefox)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Images](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `BSD-3-Clause` · 🟢 active

> The pure-Rust JPEG XL decoder shipping in Chrome and Firefox; claims parity with C++ libjxl, and the one third-party run on a 100 MP lossless image is consistent with that.

| | |
|---|---|
| **Beats** | libjxl, the C++ JPEG XL reference decoder (djxl), which Chromium used for its flag-gated JPEG XL support until removing it in 2023, and which Safari uses |
| **Claimed result** | Single core, one 100 MP lossless image: jxl_cli --speedtest 20.632 s vs dwebp 667.0 ms, dwebp 30.93 times faster; corrected for two decodes per --speedtest run, a 15x slowdown vs lossless WebP (20x re-measured on a laptop without AVX-512). libjxl's djxl is 20x slower than WebP in the same measurement, so jxl-rs is roughly 1.3x faster than djxl on that image (derived from page data). Firefox: "slightly ahead of Safari (using C++ libjxl)" on a five-format benchmark, no figures |
| **Workload** | Decoding a lossless JPEG XL (cjxl -d 0) of a roughly 100-megapixel image (Wikimedia's 55 Cancri e PNG) pinned to one core with taskset, timed with hyperfine over 10 runs, against the same image as lossless WebP decoded with dwebp. Firefox's benchmark decoded the same pictures at a range of sizes in five formats. |
| **Metric** | decode time (s) |
| **OS** | Linux (taskset) |
| **Toolchain** | jxl-rs at commit 775837f57dfe4294d89c1c6317dd91a1ed8d3cfa, cargo build --release; rustc version and libjxl version not stated |
| **Measured** | 2026-08 |
| **Last commit** | 2026-12-05 |
| **Platforms** | Any Rust target (Rust 1.89+); SIMD paths with runtime detection, including AVX-512 |
| **Install** | cargo add jxl |
| **Links** | [repository](https://github.com/libjxl/jxl-rs) · [documentation](https://docs.rs/jxl) · [benchmark](https://www.mail-archive.com/blink-dev@chromium.org/msg17289.html) |

## Verdict

The README says jxl-rs closely matches and sometimes beats libjxl, but no published benchmark shows timings for both. The closest is a skeptic's single-threaded run on one 100-megapixel lossless image in the Blink intent-to-ship thread. Corrected for jxl_cli running two decodes, jxl-rs was about 15x slower than dwebp, while djxl was 20x slower, which puts jxl-rs roughly level with or ahead of libjxl. Firefox's engineer reports being slightly ahead of Safari's libjxl but gives no numbers, and says small images lag further behind Firefox's other decoders.

**Why tier D:** The one timed comparison is independent of the authors but gives libjxl only as a ratio ('20x slower than WebP'), on one image, with no hardware stated. Mozilla's comparison with Safari is a sentence with no figures.

## Use it when

- You need to decode JPEG XL in Rust or in a browser-like setting and want memory safety without giving up libjxl-class speed on large images.
- You need progressive or animated JPEG XL decoding through the image crate integration.

## Skip it when

- Decode speed matters more than file size for lossless images: in the same test, lossless JPEG XL decoded 15x to 20x slower than lossless WebP, whichever JXL decoder was used.
- Your pages carry many small JPEG XL images: Firefox's engineer reports a bigger gap to other formats on small images.

## How it is fast

Mostly safe Rust with reviewed unsafe SIMD kernels for the transforms, multithreaded decoding since 0.6.0, and decoding organized for progressive and incremental rendering with lower memory use than libjxl.

## What it costs

- Lossless JPEG XL decodes far more slowly than lossless WebP for about 10% smaller files in the tester's run; encoding with --faster_decoding 1 roughly doubles decode speed.
- Uses unsafe code for SIMD, gated by review rather than avoided.

## Problems with the evidence

- No source gives side-by-side libjxl timings; the djxl figure is a one-line ratio, and whether djxl's run also included output writing or more than one decode is not stated.
- One image, one lossless mode, single-threaded; lossy VarDCT images, the common case on the web, were not compared with libjxl.
- The 30.93x headline counts two decodes, as the jxl-rs maintainers pointed out and the tester confirmed; the corrected figure is about 15x.
- Firefox's 'slightly ahead of Safari' compares whole browsers on one machine with multithreaded decoding patches that had not landed yet.

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-08</summary>

> The performance of `jxl-rs` closely matches (and sometimes exceeds) the C++ reference implementation, while having improved support for progressive rendering and lower memory requirements.
>
> — [github.com/libjxl/jxl-rs/blob/7fae9ff879066c56637c8b82e0686a5886381…](https://github.com/libjxl/jxl-rs/blob/7fae9ff879066c56637c8b82e0686a5886381907/README.md)

> It is the JPEG XL decoder implementation used in **Google Chrome / Chromium** and **Mozilla Firefox**.
>
> — [github.com/libjxl/jxl-rs/blob/7fae9ff879066c56637c8b82e0686a5886381…](https://github.com/libjxl/jxl-rs/blob/7fae9ff879066c56637c8b82e0686a5886381907/README.md)

> jxl-rs from git https://github.com/libjxl/jxl-rs on commit > 775837f57dfe4294d89c1c6317dd91a1ed8d3cfa compiled with 'cargo build > --release'
>
> — [mail-archive.com/blink-dev@chromium.org/msg17289.html](https://www.mail-archive.com/blink-dev@chromium.org/msg17289.html)

> Both decoders running in single-threaded mode to measure total CPU time > taken with 'taskset -c 0'.
>
> — [mail-archive.com/blink-dev@chromium.org/msg17289.html](https://www.mail-archive.com/blink-dev@chromium.org/msg17289.html)

> Time (mean ± σ): 20.632 s ± 0.061 s
>
> — [mail-archive.com/blink-dev@chromium.org/msg17289.html](https://www.mail-archive.com/blink-dev@chromium.org/msg17289.html)

> Time (mean ± σ): 667.0 ms ± 2.2 ms
>
> — [mail-archive.com/blink-dev@chromium.org/msg17289.html](https://www.mail-archive.com/blink-dev@chromium.org/msg17289.html)

> 30.93 ± 0.14 times faster than taskset -c 0 target/release/jxl_cli > --speedtest 55_Cancri_e_Final_1_30.jxl > > For reference, libjxl's djxl tool is 20x slower than WebP in the same > measurement.
>
> — [mail-archive.com/blink-dev@chromium.org/msg17289.html](https://www.mail-archive.com/blink-dev@chromium.org/msg17289.html)

> first of all, jxl_cli's --speedtest option will run two decodes by default.
>
> — [mail-archive.com/blink-dev@chromium.org/msg17289.html](https://www.mail-archive.com/blink-dev@chromium.org/msg17289.html)

> setting --faster_decoding 1 does not change the compressed size significantly, but doubles decoding speed. Also, note that the linked image is almost 100 megapixels
>
> — [mail-archive.com/blink-dev@chromium.org/msg17289.html](https://www.mail-archive.com/blink-dev@chromium.org/msg17289.html)

> In my > measurements it is *30x* slower to decode than lossless WebP, in exchange > for a 10% reduction in file size.
>
> — [mail-archive.com/blink-dev@chromium.org/msg17289.html](https://www.mail-archive.com/blink-dev@chromium.org/msg17289.html)

> I have verified it and this does seem to be the case. So make it a *15x* slowdown vs lossless WebP.
>
> — [mail-archive.com/blink-dev@chromium.org/msg17291.html](https://www.mail-archive.com/blink-dev@chromium.org/msg17291.html)

> I'm seeing a 20x slowdown in practice. Not sure why it's higher than the theory - the lack of AVX-512 on this machine is to blame.
>
> — [mail-archive.com/blink-dev@chromium.org/msg17291.html](https://www.mail-archive.com/blink-dev@chromium.org/msg17291.html)

> Including those patches, I ran a five-format decode benchmark over the same pictures at a range of sizes: we were slightly ahead of Safari (using C++ libjxl) on my machine. Compared to our other image format decoders, JXL is close on large images, but shows a bigger gap on small ones.
>
> — [groups.google.com/a/mozilla.org/g/dev-platform/c/3YMV4MS34KA](https://groups.google.com/a/mozilla.org/g/dev-platform/c/3YMV4MS34KA)

> jxl-rs 0.6.0 was released with multithreaded decoding support, and our patches to hook up and enable multithreaded decoding are expected to land soon.
>
> — [groups.google.com/a/mozilla.org/g/dev-platform/c/3YMV4MS34KA](https://groups.google.com/a/mozilla.org/g/dev-platform/c/3YMV4MS34KA)

> rust-version = "1.89.0"
>
> — [github.com/libjxl/jxl-rs/blob/7fae9ff879066c56637c8b82e0686a5886381…](https://github.com/libjxl/jxl-rs/blob/7fae9ff879066c56637c8b82e0686a5886381907/Cargo.toml)

</details>
