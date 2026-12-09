# flacenc (pure-Rust FLAC encoder)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Audio](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Hackable pure-Rust FLAC encoder; it beats flac 1.4.3's speed only with threads or nightly SIMD, at compression between flac -5 and -8.

| | |
|---|---|
| **Beats** | The reference flac 1.4.3 command-line encoder (libFLAC) at presets -5 and -8, built from source with ./configure && make; single-threaded, since libFLAC only gained multithreaded encoding in 1.5.0 |
| **Claimed result** | Average compression speed (inverse real-time factor, higher is faster), flac 1.4.3 opt8 / opt5 vs flacenc default (multithreaded) / st (single thread): stable build 230.9 / 572.0 vs 575.3 / 126.4; nightly build with simd-nightly 229.7 / 550.4 vs 1309.5 / 331.4. Average compression rate 0.5256 (opt8), 0.5327 (opt5), 0.5276 (flacenc). So single-threaded flacenc runs at 0.55x flac -8's speed on stable and 1.44x on nightly, and multithreaded at 2.49x (stable) and 5.70x (nightly) (derived from page data) |
| **Workload** | Encoding four WAV recordings from Wikimedia Commons to FLAC through each tool's command line, one run per file and setting, timed with wall-clock time around the process; flacenc's default setting uses one worker per CPU. |
| **Metric** | encode speed as inverse real-time factor (seconds of audio per second of wall time, averaged over files), and compressed size / input size |
| **Hardware** | Google Cloud c2-standard-8: Intel Xeon @ 3.10 GHz (Cascade Lake, 4 cores / 8 threads, AVX-512), 32 GB RAM |
| **OS** | Debian 12 (bookworm) in Docker, Linux 6.6 |
| **Toolchain** | rustc 1.95.0 stable and 1.97.0-nightly (2026-05-21, simd-nightly feature); flac 1.4.3 built with ./configure && make |
| **Measured** | 2026-05-22 |
| **Last commit** | 2026-06-29 |
| **Platforms** | Any Rust target; explicit SIMD only with the simd-nightly feature (portable_simd on a nightly toolchain), otherwise a scalar stand-in; multithreading behind the par feature |
| **Install** | cargo add flacenc (features par for threads, simd-nightly on nightly); cargo install flacenc-bin for the CLI |
| **Links** | [repository](https://github.com/yotarok/flacenc-rs) · [documentation](https://docs.rs/flacenc) · [benchmark](https://github.com/yotarok/flacenc-rs/blob/f2ebcf85550ce337ceceed7ba25a1e84c034efc1/report/report.stable.md) |

## Verdict

The project's comparison report shows flacenc ahead of flac 1.4.3 only with its threads or a nightly compiler. Using all 8 vCPUs, its stable build encodes at the speed of single-threaded flac -5 (575.3 vs 572.0x real time) and 2.5x flac -8. Single-threaded it runs at 0.55x flac -8's speed on stable Rust and 1.44x on nightly with portable_simd, and below flac -5 either way. Its compression sits between -5 and -8, and the baseline predates libFLAC's own multithreaded encoder.

**Why tier A:** The container file, runner script and report generator are in the repository, and the report records the GCE machine type, the CPU, the rustc versions (1.95.0 stable, 1.97.0 nightly) and the flac version and build. It is first-party and times each file once.

## Use it when

- You need to embed a FLAC encoder in Rust and customize it (input sources, encoder algorithms, post-processing) without linking libFLAC
- You can build on nightly with simd-nightly, or encode on several cores, where it outruns single-threaded flac 1.4.3 at -8

## Skip it when

- You build on stable Rust and encode on one thread: it measured at 0.55x flac -8's speed and 0.22x flac -5's
- You can use flac 1.5 or later, whose own multithreaded encoder the report doesn't measure
- You want the smallest files: flac -8 compressed slightly better (0.5256 vs 0.5276)

## How it is fast

flacenc is written against portable_simd: on a nightly toolchain its LPC, Rice-parameter, sample-conversion and bit-packing code uses explicit vector types, while on stable a scalar stand-in replaces them, which is why its single-thread speed falls from 331.4 to 126.4x real time. Its larger wins come from encoding frames on several threads, with the source API reworked so MD5 hashing can run on another thread. flac 1.4.3 does neither.

## What it costs

- The fast single-thread path needs a nightly compiler (portable_simd)
- Pre-1.0 API that the authors say may change often; the decoder is experimental
- The CLI reads only 8, 16 and 24-bit PCM WAV input

## Problems with the evidence

- Each file and setting is encoded once and timed by wall clock around the process, with no repetitions or warm-up
- flacenc's default uses one worker per CPU (8 vCPUs here) while flac 1.4.3 encodes on one thread; libFLAC 1.5.0 (February 2025) added multithreaded encoding, which the report doesn't use
- Results move between machines: the previous report on an e2-standard-8 VM (July 2025) had nightly single-thread flacenc at 446.0x real time against 251.9x for flac -8 (1.77x), against 1.44x on the c2-standard-8
- First-party; no independent measurement found

## Evidence

<details>
<summary>24 quotes from the sources, checked 2026-12-08</summary>

> For a detailed comparison of this encoder's characteristics against the [FLAC reference implementation](https://xiph.org/flac/download.html), please refer to the [auto-generated report].
>
> — [github.com/yotarok/flacenc-rs/blob/f2ebcf85550ce337ceceed7ba25a1e84…](https://github.com/yotarok/flacenc-rs/blob/f2ebcf85550ce337ceceed7ba25a1e84c034efc1/README.md)

> ### Average compression speed (inverse RTF)   - Reference     - opt8lax: 229.39806121545257     - opt8: 230.90980490750218     - opt5: 572.0706075087627
>
> — [github.com/yotarok/flacenc-rs/blob/f2ebcf85550ce337ceceed7ba25a1e84…](https://github.com/yotarok/flacenc-rs/blob/f2ebcf85550ce337ceceed7ba25a1e84c034efc1/report/report.stable.md)

> - Ours     - default: 575.3316692629924     - mt1: 131.2061692125655     - st: 126.45813114736758
>
> — [github.com/yotarok/flacenc-rs/blob/f2ebcf85550ce337ceceed7ba25a1e84…](https://github.com/yotarok/flacenc-rs/blob/f2ebcf85550ce337ceceed7ba25a1e84c034efc1/report/report.stable.md)

> - opt8: 0.5256112343711238     - opt5: 0.5327655174331023
>
> — [github.com/yotarok/flacenc-rs/blob/f2ebcf85550ce337ceceed7ba25a1e84…](https://github.com/yotarok/flacenc-rs/blob/f2ebcf85550ce337ceceed7ba25a1e84c034efc1/report/report.stable.md)

> - default: 0.5276499510940911
>
> — [github.com/yotarok/flacenc-rs/blob/f2ebcf85550ce337ceceed7ba25a1e84…](https://github.com/yotarok/flacenc-rs/blob/f2ebcf85550ce337ceceed7ba25a1e84c034efc1/report/report.stable.md)

> - opt8: 229.72513898584668     - opt5: 550.4293930943705
>
> — [github.com/yotarok/flacenc-rs/blob/f2ebcf85550ce337ceceed7ba25a1e84…](https://github.com/yotarok/flacenc-rs/blob/f2ebcf85550ce337ceceed7ba25a1e84c034efc1/report/report.nightly.md)

> - default: 1309.5256809259977     - mt1: 353.13801872022077     - st: 331.4689100999666
>
> — [github.com/yotarok/flacenc-rs/blob/f2ebcf85550ce337ceceed7ba25a1e84…](https://github.com/yotarok/flacenc-rs/blob/f2ebcf85550ce337ceceed7ba25a1e84c034efc1/report/report.nightly.md)

> model name	: Intel(R) Xeon(R) CPU @ 3.10GHz
>
> — [github.com/yotarok/flacenc-rs/blob/f2ebcf85550ce337ceceed7ba25a1e84…](https://github.com/yotarok/flacenc-rs/blob/f2ebcf85550ce337ceceed7ba25a1e84c034efc1/report/system_info.md)

> projects/721422960689/machineTypes/c2-standard-8
>
> — [github.com/yotarok/flacenc-rs/blob/f2ebcf85550ce337ceceed7ba25a1e84…](https://github.com/yotarok/flacenc-rs/blob/f2ebcf85550ce337ceceed7ba25a1e84c034efc1/report/system_info.md)

> Fri May 22 08:13:30 UTC 2026
>
> — [github.com/yotarok/flacenc-rs/blob/f2ebcf85550ce337ceceed7ba25a1e84…](https://github.com/yotarok/flacenc-rs/blob/f2ebcf85550ce337ceceed7ba25a1e84c034efc1/report/system_info.md)

> rustc 1.95.0 (59807616e 2026-04-14)
>
> — [github.com/yotarok/flacenc-rs/blob/f2ebcf85550ce337ceceed7ba25a1e84…](https://github.com/yotarok/flacenc-rs/blob/f2ebcf85550ce337ceceed7ba25a1e84c034efc1/report/system_info.md)

> rustc 1.97.0-nightly (e96c36b6f 2026-05-21)
>
> — [github.com/yotarok/flacenc-rs/blob/f2ebcf85550ce337ceceed7ba25a1e84…](https://github.com/yotarok/flacenc-rs/blob/f2ebcf85550ce337ceceed7ba25a1e84c034efc1/report/system_info.md)

> export FLAC_VERSION="1.4.3"
>
> — [github.com/yotarok/flacenc-rs/blob/f2ebcf85550ce337ceceed7ba25a1e84…](https://github.com/yotarok/flacenc-rs/blob/f2ebcf85550ce337ceceed7ba25a1e84c034efc1/bench_runner/runner_scripts/run_all.sh)

> ./configure && make
>
> — [github.com/yotarok/flacenc-rs/blob/f2ebcf85550ce337ceceed7ba25a1e84…](https://github.com/yotarok/flacenc-rs/blob/f2ebcf85550ce337ceceed7ba25a1e84c034efc1/bench_runner/runner_scripts/run_all.sh)

> "opt8": ["-f", "-8"],     "opt5": ["-f", "-5"],
>
> — [github.com/yotarok/flacenc-rs/blob/f2ebcf85550ce337ceceed7ba25a1e84…](https://github.com/yotarok/flacenc-rs/blob/f2ebcf85550ce337ceceed7ba25a1e84c034efc1/pytools/reporter.py)

> start = time.time()
>
> — [github.com/yotarok/flacenc-rs/blob/f2ebcf85550ce337ceceed7ba25a1e84…](https://github.com/yotarok/flacenc-rs/blob/f2ebcf85550ce337ceceed7ba25a1e84c034efc1/pytools/reporter.py)

> multithread = false
>
> — [github.com/yotarok/flacenc-rs/blob/f2ebcf85550ce337ceceed7ba25a1e84…](https://github.com/yotarok/flacenc-rs/blob/f2ebcf85550ce337ceceed7ba25a1e84c034efc1/report/st.config.toml)

> multithread: cfg!(feature = "par"),
>
> — [github.com/yotarok/flacenc-rs/blob/f2ebcf85550ce337ceceed7ba25a1e84…](https://github.com/yotarok/flacenc-rs/blob/f2ebcf85550ce337ceceed7ba25a1e84c034efc1/src/config.rs)

> This crate is intended to be, and primarily developed with [`portable_simd`](https://github.com/rust-lang/portable-simd), and the default configuration above uses "fake" implementation of `portable_simd` for making it possible to build within a stable toolchain.
>
> — [github.com/yotarok/flacenc-rs/blob/f2ebcf85550ce337ceceed7ba25a1e84…](https://github.com/yotarok/flacenc-rs/blob/f2ebcf85550ce337ceceed7ba25a1e84c034efc1/README.md)

> - opt8: 251.90114388710703
>
> — [github.com/yotarok/flacenc-rs/blob/c78c54174478db101c2738e74ea661fe…](https://github.com/yotarok/flacenc-rs/blob/c78c54174478db101c2738e74ea661feb6daea87/report/report.nightly.md)

> - st: 446.00357180686814
>
> — [github.com/yotarok/flacenc-rs/blob/c78c54174478db101c2738e74ea661fe…](https://github.com/yotarok/flacenc-rs/blob/c78c54174478db101c2738e74ea661feb6daea87/report/report.nightly.md)

> This was introduced for more flexible buffer definition to make it possible     to evict MD5 computation to another thread (#71)
>
> — [github.com/yotarok/flacenc-rs/blob/f2ebcf85550ce337ceceed7ba25a1e84…](https://github.com/yotarok/flacenc-rs/blob/f2ebcf85550ce337ceceed7ba25a1e84c034efc1/CHANGELOG.md)

> Multithreaded encoding is now possible in libFLAC and through the flac command line tool
>
> — [xiph.org/flac/changelog.html](https://xiph.org/flac/changelog.html)

> The encoder CLI only supports WAV file with 8/ 16/ 24-bit PCM, currently.
>
> — [github.com/yotarok/flacenc-rs/blob/f2ebcf85550ce337ceceed7ba25a1e84…](https://github.com/yotarok/flacenc-rs/blob/f2ebcf85550ce337ceceed7ba25a1e84c034efc1/flacenc-bin/README.md)

</details>
