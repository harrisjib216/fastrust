# oxipng (lossless PNG optimizer)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Images](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust (libdeflate, a C library, for compression through libdeflater)` · `MIT` · 🟢 active

> Multithreaded lossless PNG optimizer; an independent run found it 1.2x-8.4x faster than optipng at default settings on 14 images, with smaller files on 12.

| | |
|---|---|
| **Beats** | optipng 0.7.8, the single-threaded C optimizer oxipng began as a rewrite of, at its default level and at -o 7 |
| **Claimed result** | Wall-clock time, oxipng 9.1.5 default vs optipng 0.7.8 default: spacefun.png 7.958 s vs 66.750 s, stripe.com.png 0.878 s vs 3.449 s, d3js.org.png 0.764 s vs 2.638 s, powertoys.png 0.266 s vs 0.960 s, drought-map.png 1.623 s vs 2.555 s, html5-logo.png 0.052 s vs 0.064 s; 1.23x to 8.39x faster across the 14 images, geometric mean about 2.4x, with smaller output on 12 of 14 (derived from page data). User CPU time on spacefun.png 9.740 s vs 66.714 s and on d3js.org.png 933.0 ms vs 2.633 s. Strongest settings, oxipng --opt max vs optipng -o 7 -strip all: d3js.org.png 1.937 s vs 32.800 s, spacefun.png 11.882 s vs 645.563 s (user 98.023 s). The project's own 2023 run of oxipng 9.0.0 against OptiPNG 0.7.7 on one test image: 59.6 ms vs 132.4 ms (2.22x) at defaults and 88.7 ms vs 444.9 ms (5.01x) at level 4 |
| **Workload** | 14 PNG images from 8.5 KB to 5.3 MB (screenshots, logos, a map, a chart, a 4096 x 4096 image with 16.7 million colors and a 3840 x 2160 wallpaper), each optimized to a new file with optipng and oxipng at default and maximum settings (plus FileOptimizer and cwebp); hyperfine mean of 5 runs per command |
| **Metric** | time (wall clock, with user CPU time in the data file) and output size |
| **Hardware** | AMD Ryzen 7 5700G (8 cores, 16 threads), 64 GB DDR4-3600, Samsung 970 EVO Plus NVMe SSD |
| **OS** | Debian 13 (Trixie), kernel 6.12.38 |
| **Toolchain** | oxipng 9.1.5 installed from crates.io with cargo (rustc version not stated); optipng 0.7.8 from Debian 13 |
| **Measured** | 2025-09 |
| **Last commit** | 2026-12-05 |
| **Platforms** | Linux, macOS and Windows binaries, a Docker image, and a library crate |
| **Install** | cargo install oxipng (or a distribution package or release binary); as a library, cargo add oxipng with default-features = false and the parallel feature |
| **Links** | [repository](https://github.com/oxipng/oxipng) · [documentation](https://docs.rs/oxipng) · [benchmark](https://op111.net/posts/2025/09/png-compression-oxipng-optipng-fileoptimizer-cwebp/) |

## Verdict

In an independent September 2025 hyperfine run on 14 PNGs, oxipng 9.1.5 at its default level finished 1.23x to 8.39x sooner than optipng 0.7.8 at its default (geometric mean about 2.4x) and wrote a smaller file on 12 of them; even its user CPU time was lower than optipng's on every image, so the gain is not only from extra threads (derived from page data). At the strongest settings oxipng --opt max beat optipng -o 7 -strip all by 3.25x to 54x in wall-clock time and gave the smaller file on all 14 images (derived from page data), though there it spends many more CPU seconds across cores.

**Why tier B:** Independent of the oxipng authors (the README links it 'with permission by the author'); the hyperfine data file gives every command, mean and user time, and the post states the CPU, OS and tool versions and links the test images. The rustc version oxipng was built with is not given.

## Use it when

- Optimizing PNG assets in a build or CI step, or in batches of many files
- Replacing optipng in an image pipeline: default settings were both faster and smaller on 12 of 14 images
- You want maximum lossless PNG compression in seconds rather than minutes (--opt max), on a multicore machine

## Skip it when

- You need byte-identical output to an existing optipng pipeline or its exact command-line options: oxipng is not a drop-in replacement
- CPU time rather than wall-clock time is what you pay for at the highest levels: --opt max used 98 s of user time on spacefun.png to finish in 11.9 s
- You can change format: lossless WebP (cwebp -z 9) was smaller than every PNG result on all 14 images in the same test

## How it is fast

optipng tries combinations of zlib settings and PNG filters one after another on a single thread. oxipng's default level 2 evaluates four filter strategies with a quick libdeflate pass (--fast), then runs one full compression of the best candidate, and evaluates candidates and files in parallel with rayon. libdeflate is a faster deflate implementation than zlib, and its higher levels (up to 12) compress tighter, which is also why the output is usually smaller.

## What it costs

- Uses all logical CPUs by default; --threads limits it
- Links libdeflate, a C library, unless built with a different deflater
- Zopfli mode (-Z) is much slower: minutes per large image for about 1% smaller output

## Problems with the evidence

- One person's run on one machine with 14 images; oxipng is now at 10.2.1 and its changelog lists further filtering and preset changes since 9.1.5
- optipng lost on size at default settings on html5-logo.png and pschmidt.png, where oxipng's speed came with a slightly larger file
- The project's own hyperfine numbers (2.22x and 5.01x) were measured on a single test image and were removed from the README in February 2026 in favour of the independent benchmark

## Evidence

<details>
<summary>26 quotes from the sources, checked 2026-12-08</summary>

> I ran a few tests recently and saw that oxipng is indeed very fast. That was not a surprise. What surprised me was that, in most cases, oxipng also compressed much better than optipng.
>
> — [op111.net/posts/2025/09/png-compression-oxipng-optipng-fileoptimize…](https://op111.net/posts/2025/09/png-compression-oxipng-optipng-fileoptimizer-cwebp/)

> optipng default 66.750s 4,389,224 17.27% optipng -o 7 -strip all 645.563s 3,586,346 32.41% oxipng default 7.958s 3,267,873 38.41% oxipng --opt max 11.882s 3,270,858 38.35%
>
> — [op111.net/posts/2025/09/png-compression-oxipng-optipng-fileoptimize…](https://op111.net/posts/2025/09/png-compression-oxipng-optipng-fileoptimizer-cwebp/)

> optipng default 3.449s 387,752 3.35% optipng -o 7 -strip all 44.269s 374,414 6.67% oxipng default 0.878s 337,233 15.94%
>
> — [op111.net/posts/2025/09/png-compression-oxipng-optipng-fileoptimize…](https://op111.net/posts/2025/09/png-compression-oxipng-optipng-fileoptimizer-cwebp/)

> optipng default 2.638s 1,113,706 25.42% optipng -o 7 -strip all 32.800s 1,112,055 25.53% oxipng default 0.764s 1,058,046 29.14% oxipng --opt max 1.937s 1,046,446 29.92%
>
> — [op111.net/posts/2025/09/png-compression-oxipng-optipng-fileoptimize…](https://op111.net/posts/2025/09/png-compression-oxipng-optipng-fileoptimizer-cwebp/)

> optipng default 0.960s 230,325 5.85% optipng -o 7 -strip all 11.832s 229,640 6.13% oxipng default 0.266s 201,533 17.62%
>
> — [op111.net/posts/2025/09/png-compression-oxipng-optipng-fileoptimize…](https://op111.net/posts/2025/09/png-compression-oxipng-optipng-fileoptimizer-cwebp/)

> optipng default 2.555s 646,102 33.86% optipng -o 7 -strip all 24.281s 646,081 33.87% oxipng default 1.623s 601,965 38.38%
>
> — [op111.net/posts/2025/09/png-compression-oxipng-optipng-fileoptimize…](https://op111.net/posts/2025/09/png-compression-oxipng-optipng-fileoptimizer-cwebp/)

> optipng default 0.064s 4,780 44.17% optipng -o 7 -strip all 0.621s 4,743 44.60% oxipng default 0.052s 5,147 39.89%
>
> — [op111.net/posts/2025/09/png-compression-oxipng-optipng-fileoptimize…](https://op111.net/posts/2025/09/png-compression-oxipng-optipng-fileoptimizer-cwebp/)

> optipng default beats oxipng default.
>
> — [op111.net/posts/2025/09/png-compression-oxipng-optipng-fileoptimize…](https://op111.net/posts/2025/09/png-compression-oxipng-optipng-fileoptimizer-cwebp/)

> AMD Ryzen 7 5700G (8 cores, 16 threads) 64 GB RAM (2×32 GB DDR4-3600, dual-channel) Samsung 970 EVO Plus NVMe SSD
>
> — [op111.net/posts/2025/09/png-compression-oxipng-optipng-fileoptimize…](https://op111.net/posts/2025/09/png-compression-oxipng-optipng-fileoptimizer-cwebp/)

> Debian 13 (Trixie), kernel 6.12.38
>
> — [op111.net/posts/2025/09/png-compression-oxipng-optipng-fileoptimize…](https://op111.net/posts/2025/09/png-compression-oxipng-optipng-fileoptimizer-cwebp/)

> optipng 0.7.8 (version in Debian 13) oxipng 9.1.5 (installed from crates.io with cargo)
>
> — [op111.net/posts/2025/09/png-compression-oxipng-optipng-fileoptimize…](https://op111.net/posts/2025/09/png-compression-oxipng-optipng-fileoptimizer-cwebp/)

> rm -f spacefun--opti078-default.png && optipng --out spacefun--opti078-default.png spacefun.png   Time (mean ± σ):     66.750 s ±  0.027 s    [User: 66.714 s, System: 0.025 s]   Range (min … max):   66.728 s … 66.789 s    5 runs
>
> — [op111.net/files/2025/09/op111-20250911-oxipng-hyperfine-data.txt](https://op111.net/files/2025/09/op111-20250911-oxipng-hyperfine-data.txt)

> rm -f spacefun--oxi915-default.png && oxipng --out spacefun--oxi915-default.png spacefun.png   Time (mean ± σ):      7.958 s ±  0.010 s    [User: 9.740 s, System: 0.046 s]
>
> — [op111.net/files/2025/09/op111-20250911-oxipng-hyperfine-data.txt](https://op111.net/files/2025/09/op111-20250911-oxipng-hyperfine-data.txt)

> rm -f spacefun--oxi915-opt-max.png && oxipng -o max --out spacefun--oxi915-opt-max.png spacefun.png   Time (mean ± σ):     11.882 s ±  0.787 s    [User: 98.023 s, System: 0.085 s]
>
> — [op111.net/files/2025/09/op111-20250911-oxipng-hyperfine-data.txt](https://op111.net/files/2025/09/op111-20250911-oxipng-hyperfine-data.txt)

> rm -f d3js.org--opti078-default.png && optipng --out d3js.org--opti078-default.png d3js.org.png   Time (mean ± σ):      2.638 s ±  0.001 s    [User: 2.633 s, System: 0.004 s]
>
> — [op111.net/files/2025/09/op111-20250911-oxipng-hyperfine-data.txt](https://op111.net/files/2025/09/op111-20250911-oxipng-hyperfine-data.txt)

> rm -f d3js.org--oxi915-default.png && oxipng --out d3js.org--oxi915-default.png d3js.org.png   Time (mean ± σ):     764.2 ms ±   3.0 ms    [User: 933.0 ms, System: 14.8 ms]
>
> — [op111.net/files/2025/09/op111-20250911-oxipng-hyperfine-data.txt](https://op111.net/files/2025/09/op111-20250911-oxipng-hyperfine-data.txt)

> An independent benchmark is linked here with permission by the author:
>
> — [github.com/oxipng/oxipng/blob/9b86a856f6ad8c8c5b43dfe98435c359a3a86…](https://github.com/oxipng/oxipng/blob/9b86a856f6ad8c8c5b43dfe98435c359a3a86d9c/README.md)

> Tested Oxipng 9.0.0 (commit `c16519b38b0519988db625913be919d4f0e42f5d`, compiled on `rustc 1.74.0-nightly (7b4d9e155 2023-09-28)`) against OptiPNG version 0.7.7, as packaged by Debian unstable, on a Linux 6.5.0-2-amd64 kernel, Intel Core i7-12700 CPU
>
> — [github.com/oxipng/oxipng/blob/015d31e6a129a7cd533595217aab0003b44c8…](https://github.com/oxipng/oxipng/blob/015d31e6a129a7cd533595217aab0003b44c8e10/README.md)

> Benchmark 1: ./target/release/oxipng -P ./tests/files/rgb_16_should_be_grayscale_8.png   Time (mean ± σ):      59.6 ms ±   7.7 ms    [User: 77.4 ms, System: 3.6 ms]
>
> — [github.com/oxipng/oxipng/blob/015d31e6a129a7cd533595217aab0003b44c8…](https://github.com/oxipng/oxipng/blob/015d31e6a129a7cd533595217aab0003b44c8e10/README.md)

> Benchmark 2: optipng -simulate ./tests/files/rgb_16_should_be_grayscale_8.png   Time (mean ± σ):     132.4 ms ±   0.8 ms    [User: 132.5 ms, System: 0.6 ms]
>
> — [github.com/oxipng/oxipng/blob/015d31e6a129a7cd533595217aab0003b44c8…](https://github.com/oxipng/oxipng/blob/015d31e6a129a7cd533595217aab0003b44c8e10/README.md)

> 2.22 ± 0.29 times faster than optipng -simulate ./tests/files/rgb_16_should_be_grayscale_8.png
>
> — [github.com/oxipng/oxipng/blob/015d31e6a129a7cd533595217aab0003b44c8…](https://github.com/oxipng/oxipng/blob/015d31e6a129a7cd533595217aab0003b44c8e10/README.md)

> Benchmark 1: ./target/release/oxipng -o4 -P ./tests/files/rgb_16_should_be_grayscale_8.png   Time (mean ± σ):      88.7 ms ±   4.3 ms    [User: 270.3 ms, System: 11.0 ms]
>
> — [github.com/oxipng/oxipng/blob/015d31e6a129a7cd533595217aab0003b44c8…](https://github.com/oxipng/oxipng/blob/015d31e6a129a7cd533595217aab0003b44c8e10/README.md)

> Benchmark 2: optipng -o 4 -simulate ./tests/files/rgb_16_should_be_grayscale_8.png   Time (mean ± σ):     444.9 ms ±   0.3 ms    [User: 444.8 ms, System: 0.7 ms]
>
> — [github.com/oxipng/oxipng/blob/015d31e6a129a7cd533595217aab0003b44c8…](https://github.com/oxipng/oxipng/blob/015d31e6a129a7cd533595217aab0003b44c8e10/README.md)

> 5.01 ± 0.25 times faster than optipng -o 4 -simulate ./tests/files/rgb_16_should_be_grayscale_8.png
>
> — [github.com/oxipng/oxipng/blob/015d31e6a129a7cd533595217aab0003b44c8…](https://github.com/oxipng/oxipng/blob/015d31e6a129a7cd533595217aab0003b44c8e10/README.md)

> 2   => --zc 11 -f 0,1,6,7     --fast
>
> — [github.com/oxipng/oxipng/blob/9b86a856f6ad8c8c5b43dfe98435c359a3a86…](https://github.com/oxipng/oxipng/blob/9b86a856f6ad8c8c5b43dfe98435c359a3a86d9c/MANUAL.txt)

> Oxipng uses multithreading to evaluate multiple           optimizations on the same file in parallel as well as process multiple files in parallel.
>
> — [github.com/oxipng/oxipng/blob/9b86a856f6ad8c8c5b43dfe98435c359a3a86…](https://github.com/oxipng/oxipng/blob/9b86a856f6ad8c8c5b43dfe98435c359a3a86d9c/MANUAL.txt)

</details>
