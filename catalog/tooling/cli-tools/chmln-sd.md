# sd (sed-style find and replace)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Find and replace with Rust regex syntax; much faster than sed on regex replacements, but in its new line-by-line default no faster than sed on a plain literal.

| | |
|---|---|
| **Beats** | sed (GNU sed assumed from the \w and \+ syntax; the version is not stated), with and without -E |
| **Claimed result** | Original runs, whole-file mode (now -A): simple replacement on ~1.5 gigabytes of JSON, sed -E 2.338 s, sed 2.365 s, sd 0.997 s (~2.35 times faster); regex replacement on a ~55M JSON file, sed -E 11.315 s, sed 11.239 s, sd 0.942 s (~11.93 times faster). Line-by-line table, 1M lines (~36MB): literal foo to qux, sd -A 125.6 ms, sed 316.4 ms, default line-by-line sd 357.0 ms; regex (\w+) world, sd -A 254.0 ms, line-by-line sd 566.7 ms, sed -E 4432.7 ms. Peak RSS 74 MB with -A vs 3 MB line by line. Default sd is 1.13x slower than sed on the literal and 7.8x faster on the regex (derived from page data). |
| **Workload** | Replace every double quote with a single quote across ~1.5 GB of JSON files; double every word with a capture-group regex in a ~55 MB JSON file; replace a literal and a capture-group regex in a 1-million-line, ~36 MB file; output to /dev/null, hyperfine with 3 warm-up runs |
| **Metric** | time |
| **Measured** | 2018-12-31 |
| **Last commit** | 2026-02-25 |
| **Platforms** | Linux, macOS and Windows binaries; packaged by most distributions |
| **Install** | cargo install sd (crates.io still has 1.0.0, the whole-file version), or a release binary or your package manager |
| **Links** | [repository](https://github.com/chmln/sd) · [documentation](https://github.com/chmln/sd/blob/master/README.md) · [benchmark](https://github.com/chmln/sd/blob/44febdf86343c653255ae4f20f5e1882dad6be17/README.md#benchmarks) |

## Verdict

The headline 2.35x and 11.93x come from December 2018 runs of sd in whole-file mode. Since v1.1.0 (tagged February 2026) sd processes input line by line by default, and the README's own new table has the default mode slower than sed on a simple literal replacement (357.0 ms vs 316.4 ms) though still about 7.8x faster on a regex replacement (566.7 ms vs 4432.7 ms); the old speed now needs -A.

**Why tier C:** First-party README tables with the hyperfine commands, but no machine, OS, sed version or sd version, unpublished inputs, and the larger comparisons date from 2018.

## Use it when

- Regex replacements over large files, where even the line-by-line default measured about 7.8x faster than sed -E
- Plain replacements on files that fit in memory, with -A (or sd 1.0.x from crates.io, which always works on the whole file)

## Skip it when

- Simple literal replacements with the line-by-line default, where sed measured slightly faster (316.4 ms vs 357.0 ms)
- Scripts that must run on systems with only POSIX sed, or that use sed's addressing, hold space or multi-command scripts

## How it is fast

Replacements run through the regex crate, whose literal prefilters and lazy DFA avoid the backtracking-heavy matching GNU sed does for patterns like \w+, and whole-file (-A) mode reads each file once and replaces across the buffer in a single pass. The new line-by-line default calls the replacer once per line, which costs it its lead on simple literals in exchange for a few MB of memory.

## What it costs

- Whole-file mode (-A), the fast one, holds the file in memory: 74 MB peak RSS against 3 MB in line-by-line mode on the 36 MB file
- Only find and replace: no addresses, deletes, inserts or multi-command scripts

## Problems with the evidence

- The 2.35x and 11.93x headlines date from 2018 and measured whole-file mode, which is no longer the default
- No hardware, OS, sed version or sd version is stated for either set of tables, and the input files are not published
- The default changed in the v1.1.0 tag (February 2026) while crates.io still serves 1.0.0, so which behaviour you get depends on how you installed it
- The 2018 regex comparison mixes regex dialects: GNU sed's \w under the locale and the regex crate's Unicode \w

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-08</summary>

> **Simple replacement on ~1.5 gigabytes of JSON**
>
> — [github.com/chmln/sd/blob/44febdf86343c653255ae4f20f5e1882dad6be17/R…](https://github.com/chmln/sd/blob/44febdf86343c653255ae4f20f5e1882dad6be17/README.md)

> | `sed -E "s/\"/'/g" *.json > /dev/null` | 2.338 ± 0.008 | 2.332…2.358 | | `sed    "s/\"/'/g" *.json > /dev/null` | 2.365 ± 0.009 | 2.351…2.378 | | `sd     "\"" "'"   *.json > /dev/null` | **0.997 ± 0.006** | 0.987…1.007 |  Result: ~2.35 times faster
>
> — [github.com/chmln/sd/blob/44febdf86343c653255ae4f20f5e1882dad6be17/R…](https://github.com/chmln/sd/blob/44febdf86343c653255ae4f20f5e1882dad6be17/README.md)

> **Regex replacement on a ~55M json file**:
>
> — [github.com/chmln/sd/blob/44febdf86343c653255ae4f20f5e1882dad6be17/R…](https://github.com/chmln/sd/blob/44febdf86343c653255ae4f20f5e1882dad6be17/README.md)

> | `sed -E "s:(\w+):\1\1:g"    dump.json > /dev/null` | 11.315 ± 0.215 | 11.102…11.725 | | `sed    "s:\(\w\+\):\1\1:g" dump.json > /dev/null` | 11.239 ± 0.208 | 11.057…11.762 | | `sd     "(\w+)" "$1$1"      dump.json > /dev/null` | **0.942 ± 0.004** | 0.936…0.951 |  Result: ~11.93 times faster
>
> — [github.com/chmln/sd/blob/44febdf86343c653255ae4f20f5e1882dad6be17/R…](https://github.com/chmln/sd/blob/44febdf86343c653255ae4f20f5e1882dad6be17/README.md)

> **Line-by-line vs across mode** (1M lines, ~36MB file):
>
> — [github.com/chmln/sd/blob/44febdf86343c653255ae4f20f5e1882dad6be17/R…](https://github.com/chmln/sd/blob/44febdf86343c653255ae4f20f5e1882dad6be17/README.md)

> | `sd -A 'foo' 'qux'` (across) | 125.6 ± 14.3 | 1.00 | | `sed s/foo/qux/g` | 316.4 ± 30.0 | 2.52 | | `sd 'foo' 'qux'` (line-by-line, default) | 357.0 ± 15.0 | 2.84 |
>
> — [github.com/chmln/sd/blob/44febdf86343c653255ae4f20f5e1882dad6be17/R…](https://github.com/chmln/sd/blob/44febdf86343c653255ae4f20f5e1882dad6be17/README.md)

> | `sd -A '(\w+) world' '$1 earth'` (across) | 254.0 ± 11.2 | 1.00 | | `sd '(\w+) world' '$1 earth'` (line-by-line, default) | 566.7 ± 16.7 | 2.23 | | `sed -E 's/(\w+) world/\1 earth/g'` | 4432.7 ± 173.2 | 17.45 |
>
> — [github.com/chmln/sd/blob/44febdf86343c653255ae4f20f5e1882dad6be17/R…](https://github.com/chmln/sd/blob/44febdf86343c653255ae4f20f5e1882dad6be17/README.md)

> Line-by-line mode is ~2-3x slower than across mode but still faster than sed for regex replacements.
>
> — [github.com/chmln/sd/blob/44febdf86343c653255ae4f20f5e1882dad6be17/R…](https://github.com/chmln/sd/blob/44febdf86343c653255ae4f20f5e1882dad6be17/README.md)

> | `sd -A` (across) | 74 MB | | `sd` (line-by-line, default) | 3 MB |
>
> — [github.com/chmln/sd/blob/44febdf86343c653255ae4f20f5e1882dad6be17/R…](https://github.com/chmln/sd/blob/44febdf86343c653255ae4f20f5e1882dad6be17/README.md)

> - #328 Make line-by-line processing the default and add `--across` / `-A` (@Orion Gonzalez)
>
> — [github.com/chmln/sd/blob/44febdf86343c653255ae4f20f5e1882dad6be17/C…](https://github.com/chmln/sd/blob/44febdf86343c653255ae4f20f5e1882dad6be17/CHANGELOG.md)

> The previous whole-file behavior is still available via `--across` / `-A`
>
> — [github.com/chmln/sd/blob/44febdf86343c653255ae4f20f5e1882dad6be17/C…](https://github.com/chmln/sd/blob/44febdf86343c653255ae4f20f5e1882dad6be17/CHANGELOG.md)

> | `sd "(\w+)" "$1$1" dump.json >/dev/null` | **0.942 ± 0.004** | 0.936…0.951 |  Result: ~11.93 times faster
>
> — [github.com/chmln/sd/blob/324fd1c132a5c63212e43497496bd106b9cb57b3/R…](https://github.com/chmln/sd/blob/324fd1c132a5c63212e43497496bd106b9cb57b3/README.md)

</details>
