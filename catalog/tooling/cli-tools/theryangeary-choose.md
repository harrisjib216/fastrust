# choose (cut and awk field selection)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust` · `GPL-3.0-or-later` · 🟢 active

> Field selector with Python-style slices; about 1.6x GNU cut and 4.5x gawk on 10 million lines, level with cut on small inputs, and behind uutils' cut on large ones.

| | |
|---|---|
| **Beats** | GNU cut and gawk (installed as gcut and gawk), and the BSD cut and awk that macOS ships by default; versions not stated |
| **Claimed result** | Mean time to print fields 4-6 of each line (choose 3:5 vs cut -f 4-6 -d ' ' vs awk '{print $4, $5, $6}'), M1 MacBook Pro: 10 million lines, choose 1.045 s vs GNU cut 1.672 s, gawk 4.739 s, BSD cut 9.761 s, BSD awk 18.17 s, uutils cut 723.9 ms; 1 million lines, choose 107.5 ms vs GNU cut 173.4 ms, gawk 488.1 ms, uutils cut 78.37 ms; 100 thousand lines, choose 15.23 ms vs GNU cut 21.66 ms, uutils cut 13.67 ms; 1 thousand lines, choose 4.855 ms vs GNU cut 4.565 ms. About 1.6x GNU cut and 4.5x gawk on the largest file, and 0.94x GNU cut on the smallest (derived from page data). |
| **Workload** | Select the 4th to 6th space-separated fields of every line in text files of 1,000 to 10 million lines built from lorem-ipsum text, using the bench utility (criterion-style repeated runs) |
| **Metric** | time |
| **Hardware** | 2021 MacBook Pro, Apple M1, 16 GB RAM |
| **OS** | macOS |
| **Toolchain** | choose 1.3.7 built with cargo build --release (rustc version not stated) |
| **Measured** | 2025-09 |
| **Last commit** | 2026-06-11 |
| **Platforms** | Linux, macOS and Windows; packaged by Homebrew, MacPorts, Arch and others |
| **Install** | cargo install choose (or brew install choose-rust) |
| **Links** | [repository](https://github.com/theryangeary/choose) · [documentation](https://github.com/theryangeary/choose/blob/master/readme.md) · [benchmark](https://github.com/theryangeary/choose/blob/f1c53eef5706a767b7327889c2bf1c09a3c4006e/benchmarking.md) |

## Verdict

The README's claim is modest, "slightly faster than cut for sufficiently long inputs, much faster than awk", and the published run bears it out: 1.4x to 1.6x faster than GNU cut from 100,000 lines up, slightly slower on 1,000 lines, and 4.5x faster than gawk on 10 million lines. The same run shows uutils' cut faster than choose from 100,000 lines up.

**Why tier B:** Beyond choose's own M1 run (bench script public, inputs and versions not), an independent hyperfine comparison in the README of the competing hck tool times choose 1.3.2 against GNU cut and mawk on a public 7 million-line CSV, with the CPU, OS and tool versions stated.

## Use it when

- Interactive field selection on large files or streams, especially on macOS, where the default BSD cut and awk were 9x to 17x slower
- Splitting on runs of whitespace or on a regex, which cut cannot do and awk does more slowly

## Skip it when

- Small inputs, where startup time dominates and GNU cut was as fast or faster
- You already have uutils' cut, which beat choose from 100,000 lines up in the same run
- Portable scripts, where cut and awk are always installed

## How it is fast

A compiled, single-purpose program: it splits each line on runs of whitespace by default, or on a regex compiled with the regex crate, and writes the selected fields through a buffered writer, with none of awk's interpreter or per-record field array overhead. BSD cut and awk on macOS are particularly slow on large inputs, which is where the biggest ratios come from.

## What it costs

- Zero-indexed, slice-style syntax that differs from cut's one-indexed field lists
- GPL-3.0-or-later license

## Problems with the evidence

- One run on one Apple M1 laptop; no Linux numbers
- The input files are not published, only the lorem text they were generated from
- No versions are given for GNU cut, gawk or uutils, or for macOS's BSD tools
- choose splits on runs of whitespace by default while cut -d ' ' splits on every single space, so the two agree only on evenly spaced input like this benchmark's
- An independent hyperfine run in the README of hck, a competing field cutter by Seth Stadick (Ubuntu 20, Ryzen 9 3950X, 7 million-line CSV, choose 1.3.2), selecting three fields with a comma delimiter, timed choose at 4.285 s against 7.541 s for GNU cut 8.30 (1.76x, derived from page data) and 4.993 s for mawk 1.3.4 (1.17x); with a three-space delimiter choose took 6.537 s against 5.947 s for mawk, and hck itself was fastest in both tests (1.198 s and 1.718 s).

## Evidence

<details>
<summary>23 quotes from the sources, checked 2026-12-10</summary>

> - slightly faster than `cut` for sufficiently long inputs, much faster than   `awk`
>
> — [github.com/theryangeary/choose/blob/f1c53eef5706a767b7327889c2bf1c0…](https://github.com/theryangeary/choose/blob/f1c53eef5706a767b7327889c2bf1c09a3c4006e/readme.md)

> The results from a 2021 MacBook Pro w/ M1 processor and 16GB of RAM are below.
>
> — [github.com/theryangeary/choose/blob/f1c53eef5706a767b7327889c2bf1c0…](https://github.com/theryangeary/choose/blob/f1c53eef5706a767b7327889c2bf1c09a3c4006e/benchmarking.md)

> The default configuration here is for a machine where the default `cut` and `awk` are BSD versions, therefore there are additional GNU versions (`gcut` and `gawk`) included as well.
>
> — [github.com/theryangeary/choose/blob/f1c53eef5706a767b7327889c2bf1c0…](https://github.com/theryangeary/choose/blob/f1c53eef5706a767b7327889c2bf1c09a3c4006e/benchmarking.md)

> 1000 test/benchinput1k.txt    10000 test/benchinput10k.txt   100000 test/benchinput100k.txt  1000000 test/benchinput1000k.txt 10000000 test/benchinput10000k.txt
>
> — [github.com/theryangeary/choose/blob/f1c53eef5706a767b7327889c2bf1c0…](https://github.com/theryangeary/choose/blob/f1c53eef5706a767b7327889c2bf1c09a3c4006e/benchmarking.md)

> 1k      gcut        4.565  ms  (4.521  ms  ..  4.604  ms) 1k      choose      4.855  ms  (4.783  ms  ..  4.924  ms)
>
> — [github.com/theryangeary/choose/blob/f1c53eef5706a767b7327889c2bf1c0…](https://github.com/theryangeary/choose/blob/f1c53eef5706a767b7327889c2bf1c09a3c4006e/benchmarking.md)

> 100k    ucut        13.67  ms  (13.49  ms  ..  13.85  ms) 100k    choose      15.23  ms  (15.06  ms  ..  15.36  ms) 100k    gcut        21.66  ms  (21.43  ms  ..  21.95  ms)
>
> — [github.com/theryangeary/choose/blob/f1c53eef5706a767b7327889c2bf1c0…](https://github.com/theryangeary/choose/blob/f1c53eef5706a767b7327889c2bf1c09a3c4006e/benchmarking.md)

> 1000k   ucut        78.37  ms  (77.51  ms  ..  78.97  ms) 1000k   choose      107.5  ms  (103.8  ms  ..  110.8  ms) 1000k   gcut        173.4  ms  (171.9  ms  ..  174.8  ms) 1000k   gawk        488.1  ms  (NaN    s   ..  495.9  ms)
>
> — [github.com/theryangeary/choose/blob/f1c53eef5706a767b7327889c2bf1c0…](https://github.com/theryangeary/choose/blob/f1c53eef5706a767b7327889c2bf1c09a3c4006e/benchmarking.md)

> 10000k  ucut        723.9  ms  (700.7  ms  ..  757.3  ms) 10000k  choose      1.045  s   (1.022  s   ..  1.067  s) 10000k  gcut        1.672  s   (1.662  s   ..  1.684  s) 10000k  gawk        4.739  s   (4.660  s   ..  4.783  s) 10000k  cut         9.761  s   (9.721  s   ..  9.783  s) 10000k  awk         18.17  s   (17.96  s   ..  18.36  s)
>
> — [github.com/theryangeary/choose/blob/f1c53eef5706a767b7327889c2bf1c0…](https://github.com/theryangeary/choose/blob/f1c53eef5706a767b7327889c2bf1c09a3c4006e/benchmarking.md)

> cargo build --release # always be up to date
>
> — [github.com/theryangeary/choose/blob/f1c53eef5706a767b7327889c2bf1c0…](https://github.com/theryangeary/choose/blob/f1c53eef5706a767b7327889c2bf1c09a3c4006e/test/bench.sh)

> bench "target/release/choose 3:5 -i ${i}"
>
> — [github.com/theryangeary/choose/blob/f1c53eef5706a767b7327889c2bf1c0…](https://github.com/theryangeary/choose/blob/f1c53eef5706a767b7327889c2bf1c09a3c4006e/test/bench.sh)

> bench "gcut -f 4-6 -d ' ' ${i}"
>
> — [github.com/theryangeary/choose/blob/f1c53eef5706a767b7327889c2bf1c0…](https://github.com/theryangeary/choose/blob/f1c53eef5706a767b7327889c2bf1c09a3c4006e/test/bench.sh)

> version = "1.3.7"
>
> — [github.com/theryangeary/choose/blob/6c0e1fe76383c8457ca67841e7d96e7…](https://github.com/theryangeary/choose/blob/6c0e1fe76383c8457ca67841e7d96e76050a1268/Cargo.toml)

> Ubuntu 20 AMD Ryzen 9 3950X 16-Core Processor w/ 64 GB DDR4 memory and 1TB NVMe Drive
>
> — [github.com/sstadick/hck/blob/4a83b54855c880ed72791e1fe714a78d614806…](https://github.com/sstadick/hck/blob/4a83b54855c880ed72791e1fe714a78d61480638/README.md)

> This is a CSV dataset with 7 million lines. We test it both using `,` as the delimiter, and then also using `\s\s\s` as a delimiter.
>
> — [github.com/sstadick/hck/blob/4a83b54855c880ed72791e1fe714a78d614806…](https://github.com/sstadick/hck/blob/4a83b54855c880ed72791e1fe714a78d61480638/README.md)

> - v1.3.2 (compiled locally with optimizations)
>
> — [github.com/sstadick/hck/blob/4a83b54855c880ed72791e1fe714a78d614806…](https://github.com/sstadick/hck/blob/4a83b54855c880ed72791e1fe714a78d61480638/README.md)

> | `choose -f , -i ./hyper_data.txt 0 7 18  > /dev/null`        | 4.285 ± 0.092 |   4.214 |   4.428 | 3.58 ± 0.09 |
>
> — [github.com/sstadick/hck/blob/4a83b54855c880ed72791e1fe714a78d614806…](https://github.com/sstadick/hck/blob/4a83b54855c880ed72791e1fe714a78d61480638/README.md)

> | `awk -F, '{print $1, $8, $19}' ./hyper_data.txt > /dev/null` | 4.993 ± 0.029 |   4.959 |   5.030 | 4.17 ± 0.06 |
>
> — [github.com/sstadick/hck/blob/4a83b54855c880ed72791e1fe714a78d614806…](https://github.com/sstadick/hck/blob/4a83b54855c880ed72791e1fe714a78d61480638/README.md)

> | `cut -d, -f1,8,19 ./hyper_data.txt > /dev/null`              | 7.541 ± 1.250 |   6.827 |   9.769 | 6.30 ± 1.05 |
>
> — [github.com/sstadick/hck/blob/4a83b54855c880ed72791e1fe714a78d614806…](https://github.com/sstadick/hck/blob/4a83b54855c880ed72791e1fe714a78d61480638/README.md)

> | `choose -f '   ' -i ./hyper_data_multichar.txt 0 7 18  > /dev/null`                           |  6.537 ± 0.148 |   6.452 |   6.799 |  3.80 ± 0.09 |
>
> — [github.com/sstadick/hck/blob/4a83b54855c880ed72791e1fe714a78d614806…](https://github.com/sstadick/hck/blob/4a83b54855c880ed72791e1fe714a78d61480638/README.md)

> | `awk -F'   ' '{print $1, $8, $19}' ./hyper_data_multichar.txt > /dev/null`                    |  5.947 ± 0.098 |   5.896 |   6.121 |  3.46 ± 0.06 |
>
> — [github.com/sstadick/hck/blob/4a83b54855c880ed72791e1fe714a78d614806…](https://github.com/sstadick/hck/blob/4a83b54855c880ed72791e1fe714a78d61480638/README.md)

> - https://invisible-island.net/mawk/mawk.html   - v1.3.4
>
> — [github.com/sstadick/hck/blob/4a83b54855c880ed72791e1fe714a78d614806…](https://github.com/sstadick/hck/blob/4a83b54855c880ed72791e1fe714a78d61480638/README.md)

> | `hck -Ld, -f1,8,19 ./hyper_data.txt > /dev/null`             | 1.198 ± 0.015 |   1.185 |   1.215 |        1.00 |
>
> — [github.com/sstadick/hck/blob/4a83b54855c880ed72791e1fe714a78d614806…](https://github.com/sstadick/hck/blob/4a83b54855c880ed72791e1fe714a78d61480638/README.md)

> | `hck -Ld'   ' -f1,8,19 ./hyper_data_multichar.txt > /dev/null`                                |  1.718 ± 0.003 |   1.715 |   1.722 |         1.00 |
>
> — [github.com/sstadick/hck/blob/4a83b54855c880ed72791e1fe714a78d614806…](https://github.com/sstadick/hck/blob/4a83b54855c880ed72791e1fe714a78d61480638/README.md)

</details>
