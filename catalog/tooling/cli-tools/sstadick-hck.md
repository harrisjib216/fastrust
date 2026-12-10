# hck (cut(1) clone with regex delimiters)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust` · `Unlicense OR MIT` · 🟢 active

> cut replacement with regex delimiters and column reordering; 4.6x to 6.3x faster than GNU cut 8.30 on a 7-million-line CSV, level with tsv-select.

| | |
|---|---|
| **Beats** | GNU cut 8.30 (with tr -s for runs of spaces); mawk 1.3.4, xsv 0.13.0, tsv-utils 2.2.0 and choose 1.3.2 alongside |
| **Claimed result** | hyperfine means, selecting fields 1, 8 and 19 of all_train.csv (7 million lines) to /dev/null. Comma delimiter: hck -Ld, 1.198 s, hck -Ld, --no-mmap 1.349 s, hck -d, (regex mode, the default) 1.649 s; tsv-select 1.702 s, choose 4.285 s, awk 4.993 s, xsv select 5.693 s, GNU cut 7.541 s. Triple-space delimiter: hck -Ld 1.718 s, hck -d (regex) 2.180 s; awk -F with the literal delimiter 5.947 s, choose 6.537 s, tr -s piped to cut 7.471 s, to xsv 6.172 s, to tsv-select 6.202 s; hck splitting on [[:space:]]+ 8.597 s and on \s+ 10.014 s, awk on [:space:]+ 11.080 s. Literal-mode hck is 6.3x faster than cut and 4.2x faster than awk on commas (derived from page data). |
| **Workload** | Select columns 1, 8 and 19 from the HEPMASS all_train.csv file (7 million lines), once with a comma delimiter and once with the commas replaced by three spaces, output to /dev/null; cut and xsv need tr -s first on the multi-space file. |
| **Metric** | time |
| **Hardware** | AMD Ryzen 9 3950X (16 cores), 64 GB DDR4, 1 TB NVMe |
| **OS** | Ubuntu 20 |
| **Toolchain** | hck built from the repository (rustc version not stated; release profile has fat LTO and one codegen unit); GNU cut 8.30, mawk 1.3.4, xsv 0.13.0, tsv-utils 2.2.0 (ldc2), choose 1.3.2 |
| **Measured** | 2021-09 |
| **Last commit** | 2026-06-15 |
| **Platforms** | Linux, macOS and Windows (prebuilt binaries; Homebrew, Bioconda and cargo install) |
| **Install** | cargo install hck (or RUSTFLAGS="-C target-cpu=native" cargo install hck) |
| **Links** | [repository](https://github.com/sstadick/hck) · [documentation](https://docs.rs/hck) · [benchmark](https://github.com/sstadick/hck/blob/e343425ecd8bada3a423139c305563a8d408c303/README.md) |

## Verdict

In the README's hyperfine runs, selecting three fields from the 7-million-line all_train CSV took hck 1.198 s with a literal delimiter (-L) and 1.649 s with its default regex delimiter, against 7.541 s for GNU cut and 4.993 s for awk, so 4.6x to 6.3x faster than cut (derived from page data). tsv-select was level with the default mode (1.702 s), and hck's regex splits on whitespace runs (8.6 s to 10.0 s) were slower than awk and than tr piped to cut.

**Why tier B:** hck's own table is first-party (commands, public data, machine and competitor versions stated, hck build not); the competing tuc project's README independently times hck against GNU cut, uutils cut, choose and awk with hyperfine on the same public dataset, though without stating the machine or versions.

## Use it when

- Cutting a few columns out of large delimited files, where literal mode (-L) ran about 6x faster than GNU cut
- Splitting on a multi-character delimiter, which cut can't do without tr -s
- You want output columns in a different order than the input, which cut ignores

## Skip it when

- The data is real CSV with quoted fields: hck splits on the delimiter wherever it appears, like cut
- Splitting on regex whitespace runs, where hck took 8.6 s to 10.0 s, slower than awk with a literal delimiter (5.9 s) and tr piped to cut (7.5 s)
- You already use tsv-utils, which matched hck's default mode on this test

## How it is fast

hck memory-maps the input by default. With -L and a one-byte delimiter it scans the whole buffer with memchr2 for the separator and the newline at once instead of going line by line; multi-byte literal delimiters use bstr's substring split. Without -L the delimiter is compiled as a regex, which cost about 38% more time on the comma test. The release build uses fat LTO and one codegen unit.

## What it costs

- The fastest mode (-L) gives up regex delimiters
- Much of the lead comes from memory-mapping the input; with --no-mmap the runs were 13% to 28% slower

## Problems with the evidence

- The table is from 2021 (hck 0.6.6) and compares GNU cut 8.30 from 2018; newer coreutils, xsv's successor qsv and current hck 0.11 were not measured
- One file and one field selection; the author says the table is not meant to be authoritative
- The cut row has a wide spread (6.8 s to 9.8 s), so the 6.3x figure rests on a noisy mean
- Output goes to /dev/null, so write cost is not measured
- An independent hyperfine run in the README of tuc, a competing cut replacement (same public all_train.csv data via its benchmark.sh; machine, row count and tool versions not stated), selected fields 1, 8 and 19 with hck -Ld in 1.276 s and hck's default regex mode in 2.006 s against 5.726 s for GNU cut (4.5x and 2.9x, derived from page data) and 1.764 s for uutils cut, with tuc itself fastest at 1.080 s; on the three-space delimiter hck -Ld took 1.640 s against tuc's 1.464 s.

## Evidence

<details>
<summary>17 quotes from the sources, checked 2026-12-10</summary>

> This set of benchmarks is simply meant to show that `hck` is in the same ballpark as other tools. These are meant to capture real world usage of the tools, so in the multi-space delimiter benchmark for `gcut`, for example, we use `tr` to convert the space runs to a single space and then pipe to `gcut`.
>
> — [github.com/sstadick/hck/blob/e343425ecd8bada3a423139c305563a8d408c3…](https://github.com/sstadick/hck/blob/e343425ecd8bada3a423139c305563a8d408c303/README.md)

> Ubuntu 20 AMD Ryzen 9 3950X 16-Core Processor w/ 64 GB DDR4 memory and 1TB NVMe Drive
>
> — [github.com/sstadick/hck/blob/e343425ecd8bada3a423139c305563a8d408c3…](https://github.com/sstadick/hck/blob/e343425ecd8bada3a423139c305563a8d408c303/README.md)

> The [all_train.csv](https://archive.ics.uci.edu/ml/machine-learning-databases/00347/all_train.csv.gz) data is used.
>
> — [github.com/sstadick/hck/blob/e343425ecd8bada3a423139c305563a8d408c3…](https://github.com/sstadick/hck/blob/e343425ecd8bada3a423139c305563a8d408c303/README.md)

> This is a CSV dataset with 7 million lines. We test it both using `,` as the delimiter, and then also using `\s\s\s` as a delimiter.
>
> — [github.com/sstadick/hck/blob/e343425ecd8bada3a423139c305563a8d408c3…](https://github.com/sstadick/hck/blob/e343425ecd8bada3a423139c305563a8d408c303/README.md)

> `cut`:   - https://www.gnu.org/software/coreutils/manual/html_node/The-cut-command.html   - 8.30  `mawk`:   - https://invisible-island.net/mawk/mawk.html   - v1.3.4  `xsv`:   - https://github.com/BurntSushi/xsv   - v0.13.0 (compiled locally with optimizations)  `tsv-utils`:   - https://github.com/eBay/tsv-utils   - v2.2.0 (ldc2, compiled locally with optimizations)  `choose`:   - https://github.co…
>
> — [github.com/sstadick/hck/blob/e343425ecd8bada3a423139c305563a8d408c3…](https://github.com/sstadick/hck/blob/e343425ecd8bada3a423139c305563a8d408c303/README.md)

> | `hck -Ld, -f1,8,19 ./hyper_data.txt > /dev/null`             | 1.198 ± 0.015 |   1.185 |   1.215 |        1.00 | | `hck -Ld, -f1,8,19 --no-mmap ./hyper_data.txt > /dev/null`   | 1.349 ± 0.029 |   1.320 |   1.389 | 1.13 ± 0.03 | | `hck -d, -f1,8,19  ./hyper_data.txt > /dev/null`             | 1.649 ± 0.023 |   1.624 |   1.673 | 1.38 ± 0.03 | | `hck -d, -f1,8,19  --no-mmap ./hyper_data.txt > /dev/…
>
> — [github.com/sstadick/hck/blob/e343425ecd8bada3a423139c305563a8d408c3…](https://github.com/sstadick/hck/blob/e343425ecd8bada3a423139c305563a8d408c303/README.md)

> | `hck -Ld'   ' -f1,8,19 ./hyper_data_multichar.txt > /dev/null`                                |  1.718 ± 0.003 |   1.715 |   1.722 |         1.00 | | `hck -Ld'   ' -f1,8,19 --no-mmap ./hyper_data_multichar.txt > /dev/null`                      |  2.191 ± 0.072 |   2.135 |   2.291 |  1.28 ± 0.04 | | `hck -d'   ' -f1,8,19 ./hyper_data_multichar.txt > /dev/null`                                 |  2…
>
> — [github.com/sstadick/hck/blob/e343425ecd8bada3a423139c305563a8d408c3…](https://github.com/sstadick/hck/blob/e343425ecd8bada3a423139c305563a8d408c303/README.md)

> | `hck -d'[[:space:]]+' -f1,8,19 ./hyper_data_multichar.txt > /dev/null`                        |  8.597 ± 0.023 |   8.575 |   8.631 |  5.00 ± 0.02 | | `hck -d'[[:space:]]+' --no-mmap -f1,8,19 ./hyper_data_multichar.txt > /dev/null`              |  8.890 ± 0.013 |   8.871 |   8.903 |  5.17 ± 0.01 | | `hck -d'\s+' -f1,8,19 ./hyper_data_multichar.txt > /dev/null`                                 | 10…
>
> — [github.com/sstadick/hck/blob/e343425ecd8bada3a423139c305563a8d408c3…](https://github.com/sstadick/hck/blob/e343425ecd8bada3a423139c305563a8d408c303/README.md)

> *Note* this is not meant to be an authoritative set of benchmarks
>
> — [github.com/sstadick/hck/blob/e343425ecd8bada3a423139c305563a8d408c3…](https://github.com/sstadick/hck/blob/e343425ecd8bada3a423139c305563a8d408c303/README.md)

> Benchmarks results will vary depending on the machine. You can run them yourself using `./benchmark.sh`.
>
> — [github.com/riquito/tuc/blob/a095f7ce9bcdffb525d3be26ed14744b50490ad…](https://github.com/riquito/tuc/blob/a095f7ce9bcdffb525d3be26ed14744b50490ad6/README.md)

> | `hck -Ld, -f1,8,19 tmp/data.csv > /dev/null`                             |  1.276 ± 0.004 |   1.272 |   1.282 |  1.18 ± 0.01 |
>
> — [github.com/riquito/tuc/blob/a095f7ce9bcdffb525d3be26ed14744b50490ad…](https://github.com/riquito/tuc/blob/a095f7ce9bcdffb525d3be26ed14744b50490ad6/README.md)

> | `hck -d, -f1,8,19  tmp/data.csv > /dev/null`                             |  2.006 ± 0.006 |   1.998 |   2.014 |  1.86 ± 0.02 |
>
> — [github.com/riquito/tuc/blob/a095f7ce9bcdffb525d3be26ed14744b50490ad…](https://github.com/riquito/tuc/blob/a095f7ce9bcdffb525d3be26ed14744b50490ad6/README.md)

> | `uutils/coreutils cut -d , -f 1,8,19 tmp/data.csv > /dev/null`           |  1.764 ± 0.008 |   1.756 |   1.774 |  1.63 ± 0.02 |
>
> — [github.com/riquito/tuc/blob/a095f7ce9bcdffb525d3be26ed14744b50490ad…](https://github.com/riquito/tuc/blob/a095f7ce9bcdffb525d3be26ed14744b50490ad6/README.md)

> | `cut -d, -f1,8,19 tmp/data.csv > /dev/null`                              |  5.726 ± 0.012 |   5.712 |   5.742 |  5.30 ± 0.06 |
>
> — [github.com/riquito/tuc/blob/a095f7ce9bcdffb525d3be26ed14744b50490ad…](https://github.com/riquito/tuc/blob/a095f7ce9bcdffb525d3be26ed14744b50490ad6/README.md)

> | `./target/release/tuc -d , -f 1,8,19 tmp/data.csv > /dev/null`           |  1.080 ± 0.012 |   1.071 |   1.101 |         1.00 |
>
> — [github.com/riquito/tuc/blob/a095f7ce9bcdffb525d3be26ed14744b50490ad…](https://github.com/riquito/tuc/blob/a095f7ce9bcdffb525d3be26ed14744b50490ad6/README.md)

> | `hck -Ld'   ' -f1,8,19 ./tmp/data-multichar.txt > /dev/null`                            |  1.640 ± 0.010 |   1.627 |   1.654 |  1.12 ± 0.01 |
>
> — [github.com/riquito/tuc/blob/a095f7ce9bcdffb525d3be26ed14744b50490ad…](https://github.com/riquito/tuc/blob/a095f7ce9bcdffb525d3be26ed14744b50490ad6/README.md)

> wget -q -S -O - https://archive.ics.uci.edu/ml/machine-learning-databases/00347/all_train.csv.gz
>
> — [github.com/riquito/tuc/blob/a095f7ce9bcdffb525d3be26ed14744b50490ad…](https://github.com/riquito/tuc/blob/a095f7ce9bcdffb525d3be26ed14744b50490ad6/benchmark.sh)

</details>
