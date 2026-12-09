# ff (find-files)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Unlicense OR MIT` · 🔴 abandoned

> A parallel regex file-name finder that ran 2.3-3.3x faster than find on a small tree and tied fd.

| | |
|---|---|
| **Beats** | find (GNU findutils or BSD find, not stated) with -iregex and -iname; fd alongside |
| **Claimed result** | ff 18.7 ms vs find -iregex 42.8 ms (2.29x) and find -iname 60.8 ms (3.25x); fd -HI 18.8 ms (1.00x) |
| **Workload** | hyperfine (3 warm-up runs) searching a directory tree for file names matching .*[0-9]\.jpg$ case-insensitively |
| **Metric** | time (mean wall clock) |
| **Measured** | 2019-03 |
| **Last commit** | 2020-04-01 |
| **Platforms** | Linux, macOS and Windows |
| **Install** | cargo install find-files |
| **Links** | [repository](https://github.com/vishaltelangre/ff) · [documentation](https://docs.rs/crate/find-files) · [benchmark](https://github.com/vishaltelangre/ff/blob/7084353a24ad7938cbc0428e4a75eb433f648aaf/README.md) |

## Verdict

On one small directory ff took 18.7 ms against 42.8 ms for find -iregex (2.29x) and 60.8 ms for find -iname (3.25x), but it tied fd at 18.8 ms, and the README says fd is sometimes 1-2 ms faster. The win over find comes from parallel directory walking that fd already offers; the runs are tens of milliseconds with large spread (2.29 ± 0.63), and the machine isn't stated. The project has had no commits since 2020.

**Why tier C:** First-party hyperfine output with the commands shown; the directory, machine, OS and find version aren't stated.

## Use it when

- You want a minimal regex file finder and don't have fd

## Skip it when

- fd is installed: it matched ff in the author's own benchmark and is maintained

## How it is fast

It walks the tree in parallel with the ignore crate's walker and matches names with the regex crate, where find walks one directory at a time and matches with fnmatch or POSIX regex.

## What it costs

- Fewer filters than find (no -exec, size or time predicates)

## Problems with the evidence

- Runs of 11-76 ms with wide spread (fd vs ff 1.00 ± 0.37)
- Directory size, machine and find version not stated
- find -iname spends time on glob matching that fd and ff replace with a regex

## Evidence

<details>
<summary>3 quotes from the sources, checked 2026-12-09</summary>

> 'ff .*[0-9]\.jpg$' ran     1.00 ± 0.37 times faster than 'fd -HI '.*[0-9]\.jpg$''     2.29 ± 0.63 times faster than 'find . -iregex '.*[0-9]\.jpg$''     3.25 ± 0.88 times faster than 'find . -iname '*[0-9].jpg'
>
> — [github.com/vishaltelangre/ff/blob/7084353a24ad7938cbc0428e4a75eb433…](https://github.com/vishaltelangre/ff/blob/7084353a24ad7938cbc0428e4a75eb433f648aaf/README.md)

> | `find . -iregex '.*[0-9]\.jpg$'` | 42.8 ± 5.5 |    31.2…56.9 | | `find . -iname '*[0-9].jpg'`     | 60.8 ± 7.2 |    44.0…76.2 | | `fd -HI '.*[0-9]\.jpg$'`         | 18.8 ± 5.3 |    11.2…41.6 | | `ff .*[0-9]\.jpg$`               | 18.7 ± 4.6 |    11.7…30.4 |
>
> — [github.com/vishaltelangre/ff/blob/7084353a24ad7938cbc0428e4a75eb433…](https://github.com/vishaltelangre/ff/blob/7084353a24ad7938cbc0428e4a75eb433f648aaf/README.md)

> **NOTE:** Sometimes, `fd` is a bit faster than `ff` by approximately `1 ms` to `2 ms`.
>
> — [github.com/vishaltelangre/ff/blob/7084353a24ad7938cbc0428e4a75eb433…](https://github.com/vishaltelangre/ff/blob/7084353a24ad7938cbc0428e4a75eb433f648aaf/README.md)

</details>
