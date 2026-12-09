# amber (ambs/ambr code search and replace)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Recursive search (ambs) and interactive replace (ambr) tool whose 2018 benchmark beats grep 2.20 by 3-4x and find|sed by orders of magnitude, but loses to ripgrep on ordinary source trees.

| | |
|---|---|
| **Beats** | GNU grep 2.20 for search; find ... \| xargs sed -i for replace (findutils 4.5.11 / sed 4.2.2) |
| **Claimed result** | Search: 212.8ms vs grep 685.2ms (448%) on Linux sources, 1.068s vs 3.869s (362%) on an 8.5GB file, while ripgrep was faster on many files (154.1ms, amber 139%); replace: 792.2ms vs find/sed 155724ms (19657%), 18.390s vs 639.740s (3479%) |
| **Workload** | Searching and replacing 'EXPORT_SYMBOL_GPL' and 'irq_bypass_register_producer' in the Linux source tree (52998 files, 2.2 GB) and two patterns in the 8.5 GB Japanese Wikipedia XML dump |
| **Metric** | mean wall time (hyperfine --warmup 3) |
| **Hardware** | Intel Xeon Gold 6134 @ 3.20GHz, 1.5 TB RAM |
| **OS** | CentOS 7.5 |
| **Measured** | 2018-09 |
| **Last commit** | 2026-11-30 |
| **Platforms** | Linux, macOS, Windows |
| **Install** | cargo install amber (binaries ambs and ambr) |
| **Links** | [repository](https://github.com/dalance/amber) · [documentation](https://docs.rs/crate/amber/latest) · [benchmark](https://github.com/dalance/amber/blob/435b9de2d4e7046ee0e6b7e2e2b653bf7ec0226d/README.md) |

## Verdict

The README's 2018 hyperfine numbers show ambs 3.2x faster than grep on the Linux tree (212.8 ms vs 685.2 ms) and 3.6x faster on an 8.5 GB file (1.068 s vs 3.869 s), and ambr 196x faster than find/sed. But the grep is 2.20 from 2014 on CentOS 7, ripgrep beat amber on the many-files patterns (151.6 ms vs 199.7 ms), and the find/sed baseline rewrites every file with sed -i, so the 196x mostly measures needless writes. The numbers have not been rerun since amber 0.5.1.

**Why tier C:** First-party; CPU, OS, tool versions, data sets and hyperfine options are stated and the comparison scripts are named, but the rustc version is not, and the run is from 2018 against tools that have since changed.

## Use it when

- Interactive find-and-replace across a tree, instead of find | xargs sed -i
- Searching single multi-gigabyte files, where chunked parallel search helps

## Skip it when

- Everyday code search: ripgrep was faster on the many-files patterns even in this benchmark
- Scripts that need POSIX sed semantics or regex dialects

## How it is fast

Searches files on multiple threads and splits large files (over 1 MB by default) into chunks searched in parallel, so a single huge file also uses every core; replace only rewrites files that contain matches.

## What it costs

- Fewer search options than ripgrep or grep
- Parallel chunked search uses all cores, which matters on shared machines

## Problems with the evidence

- Benchmarks date from amber 0.5.1 (September 2018) against grep 2.20, ripgrep 0.10.0 and fastmod 0.2.0; all have changed since
- find/sed with sed -i rewrites every file whether or not it matches, which inflates the replace speedup
- Percentages are relative to the fastest tool in each row

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> | 1       | 212.8ms ( 139% ) | 154.1ms ( 100% ) | 685.2ms ( 448% ) | | 2       | 199.7ms ( 132% ) | 151.6ms ( 100% ) | 678.7ms ( 448% ) | | 3       | 1.068s  ( 100% ) | 4.642s  ( 434% ) | 3.869s  ( 362% ) |
>
> — [github.com/dalance/amber/blob/435b9de2d4e7046ee0e6b7e2e2b653bf7ec02…](https://github.com/dalance/amber/blob/435b9de2d4e7046ee0e6b7e2e2b653bf7ec0226d/README.md)

> | 1       | 792.2ms ( 100% ) | 1231ms  ( 155% ) | 155724ms ( 19657% ) |
>
> — [github.com/dalance/amber/blob/435b9de2d4e7046ee0e6b7e2e2b653bf7ec02…](https://github.com/dalance/amber/blob/435b9de2d4e7046ee0e6b7e2e2b653bf7ec0226d/README.md)

> | 3       | 18.390s ( 100% ) | 74.282s ( 404% ) | 639.740s ( 3479% )  |
>
> — [github.com/dalance/amber/blob/435b9de2d4e7046ee0e6b7e2e2b653bf7ec02…](https://github.com/dalance/amber/blob/435b9de2d4e7046ee0e6b7e2e2b653bf7ec0226d/README.md)

> - CPU: Intel(R) Xeon(R) Gold 6134 CPU @ 3.20GHz - MEM: 1.5TB - OS : CentOS 7.5
>
> — [github.com/dalance/amber/blob/435b9de2d4e7046ee0e6b7e2e2b653bf7ec02…](https://github.com/dalance/amber/blob/435b9de2d4e7046ee0e6b7e2e2b653bf7ec0226d/README.md)

> - amber (v0.5.1) - [ripgrep](https://github.com/BurntSushi/ripgrep) (v0.10.0) - [grep](https://www.gnu.org/software/grep/) (v2.20)
>
> — [github.com/dalance/amber/blob/435b9de2d4e7046ee0e6b7e2e2b653bf7ec02…](https://github.com/dalance/amber/blob/435b9de2d4e7046ee0e6b7e2e2b653bf7ec0226d/README.md)

> - source1: https://github.com/torvalds/linux ( 52998files, 2.2GB ) - source2: https://dumps.wikimedia.org/jawiki/latest/jawiki-latest-pages-articles.xml.bz2 ( 1file, 8.5GB )
>
> — [github.com/dalance/amber/blob/435b9de2d4e7046ee0e6b7e2e2b653bf7ec02…](https://github.com/dalance/amber/blob/435b9de2d4e7046ee0e6b7e2e2b653bf7ec0226d/README.md)

> Large files ( > 1MB by default) are divided and searched in parallel.
>
> — [github.com/dalance/amber/blob/435b9de2d4e7046ee0e6b7e2e2b653bf7ec02…](https://github.com/dalance/amber/blob/435b9de2d4e7046ee0e6b7e2e2b653bf7ec0226d/README.md)

</details>
