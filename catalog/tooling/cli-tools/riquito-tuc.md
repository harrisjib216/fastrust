# tuc (cut with multi-char delimiters)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `GPL-3.0-or-later` · 🟢 active

> cut replacement with multi-character and regex delimiters, negative indexes and reordering; about 5x faster than cut on a 1M-line CSV in its README.

| | |
|---|---|
| **Beats** | The system cut (presumably GNU coreutils; the version is not stated) and awk -F, extracting fields from a CSV |
| **Claimed result** | Fields 1,8,19 of a 1,000,000-line CSV: tuc 1.080 s vs cut 5.726 s ('5.30 ± 0.06') and awk 35.852 s ('33.20 ± 0.39'), uutils cut 1.764 s, hck -L 1.276 s; three-space delimiter: tuc 1.464 s vs tr -s \| cut 5.310 s ('3.63 ± 0.05'); regex delimiter \s+: tuc 9.870 s vs hck 9.834 s |
| **Workload** | Selecting fields 1, 8 and 19 (in order and out of order) from the first 1,000,000 lines of the UCI all_train.csv data set, and the same with a multi-character and a regex delimiter, output to /dev/null |
| **Metric** | Mean wall time (hyperfine --warmup 3 -m 5) |
| **Measured** | 2025-09 |
| **Last commit** | 2026-07-01 |
| **Platforms** | Linux, macOS and Windows (prebuilt binaries; Homebrew, MacPorts, AUR) |
| **Install** | cargo install tuc |
| **Links** | [repository](https://github.com/riquito/tuc) · [documentation](https://docs.rs/crate/tuc/latest) · [benchmark](https://github.com/riquito/tuc/blob/00bf52678333e49f8bbbf604c776cef5211ebf5c/README.md) |

## Verdict

The README's hyperfine table shows tuc extracting three fields from a 1,000,000-line CSV in 1.080 s against 5.726 s for cut (5.30x) and 35.852 s for awk, and handling a three-space delimiter in 1.464 s against 5.310 s for tr -s piped into cut. A memchr-based, mmap-reading splitter beating cut by several times is plausible, but most of the gap is shared with other Rust tools: uutils cut took 1.764 s and hck -L 1.276 s, so tuc's own margin over the field is 1.2-1.6x.

**Why tier C:** First-party hyperfine tables with the benchmark script and data source in the repository, but no CPU, OS, cut/awk versions or rustc version are given.

## Use it when

- Extracting columns from large delimited text files in scripts
- Delimiters longer than one character, where cut needs a tr -s pre-pass

## Skip it when

- Quoted CSV with embedded delimiters: use a CSV-aware tool such as xsv/qsv
- Portable shell scripts that must run where only POSIX cut exists

## How it is fast

Memory-maps the input by default and scans for delimiters with memchr/memmem instead of byte-at-a-time parsing, writing selected fields straight to a buffered stdout.

## What it costs

- GPL-3.0 licence
- Extra dependency compared with coreutils

## Problems with the evidence

- Hardware, OS and the versions of cut and awk are not stated; if the system was macOS, cut is BSD cut
- The --no-mmap mode is 13-14% slower than the default
- With a regex delimiter tuc is no faster than hck

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> | `./target/release/tuc -d , -f 1,8,19 tmp/data.csv > /dev/null` | 1.080 ± 0.012 | 1.071 | 1.101 | 1.00 |
>
> — [github.com/riquito/tuc/blob/00bf52678333e49f8bbbf604c776cef5211ebf5…](https://github.com/riquito/tuc/blob/00bf52678333e49f8bbbf604c776cef5211ebf5c/README.md)

> | `uutils/coreutils cut -d , -f 1,8,19 tmp/data.csv > /dev/null` | 1.764 ± 0.008 | 1.756 | 1.774 | 1.63 ± 0.02 |
>
> — [github.com/riquito/tuc/blob/00bf52678333e49f8bbbf604c776cef5211ebf5…](https://github.com/riquito/tuc/blob/00bf52678333e49f8bbbf604c776cef5211ebf5c/README.md)

> | `hck -Ld, -f1,8,19 tmp/data.csv > /dev/null` | 1.276 ± 0.004 | 1.272 | 1.282 | 1.18 ± 0.01 |
>
> — [github.com/riquito/tuc/blob/00bf52678333e49f8bbbf604c776cef5211ebf5…](https://github.com/riquito/tuc/blob/00bf52678333e49f8bbbf604c776cef5211ebf5c/README.md)

> | `cut -d, -f1,8,19 tmp/data.csv > /dev/null` | 5.726 ± 0.012 | 5.712 | 5.742 | 5.30 ± 0.06 |
>
> — [github.com/riquito/tuc/blob/00bf52678333e49f8bbbf604c776cef5211ebf5…](https://github.com/riquito/tuc/blob/00bf52678333e49f8bbbf604c776cef5211ebf5c/README.md)

> | `awk -F, '{print $1, $8, $19}' tmp/data.csv > /dev/null` | 35.852 ± 0.121 | 35.683 | 36.006 | 33.20 ± 0.39 |
>
> — [github.com/riquito/tuc/blob/00bf52678333e49f8bbbf604c776cef5211ebf5…](https://github.com/riquito/tuc/blob/00bf52678333e49f8bbbf604c776cef5211ebf5c/README.md)

> | `./target/release/tuc -d' ' -f 1,8,19 ./tmp/data-multichar.txt > /dev/null` | 1.464 ± 0.016 | 1.443 | 1.489 | 1.00 |
>
> — [github.com/riquito/tuc/blob/00bf52678333e49f8bbbf604c776cef5211ebf5…](https://github.com/riquito/tuc/blob/00bf52678333e49f8bbbf604c776cef5211ebf5c/README.md)

> | `< ./tmp/data-multichar.txt tr -s ' ' \| cut -d ' ' -f1,8,19 > /dev/null` | 5.310 ± 0.044 | 5.260 | 5.355 | 3.63 ± 0.05 |
>
> — [github.com/riquito/tuc/blob/00bf52678333e49f8bbbf604c776cef5211ebf5…](https://github.com/riquito/tuc/blob/00bf52678333e49f8bbbf604c776cef5211ebf5c/README.md)

> | `hck -d'\s+' -f1,8,19 ./tmp/data-multichar.txt > /dev/null` | 9.834 ± 0.049 | 9.749 | 9.872 | 6.72 ± 0.08 |
>
> — [github.com/riquito/tuc/blob/00bf52678333e49f8bbbf604c776cef5211ebf5…](https://github.com/riquito/tuc/blob/00bf52678333e49f8bbbf604c776cef5211ebf5c/README.md)

> | `./target/release/tuc -e'\s+' -f 1,8,19 ./tmp/data-multichar.txt > /dev/null` | 9.870 ± 0.056 | 9.801 | 9.940 | 6.74 ± 0.08 |
>
> — [github.com/riquito/tuc/blob/00bf52678333e49f8bbbf604c776cef5211ebf5…](https://github.com/riquito/tuc/blob/00bf52678333e49f8bbbf604c776cef5211ebf5c/README.md)

> | head -n 1000000 \     > tmp/data.csv
>
> — [github.com/riquito/tuc/blob/00bf52678333e49f8bbbf604c776cef5211ebf5…](https://github.com/riquito/tuc/blob/00bf52678333e49f8bbbf604c776cef5211ebf5c/benchmark.sh)

</details>
