# Stylo (Quantum CSS, Firefox's parallel style engine)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Browser engine components](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MPL-2.0` · 🟢 active

> Servo's CSS engine, which replaced Gecko's C++ style system in Firefox 57: 3% to 27% faster page loads on Talos and 1.46x faster on StyleBench single-threaded, for 2% to 8% more memory.

| | |
|---|---|
| **Beats** | Gecko's old C++ style system, which Firefox used until Firefox 57 enabled Stylo (Talos page-load and memory suites, Nightly 57, September 2017; StyleBench with Stylo pinned to one thread, March 2018) |
| **Claimed result** | Talos, Stylo vs non-Stylo Firefox (alert of September 2017): tp6_amazon 27% better on Windows 7 32-bit opt (957.73 -> 701.92) and Windows 10 64-bit opt (779.96 -> 572.29), 23% on Windows 10 64-bit PGO (629.33 -> 483.08); tp5o 7% on Windows 10 64-bit opt (289.67 -> 269.89), 4% on osx-10-10 and 3% on Windows PGO builds; bloom_basic_singleton style microbenchmark 90% (951.17 -> 98.04). Regressions: damp 4%, tp5o Private Bytes 3%, and in the memory suite Explicit Memory 6% to 8%, Heap Unclassified 10% to 18%, Images 14% to 26%. StyleBench with STYLO_THREADS=1: Stylo total 959.36 ms and score 91.559 rpm, old style system 1402.7999 ms and 65.265 rpm, Chromium 1218.3999 ms; Stylo 1.46x faster by total time (derived from page data), but slower on Sibling combinators adding leaf elements (131.5 vs 121.65 ms) and Positional pseudo classes removing leaf elements (120.69 vs 107.76 ms). Parallel vs sequential Stylo (May 2017): myspace DOM styled in 3.5ms vs 17ms sequential, 3.4x on bloom-basic |
| **Workload** | Talos: tp5o (a page-load suite of popular sites), tp6_amazon (the Amazon home page), bloom_basic_singleton and bloom_basic (style-system microbenchmarks), damp (devtools) and AWSY memory, run on Firefox Nightly 57 builds with and without Stylo. StyleBench: WebKit's style benchmark of descendant/child and sibling combinators, positional pseudo-classes and ::before/::after, each adding and removing classes and leaf elements, with Stylo limited to one thread so the comparison excludes parallelism. |
| **Metric** | page-load time and benchmark time (Talos summaries, lower is better); StyleBench time in ms and score in runs per minute; memory in bytes |
| **OS** | Talos: Windows 7 32-bit, Windows 10 64-bit, OS X 10.10 and Linux 64-bit; StyleBench OS not stated |
| **Toolchain** | Firefox Nightly 57 opt and PGO builds on Mozilla's Talos CI; StyleBench on mozilla-central revision 190b536928f8 with STYLO_THREADS=1 and privacy.reduceTimerPrecision=false; rustc version not stated |
| **Measured** | 2017-09 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Every platform Firefox and Servo ship on; parallel traversal through rayon |
| **Install** | cargo add stylo (Servo's downstream copy; the upstream code lives in mozilla-central under servo/) |
| **Links** | [repository](https://github.com/servo/stylo) · [documentation](https://docs.rs/stylo) · [benchmark](https://bugzilla.mozilla.org/show_bug.cgi?id=1330412) |

## Verdict

Stylo did beat the C++ style system it replaced: Mozilla's Talos runs when it was switched on showed page loads 3% to 7% faster on tp5o and 22% to 27% faster on the Amazon page, and single-threaded it finished StyleBench 1.46x faster (derived). The Hacks post's "up to 18 times faster" from parallelism does not hold, though: Mozilla found gains leveled off at about 6 threads and caps the pool there. Firefox also used 2% to 8% more memory.

**Why tier C:** First-party Mozilla numbers from Bugzilla: an automated Talos alert comparing Stylo and non-Stylo builds on Mozilla's CI, and a Mozilla engineer's StyleBench runs of both style systems at one revision. Talos and StyleBench are public, but the machines and core counts are not stated on the pages, and the C++ style system has since been removed, so the comparison cannot be rerun.

## Use it when

- You are building a browser engine or HTML/CSS renderer in Rust (as Servo and Blitz do) and need full, browser-grade CSS cascade and computed values.
- Pages are large or style-heavy enough for parallel styling to pay off; the measured gains are largest on wide DOMs and style microbenchmarks.

## Skip it when

- You need a small CSS parser or a subset of the cascade: Stylo is a large engine with a mozilla-central sync process and frequent breaking releases.
- You expect speedups that keep growing with core count: Firefox caps Stylo at six threads because gains level off around there.

## How it is fast

Style computation runs as a parallel tree traversal on a rayon work-stealing pool, which Rust's thread-safety checks made practical after two failed attempts in C++. Computed styles are grouped into reference-counted style structs shared between elements, a style-sharing cache lets siblings with matching selectors reuse results, and a bloom filter of ancestors skips most descendant-selector checks.

## What it costs

- Higher memory use: Talos showed 2% to 3% more tp5o process memory and AWSY 6% to 8% more explicit memory, with larger rises in some sub-measurements.
- Uses extra threads: up to six style worker threads per content process.
- Some DOM mutations (adding and removing leaf elements) were slower than in the C++ style system on StyleBench.

## Problems with the evidence

- All numbers come from 2017-2018 Firefox Nightly builds; the C++ style system was removed from Firefox afterwards, so no current comparison exists.
- The Talos alert compares whole Firefox builds with and without Stylo, so page-load changes include everything else that changes with the style system; Talos machines' core counts differ by platform and are not stated in the alert.
- The StyleBench numbers are single runs per engine posted in a bug, with no variance given; a reviewer noted that the Async subtests include a refresh-driver tick that can add noise.
- Early on Stylo was slower than Gecko on Talos tp5 (bug 1331578), and parallel styling helped little on some pages: before a May 2017 rewrite of the traversal, parallelism was close to nil on narrow DOMs.
- The Hacks post's '2 or 4 or even 18 times faster' describes ideal parallel scaling, not a measurement.
- The servo/stylo crate is Servo's downstream copy; Firefox builds the upstream copy in mozilla-central, which can differ.

## Evidence

<details>
<summary>26 quotes from the sources, checked 2026-12-08</summary>

> here is the difference between stylo and non-stylo firefox according to talos: == Change summary for alert #9238 (as of September 05 2017 20:06 UTC) == Regressions: 4% damp summary windows7-32 opt e10s 275.34 -> 286.46 3% tp5o Private Bytes linux64 pgo e10s 991,235,072.54 -> 1,021,448,764.77
>
> — [bugzilla.mozilla.org/show_bug.cgi?id=1330412](https://bugzilla.mozilla.org/show_bug.cgi?id=1330412)

> Improvements: 90% bloom_basic_singleton summary windows7-32 opt e10s 951.17 -> 98.04
>
> — [bugzilla.mozilla.org/show_bug.cgi?id=1330412](https://bugzilla.mozilla.org/show_bug.cgi?id=1330412)

> 27% tp6_amazon summary windows7-32 opt e10s 957.73 -> 701.92 27% tp6_amazon summary windows10-64 opt e10s 779.96 -> 572.29 23% tp6_amazon summary windows10-64 pgo e10s 629.33 -> 483.08 22% tp6_amazon summary windows7-32 pgo e10s 677.25 -> 530.21
>
> — [bugzilla.mozilla.org/show_bug.cgi?id=1330412](https://bugzilla.mozilla.org/show_bug.cgi?id=1330412)

> 7% tp5o summary windows10-64 opt e10s 289.67 -> 269.89
>
> — [bugzilla.mozilla.org/show_bug.cgi?id=1330412](https://bugzilla.mozilla.org/show_bug.cgi?id=1330412)

> 4% tp5o summary osx-10-10 opt e10s 272.70 -> 261.91
>
> — [bugzilla.mozilla.org/show_bug.cgi?id=1330412](https://bugzilla.mozilla.org/show_bug.cgi?id=1330412)

> 3% tp5o summary windows10-64 pgo e10s 226.14 -> 218.98 3% tp5o summary windows7-32 pgo e10s 226.01 -> 219.32
>
> — [bugzilla.mozilla.org/show_bug.cgi?id=1330412](https://bugzilla.mozilla.org/show_bug.cgi?id=1330412)

> Regressions: 26% Images summary windows7-32 pgo 4,345,721.15 -> 5,457,115.99
>
> — [bugzilla.mozilla.org/show_bug.cgi?id=1330412](https://bugzilla.mozilla.org/show_bug.cgi?id=1330412)

> 18% Heap Unclassified summary windows10-64 pgo 47,031,798.71 -> 55,380,832.57
>
> — [bugzilla.mozilla.org/show_bug.cgi?id=1330412](https://bugzilla.mozilla.org/show_bug.cgi?id=1330412)

> 14% Images summary linux64 opt 5,156,052.18 -> 5,868,148.55
>
> — [bugzilla.mozilla.org/show_bug.cgi?id=1330412](https://bugzilla.mozilla.org/show_bug.cgi?id=1330412)

> 10% Heap Unclassified summary osx-10-10 opt 69,689,260.72 -> 76,409,872.41 8% Explicit Memory summary windows7-32 opt 226,844,163.55 -> 244,667,087.05
>
> — [bugzilla.mozilla.org/show_bug.cgi?id=1330412](https://bugzilla.mozilla.org/show_bug.cgi?id=1330412)

> 6% Explicit Memory summary osx-10-10 opt 308,346,756.13 -> 325,895,170.89
>
> — [bugzilla.mozilla.org/show_bug.cgi?id=1330412](https://bugzilla.mozilla.org/show_bug.cgi?id=1330412)

> Stylo with privacy.reduceTimerPrecision=false and STYLO_THREADS=1 (revision: https://hg.mozilla.org/mozilla-central/rev/190b536928f8 )
>
> — [bugzilla.mozilla.org/show_bug.cgi?id=1425058](https://bugzilla.mozilla.org/show_bug.cgi?id=1425058)

> Arithmetic Mean : 239.8400000000006 ms Geometric Mean : 218.43794390396226 ms Total : 959.3600000000024 ms Score : 91.55918446473355 rpm
>
> — [bugzilla.mozilla.org/show_bug.cgi?id=1425058](https://bugzilla.mozilla.org/show_bug.cgi?id=1425058)

> Arithmetic Mean : 304.5999999999367 ms Geometric Mean : 283.4582733575084 ms Total : 1218.3999999997468 ms Score : 70.55712208750822 rpm
>
> — [bugzilla.mozilla.org/show_bug.cgi?id=1425058](https://bugzilla.mozilla.org/show_bug.cgi?id=1425058)

> Here is a result on old style system. As you can see, basically stylo is faster then this, but some "Adding leaf elements" and "Removing leaf elements" is slower than this old style system.
>
> — [bugzilla.mozilla.org/show_bug.cgi?id=1425058](https://bugzilla.mozilla.org/show_bug.cgi?id=1425058)

> Arithmetic Mean : 350.69999999999993 ms Geometric Mean : 306.44198513958435 ms Total : 1402.7999999999997 ms Score : 65.26520832610453 rpm
>
> — [bugzilla.mozilla.org/show_bug.cgi?id=1425058](https://bugzilla.mozilla.org/show_bug.cgi?id=1425058)

> Positional pseudo classes : Removing leaf elements : Async 120.69 ms with stylo, 107.76 ms with gecko Sibling combinators : Adding leaf elements : Async: 131.5 ms with stylo, 121.65 with gecko.
>
> — [bugzilla.mozilla.org/show_bug.cgi?id=1425058](https://bugzilla.mozilla.org/show_bug.cgi?id=1425058)

> "Async" means "wait one rAF frame i.e. refresh driver tick", which can introduce some semi-unrelated noise
>
> — [bugzilla.mozilla.org/show_bug.cgi?id=1425058](https://bugzilla.mozilla.org/show_bug.cgi?id=1425058)

> Sequential stylo can style myspace's DOM in 17ms. Before this patch, parallel stylo styled in in 12ms. After this patch, parallel styles myspace in 3.5ms.
>
> — [bugzilla.mozilla.org/show_bug.cgi?id=1366347](https://bugzilla.mozilla.org/show_bug.cgi?id=1366347)

> We're now looking at a 3.4x speedup from parallelism (up from 3x)
>
> — [bugzilla.mozilla.org/show_bug.cgi?id=1366347](https://bugzilla.mozilla.org/show_bug.cgi?id=1366347)

> In practice, this means there is zero parallelism until we hit a level in the DOM with more than 64 same-level cousins.
>
> — [bugzilla.mozilla.org/show_bug.cgi?id=1366347](https://bugzilla.mozilla.org/show_bug.cgi?id=1366347)

> I finally got around to doing the measurements on my 18-virtual-core Xeon, and the performance benefits generally seem to level off at around 6 threads. So it seems worth capping at 6
>
> — [bugzilla.mozilla.org/show_bug.cgi?id=1431285](https://bugzilla.mozilla.org/show_bug.cgi?id=1431285)

> This means it can run up to 2 or 4 or even 18 times faster.
>
> — [hacks.mozilla.org/2017/08/inside-a-super-fast-css-engine-quantum-cs…](https://hacks.mozilla.org/2017/08/inside-a-super-fast-css-engine-quantum-css-aka-stylo/)

> Parallelism leads to a lot of performance improvements, including a 30% page load speedup for Amazon's homepage.
>
> — [blog.rust-lang.org/2017/11/14/Fearless-Concurrency-In-Firefox-Quantum/](https://blog.rust-lang.org/2017/11/14/Fearless-Concurrency-In-Firefox-Quantum/)

> We use rayon —one of the hundreds of crates Servo uses from Rust's ecosystem — to drive a work-stealing cascade algorithm.
>
> — [blog.rust-lang.org/2017/11/14/Fearless-Concurrency-In-Firefox-Quantum/](https://blog.rust-lang.org/2017/11/14/Fearless-Concurrency-In-Firefox-Quantum/)

> This repo contains Servo’s downstream version of Stylo. The upstream version lives in mozilla-central with the rest of the Gecko/Firefox codebase.
>
> — [github.com/servo/stylo/blob/d363b07804a7a35a3daa0674d24447cbc1cd8ed…](https://github.com/servo/stylo/blob/d363b07804a7a35a3daa0674d24447cbc1cd8ed4/README.md)

</details>
