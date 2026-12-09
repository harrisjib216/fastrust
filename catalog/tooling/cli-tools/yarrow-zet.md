# zet (set operations on lines of files)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Set operations and de-duplication over lines of unsorted files; about 5x faster than macOS uniq and 11x faster than comm on sorted input, but holds the input in memory.

| | |
|---|---|
| **Beats** | uniq and comm on pre-sorted input (the BSD versions shipped with macOS) |
| **Claimed result** | zet union 1.197 s vs uniq 5.931 s (4.95x); zet union -c 1.253 s vs uniq -c 6.091 s (4.86x); zet single vs uniq -u 4.84x; zet multiple vs uniq -d 5.00x; zet intersect 1.950 s vs comm -12 21.631 s (11.09x); zet diff 1.889 s vs comm -23 20.038 s (10.61x). Against huniq on unsorted input zet union is 1.24x slower (2.963 s vs 2.383 s) and zet union -c 1.20x faster. |
| **Workload** | Files named sorted-a.csv and sorted-b.csv (sorted input, so uniq and comm need no separate sort step), page cache purged before each run; the huniq rows use three unsorted CSV files piped through cat |
| **Metric** | time (hyperfine mean wall clock, seconds) |
| **Hardware** | 2020 MacBook Air M1 |
| **OS** | macOS |
| **Measured** | 2023-04 |
| **Last commit** | 2026-11-16 |
| **Platforms** | Linux, macOS and Windows (prebuilt binaries); MSRV 1.85 |
| **Install** | cargo install zet |
| **Links** | [repository](https://github.com/yarrow/zet) · [documentation](https://crates.io/crates/zet) · [benchmark](https://github.com/yarrow/zet/blob/cfef0ffd4723e9f6de68871b5d74b526082b79fc/doc/zet-vs-other-commands.md) |

## Verdict

The hyperfine tables back the headline: on the same sorted file zet union took 1.197 s against uniq's 5.931 s, and zet intersect 1.950 s against comm -12's 21.631 s. But the baselines are the BSD uniq and comm that ship with macOS, measured on one 2020 MacBook Air M1 in April 2023, and zet buys its speed by holding whole files in a hash table while uniq and comm stream in constant memory; GNU coreutils was not measured.

**Why tier C:** First-party hyperfine runs with the exact commands in scripts/hyperfine.sh and the machine named, but the input files are not published or described beyond their names, and no rustc or tool versions are given.

## Use it when

- You need set operations or de-duplication over files that fit in RAM, especially unsorted ones
- You want output in first-appearance order rather than sorted order

## Skip it when

- Inputs are larger than available memory, where uniq and comm keep working in constant space
- You only de-duplicate one stream without counts, where huniq was about 1.24x faster and uses less memory

## How it is fast

Reads the first file into memory and keys an IndexMap on borrowed line slices (allocating only for new lines from later files), so each set operation is one hashing pass in input order instead of the line-by-line merge of sorted streams that uniq and comm perform.

## What it costs

- Memory grows with the first file plus every distinct line of the others
- No case-insensitive matching, unlike uniq -i and comm

## Problems with the evidence

- Baselines are the BSD uniq and comm on macOS; GNU coreutils on Linux was not measured
- Inputs were already sorted, the case uniq and comm require; sorting cost is not included for either side
- Single machine, April 2023, zet 1.0; the input files' size and content are not given

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-09</summary>

> Here are results from [`hyperfine`](https://github.com/sharkdp/hyperfine) benchmarks of `zet` and some other commands on a 2020 Macbook Air M1.
>
> — [github.com/yarrow/zet/blob/cfef0ffd4723e9f6de68871b5d74b526082b79fc…](https://github.com/yarrow/zet/blob/cfef0ffd4723e9f6de68871b5d74b526082b79fc/doc/zet-vs-other-commands.md)

> `zet union`                | 1.197 ± 0.029  | 1.141  | 1.234  | 1.00
>
> — [github.com/yarrow/zet/blob/cfef0ffd4723e9f6de68871b5d74b526082b79fc…](https://github.com/yarrow/zet/blob/cfef0ffd4723e9f6de68871b5d74b526082b79fc/doc/zet-vs-other-commands.md)

> `uniq`                     | 5.931 ± 0.065  | 5.839  | 6.065  | 4.95 ± 0.13
>
> — [github.com/yarrow/zet/blob/cfef0ffd4723e9f6de68871b5d74b526082b79fc…](https://github.com/yarrow/zet/blob/cfef0ffd4723e9f6de68871b5d74b526082b79fc/doc/zet-vs-other-commands.md)

> `zet union -c`             | 1.253 ± 0.020  | 1.229  | 1.289  | 1.00   `... with max allocations` | 1.320 ± 0.020  | 1.290  | 1.354  | 1.05 ± 0.02   `uniq -c`                  | 6.091 ± 0.052  | 6.006  | 6.167  | 4.86 ± 0.09
>
> — [github.com/yarrow/zet/blob/cfef0ffd4723e9f6de68871b5d74b526082b79fc…](https://github.com/yarrow/zet/blob/cfef0ffd4723e9f6de68871b5d74b526082b79fc/doc/zet-vs-other-commands.md)

> `uniq -u`                  | 5.947 ± 0.049  | 5.897  | 6.071  | 4.84 ± 0.12
>
> — [github.com/yarrow/zet/blob/cfef0ffd4723e9f6de68871b5d74b526082b79fc…](https://github.com/yarrow/zet/blob/cfef0ffd4723e9f6de68871b5d74b526082b79fc/doc/zet-vs-other-commands.md)

> `uniq -d`                  | 5.752 ± 0.045  | 5.696  | 5.851  | 5.00 ± 0.09
>
> — [github.com/yarrow/zet/blob/cfef0ffd4723e9f6de68871b5d74b526082b79fc…](https://github.com/yarrow/zet/blob/cfef0ffd4723e9f6de68871b5d74b526082b79fc/doc/zet-vs-other-commands.md)

> `zet intersect`            | 1.950 ± 0.029  | 1.920  | 2.020  | 1.00   `comm -12`                 | 21.631 ± 0.083 | 21.504 | 21.762 | 11.09 ± 0.17   `zet diff`                 | 1.889 ± 0.030  | 1.843  | 1.930  | 1.00   `comm -23`                 | 20.038 ± 0.100 | 19.892 | 20.221 | 10.61 ± 0.18
>
> — [github.com/yarrow/zet/blob/cfef0ffd4723e9f6de68871b5d74b526082b79fc…](https://github.com/yarrow/zet/blob/cfef0ffd4723e9f6de68871b5d74b526082b79fc/doc/zet-vs-other-commands.md)

> `zet union`                | 2.963 ± 0.037  | 2.890  | 3.006  | 1.24 ± 0.02   `huniq`                    | 2.383 ± 0.015  | 2.367  | 2.417  | 1.00   `zet union -c`             | 3.016 ± 0.031  | 2.971  | 3.071  | 1.00   `huniq -c`                 | 3.628 ± 0.043  | 3.568  | 3.700  | 1.20 ± 0.02
>
> — [github.com/yarrow/zet/blob/cfef0ffd4723e9f6de68871b5d74b526082b79fc…](https://github.com/yarrow/zet/blob/cfef0ffd4723e9f6de68871b5d74b526082b79fc/doc/zet-vs-other-commands.md)

> --command-name "zet union" "zet union sorted-a.csv" --command-name "union-slower" "zet union /dev/null sorted-a.csv" --command-name "uniq" "uniq sorted-a.csv"
>
> — [github.com/yarrow/zet/blob/cfef0ffd4723e9f6de68871b5d74b526082b79fc…](https://github.com/yarrow/zet/blob/cfef0ffd4723e9f6de68871b5d74b526082b79fc/scripts/hyperfine.sh)

> For   large files, `zet` is about 4.5 times faster than `uniq` and 10 times faster   than `comm`
>
> — [github.com/yarrow/zet/blob/cfef0ffd4723e9f6de68871b5d74b526082b79fc…](https://github.com/yarrow/zet/blob/cfef0ffd4723e9f6de68871b5d74b526082b79fc/README.md)

> But   `zet` takes much more memory than `uniq` or `comm`: `zet` reads its first   file argument into memory
>
> — [github.com/yarrow/zet/blob/cfef0ffd4723e9f6de68871b5d74b526082b79fc…](https://github.com/yarrow/zet/blob/cfef0ffd4723e9f6de68871b5d74b526082b79fc/README.md)

> It's about 4.5 times faster than uniq .
>
> — [users.rust-lang.org/t/zet-1-0-is-out-compare-to-uniq-and-comm/92719](https://users.rust-lang.org/t/zet-1-0-is-out-compare-to-uniq-and-comm/92719)

</details>
