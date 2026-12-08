# ripgrep (rg, recursive grep)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `Unlicense OR MIT` · 🟢 active

> Recursive regex search in Rust; in its own benchsuite about 1.5x to 18x faster than GNU grep 3.8 on single large files and about 10x faster on a source tree when both search the same files.

| | |
|---|---|
| **Beats** | GNU grep 3.8 (grep -r on directory trees, grep or grep -E on single files), with git grep 2.39.0, The Silver Searcher 2.2.0 and ugrep 3.9.2 alongside |
| **Claimed result** | Benchsuite run of 2022-12-16, mean seconds, ripgrep vs GNU grep on a 55-million-line sample of the English OpenSubtitles corpus: literal 'Sherlock Holmes' 0.123 vs 0.572, with line numbers 0.189 vs 0.980; case-insensitive 0.214 vs 2.224 (Unicode grep) and 0.671 (ASCII grep); five-way alternation 0.176 vs 1.660; \w+\s+Holmes\s+\w+ 0.200 vs 1.303; a pattern with no literal 2.004 vs 4.395 (both ASCII); Russian case-insensitive literal 0.268 vs 4.767; Russian case-insensitive alternation 3.673 vs 5.360. That is about 1.5x to 18x (derived from page data). Linux tree with default settings: 0.084 vs 0.996 for grep -r, which also searches ignored and binary files. README table (rerun later on the same CPU): whitelisted C files in the Linux tree 0.063s vs 0.674s (10.69x); ~13GB OpenSubtitles file 1.042s vs 6.577s (6.31x); [A-Za-z]{30} 15.569s vs 32.409s (2.08x) for C-locale grep and 8m30s (32.74x) for Unicode grep; 'the' with 83499915 matching lines 6.948s vs 15.217s (2.19x). |
| **Workload** | Searching a built Linux kernel tree and the OpenSubtitles 2018 English (a 55-million-line sample, and the full ~13 GB file) and Russian corpora for literals, case-insensitive literals, alternations, word-bounded and literal-free regexes; files in memory (/dev/shm), each command timed repeatedly by the benchsuite script or hyperfine |
| **Metric** | time |
| **Hardware** | Intel i9-12900K, 128 GB RAM |
| **OS** | Arch Linux |
| **Toolchain** | ripgrep 13.0.0 built from commit 7f23cd63 with cargo build --release --features pcre2 (rustc version not stated); GNU grep 3.8, git 2.39.0, ag 2.2.0, ugrep 3.9.2 |
| **Measured** | 2022-12-16 |
| **Last commit** | 2026-11-24 |
| **Platforms** | Linux, macOS and Windows binaries; packaged by most distributions |
| **Install** | cargo install ripgrep (or a release binary, or your package manager: apt install ripgrep, brew install ripgrep) |
| **Links** | [repository](https://github.com/BurntSushi/ripgrep) · [documentation](https://github.com/BurntSushi/ripgrep/blob/master/GUIDE.md) · [benchmark](https://github.com/BurntSushi/ripgrep/blob/3e85c6c148fdce38a99ceeb9d2780dc7b03b4a4f/benchsuite/runs/2022-12-16-archlinux-duff/summary) |

## Verdict

In the published benchsuite run ripgrep 13 beat GNU grep 3.8 on every single-file search where both returned the same lines, by about 1.5x to 18x, and the README's 2024 table has it about 10.7x faster than grep -r on the Linux tree when both search the same whitelisted files. It is not the fastest tool on every pattern: ugrep won the two Unicode-class searches in the same run.

**Why tier A:** First-party, but the benchsuite script is in the repository, the run's README gives the exact command, the version of every tool, the ripgrep commit and its cargo build flags, and the machine (Intel i9-12900K, 128 GB, Arch Linux); the rustc version is not given.

## Use it when

- Searching source trees interactively, where gitignore filtering and parallel directory walking both pay off
- Case-insensitive or Unicode-aware searches in a UTF-8 locale, where GNU grep slowed down most (2.224 vs 0.214 seconds, 4.767 vs 0.268 on Russian text)
- Large single files (logs, corpora), where it led GNU grep by about 2x even on patterns with no literal to search for

## Skip it when

- Scripts that must run on POSIX systems without extra binaries, or that depend on grep's exact options, output format or BRE/ERE syntax
- Patterns that need backreferences or look-around, which need the slower --pcre2 engine
- You want every file searched, including ignored and hidden ones, without remembering -uuu

## How it is fast

The regex crate pulls literals out of the pattern and finds candidate lines with SIMD substring search before running the automaton, and it builds UTF-8 aware DFAs, so Unicode classes and case-insensitive matching don't fall off the slow path the way they do in GNU grep under a UTF-8 locale. Directory trees are walked in parallel with the ignore crate, which skips .gitignored, hidden and binary files by default, and single large files are memory-mapped when that is faster.

## What it costs

- Different defaults from grep: recursive, gitignore-aware and skipping hidden and binary files, which surprises users expecting grep -r
- Not POSIX grep: options, exit codes in edge cases and regex syntax differ
- The default regex engine has no backreferences or look-around

## Problems with the evidence

- The full benchsuite run is from December 2022 with ripgrep 13.0.0 and GNU grep 3.8; ripgrep is now 15.x and GNU grep 3.12, and only the README's smaller table was rerun (January 2024)
- The default-settings tree benchmarks are unequal work by design: rg skips gitignored, hidden and binary files that grep -r reads; the equal-work whitelist comparison is the fairer one
- One machine, with the corpora in memory; cold-cache and slow-disk searches are bounded by I/O and narrow the gap
- The benchsuite labels several grep rows (ASCII) because they were run with LC_ALL=C, which is not the default locale on most desktops

## Evidence

<details>
<summary>23 quotes from the sources, checked 2026-12-08</summary>

> This directory contains updated benchmarks as of 2022-12-16. They were captured via the benchsuite script at `benchsuite/benchsuite` from the root of this repository.
>
> — [github.com/BurntSushi/ripgrep/blob/3e85c6c148fdce38a99ceeb9d2780dc7…](https://github.com/BurntSushi/ripgrep/blob/3e85c6c148fdce38a99ceeb9d2780dc7b03b4a4f/benchsuite/runs/2022-12-16-archlinux-duff/README.md)

> $ rg --version     ripgrep 13.0.0 (rev 87c4a2b4b1)
>
> — [github.com/BurntSushi/ripgrep/blob/3e85c6c148fdce38a99ceeb9d2780dc7…](https://github.com/BurntSushi/ripgrep/blob/3e85c6c148fdce38a99ceeb9d2780dc7b03b4a4f/benchsuite/runs/2022-12-16-archlinux-duff/README.md)

> $ grep -V     grep (GNU grep) 3.8
>
> — [github.com/BurntSushi/ripgrep/blob/3e85c6c148fdce38a99ceeb9d2780dc7…](https://github.com/BurntSushi/ripgrep/blob/3e85c6c148fdce38a99ceeb9d2780dc7b03b4a4f/benchsuite/runs/2022-12-16-archlinux-duff/README.md)

> The version of ripgrep used was compiled from source on commit 7f23cd63:      $ cargo build --release --features 'pcre2'  This was run on a machine with an Intel i9-12900K with 128GB of memory.
>
> — [github.com/BurntSushi/ripgrep/blob/3e85c6c148fdce38a99ceeb9d2780dc7…](https://github.com/BurntSushi/ripgrep/blob/3e85c6c148fdce38a99ceeb9d2780dc7b03b4a4f/benchsuite/runs/2022-12-16-archlinux-duff/README.md)

> linux_literal_default (pattern: PM_RESUME) ------------------------------------------ rg*        0.084 +/- 0.002 (lines: 39)* ag         0.295 +/- 0.001 (lines: 39) git grep   0.225 +/- 0.007 (lines: 39) ugrep      0.105 +/- 0.002 (lines: 39) grep       0.996 +/- 0.003 (lines: 39)
>
> — [github.com/BurntSushi/ripgrep/blob/3e85c6c148fdce38a99ceeb9d2780dc7…](https://github.com/BurntSushi/ripgrep/blob/3e85c6c148fdce38a99ceeb9d2780dc7b03b4a4f/benchsuite/runs/2022-12-16-archlinux-duff/summary)

> subtitles_en_literal (pattern: Sherlock Holmes) ----------------------------------------------- rg*             0.123 +/- 0.003 (lines: 830)* rg (no mmap)    0.176 +/- 0.005 (lines: 830) grep            0.572 +/- 0.017 (lines: 830) rg (lines)      0.189 +/- 0.006 (lines: 830) ag (lines)      1.868 +/- 0.004 (lines: 830) grep (lines)    0.980 +/- 0.036 (lines: 830)
>
> — [github.com/BurntSushi/ripgrep/blob/3e85c6c148fdce38a99ceeb9d2780dc7…](https://github.com/BurntSushi/ripgrep/blob/3e85c6c148fdce38a99ceeb9d2780dc7b03b4a4f/benchsuite/runs/2022-12-16-archlinux-duff/summary)

> rg*                  0.214 +/- 0.008 (lines: 871)* grep                 2.224 +/- 0.000 (lines: 871) grep (ASCII)         0.671 +/- 0.001 (lines: 871)
>
> — [github.com/BurntSushi/ripgrep/blob/3e85c6c148fdce38a99ceeb9d2780dc7…](https://github.com/BurntSushi/ripgrep/blob/3e85c6c148fdce38a99ceeb9d2780dc7b03b4a4f/benchsuite/runs/2022-12-16-archlinux-duff/summary)

> rg*             0.176 +/- 0.011 (lines: 1094)* grep            1.660 +/- 0.002 (lines: 1094)
>
> — [github.com/BurntSushi/ripgrep/blob/3e85c6c148fdce38a99ceeb9d2780dc7…](https://github.com/BurntSushi/ripgrep/blob/3e85c6c148fdce38a99ceeb9d2780dc7b03b4a4f/benchsuite/runs/2022-12-16-archlinux-duff/summary)

> subtitles_en_surrounding_words (pattern: \w+\s+Holmes\s+\w+) ------------------------------------------------------------ rg              0.200 +/- 0.001 (lines: 483) grep            1.303 +/- 0.040 (lines: 483)
>
> — [github.com/BurntSushi/ripgrep/blob/3e85c6c148fdce38a99ceeb9d2780dc7…](https://github.com/BurntSushi/ripgrep/blob/3e85c6c148fdce38a99ceeb9d2780dc7b03b4a4f/benchsuite/runs/2022-12-16-archlinux-duff/summary)

> rg (ASCII)*     2.004 +/- 0.013 (lines: 22)* ag (ASCII)      6.830 +/- 0.018 (lines: 302) grep (ASCII)    4.395 +/- 0.030 (lines: 22)
>
> — [github.com/BurntSushi/ripgrep/blob/3e85c6c148fdce38a99ceeb9d2780dc7…](https://github.com/BurntSushi/ripgrep/blob/3e85c6c148fdce38a99ceeb9d2780dc7b03b4a4f/benchsuite/runs/2022-12-16-archlinux-duff/summary)

> rg*                     0.268 +/- 0.001 (lines: 604)* grep                    4.767 +/- 0.002 (lines: 604)
>
> — [github.com/BurntSushi/ripgrep/blob/3e85c6c148fdce38a99ceeb9d2780dc7…](https://github.com/BurntSushi/ripgrep/blob/3e85c6c148fdce38a99ceeb9d2780dc7b03b4a4f/benchsuite/runs/2022-12-16-archlinux-duff/summary)

> rg              3.673 +/- 0.004 (lines: 735) grep            5.360 +/- 0.015 (lines: 735)
>
> — [github.com/BurntSushi/ripgrep/blob/3e85c6c148fdce38a99ceeb9d2780dc7…](https://github.com/BurntSushi/ripgrep/blob/3e85c6c148fdce38a99ceeb9d2780dc7b03b4a4f/benchsuite/runs/2022-12-16-archlinux-duff/summary)

> linux_unicode_greek (pattern: \p{Greek}) ---------------------------------------- rg      0.201 +/- 0.005 (lines: 105) ugrep*  0.181 +/- 0.005 (lines: 105)*
>
> — [github.com/BurntSushi/ripgrep/blob/3e85c6c148fdce38a99ceeb9d2780dc7…](https://github.com/BurntSushi/ripgrep/blob/3e85c6c148fdce38a99ceeb9d2780dc7b03b4a4f/benchsuite/runs/2022-12-16-archlinux-duff/summary)

> # Get a sample roughly the same size as the Russian corpus so that         # benchmarks finish in a reasonable time.
>
> — [github.com/BurntSushi/ripgrep/blob/3e85c6c148fdce38a99ceeb9d2780dc7…](https://github.com/BurntSushi/ripgrep/blob/3e85c6c148fdce38a99ceeb9d2780dc7b03b4a4f/benchsuite/benchsuite)

> ['head', '-n', '55000000', en_path]
>
> — [github.com/BurntSushi/ripgrep/blob/3e85c6c148fdce38a99ceeb9d2780dc7…](https://github.com/BurntSushi/ripgrep/blob/3e85c6c148fdce38a99ceeb9d2780dc7b03b4a4f/benchsuite/benchsuite)

> This is a purposefully unfair benchmark for use in performance     analysis, but it is pedagogically useful to demonstrate how default     behaviors differ.
>
> — [github.com/BurntSushi/ripgrep/blob/3e85c6c148fdce38a99ceeb9d2780dc7…](https://github.com/BurntSushi/ripgrep/blob/3e85c6c148fdce38a99ceeb9d2780dc7b03b4a4f/benchsuite/benchsuite)

> Timings were collected on a system with an Intel i9-12900K 5.2 GHz.
>
> — [github.com/BurntSushi/ripgrep/blob/3e85c6c148fdce38a99ceeb9d2780dc7…](https://github.com/BurntSushi/ripgrep/blob/3e85c6c148fdce38a99ceeb9d2780dc7b03b4a4f/README.md)

> | ripgrep | `rg -uuu -tc -n -w '[A-Z]+_SUSPEND'` | 447 | **0.063s** (1.00x) | | [ugrep](https://github.com/Genivia/ugrep) | `ugrep -r -n --include='*.c' --include='*.h' -w '[A-Z]+_SUSPEND'` | 447 | 0.607s (9.62x) | | [GNU grep](https://www.gnu.org/software/grep/) | `grep -E -r -n --include='*.c' --include='*.h' -w '[A-Z]+_SUSPEND'` | 447 | 0.674s (10.69x) |
>
> — [github.com/BurntSushi/ripgrep/blob/3e85c6c148fdce38a99ceeb9d2780dc7…](https://github.com/BurntSushi/ripgrep/blob/3e85c6c148fdce38a99ceeb9d2780dc7b03b4a4f/README.md)

> comparison between ripgrep, ugrep and GNU grep on a file cached in memory (~13GB
>
> — [github.com/BurntSushi/ripgrep/blob/3e85c6c148fdce38a99ceeb9d2780dc7…](https://github.com/BurntSushi/ripgrep/blob/3e85c6c148fdce38a99ceeb9d2780dc7b03b4a4f/README.md)

> | ripgrep (Unicode) | `rg -w 'Sherlock [A-Z]\w+'` | 7882 | **1.042s** (1.00x) | | [ugrep](https://github.com/Genivia/ugrep) | `ugrep -w 'Sherlock [A-Z]\w+'` | 7882 | 1.339s (1.28x) | | [GNU grep (Unicode)](https://www.gnu.org/software/grep/) | `LC_ALL=en_US.UTF-8 egrep -w 'Sherlock [A-Z]\w+'` | 7882 | 6.577s (6.31x) |
>
> — [github.com/BurntSushi/ripgrep/blob/3e85c6c148fdce38a99ceeb9d2780dc7…](https://github.com/BurntSushi/ripgrep/blob/3e85c6c148fdce38a99ceeb9d2780dc7b03b4a4f/README.md)

> | ripgrep | `rg '[A-Za-z]{30}'` | 6749 | **15.569s** (1.00x) | | [ugrep](https://github.com/Genivia/ugrep) | `ugrep -E '[A-Za-z]{30}'` | 6749 | 21.857s (1.40x) | | [GNU grep](https://www.gnu.org/software/grep/) | `LC_ALL=C grep -E '[A-Za-z]{30}'` | 6749 | 32.409s (2.08x) | | [GNU grep (Unicode)](https://www.gnu.org/software/grep/) | `LC_ALL=en_US.UTF-8 grep -E '[A-Za-z]{30}'` | 6795 | 8m30s (32.74…
>
> — [github.com/BurntSushi/ripgrep/blob/3e85c6c148fdce38a99ceeb9d2780dc7…](https://github.com/BurntSushi/ripgrep/blob/3e85c6c148fdce38a99ceeb9d2780dc7b03b4a4f/README.md)

> | ripgrep | `rg the` | 83499915 | **6.948s** (1.00x) | | [ugrep](https://github.com/Genivia/ugrep) | `ugrep the` | 83499915 | 11.721s (1.69x) | | [GNU grep](https://www.gnu.org/software/grep/) | `LC_ALL=C grep the` | 83499915 | 15.217s (2.19x) |
>
> — [github.com/BurntSushi/ripgrep/blob/3e85c6c148fdce38a99ceeb9d2780dc7…](https://github.com/BurntSushi/ripgrep/blob/3e85c6c148fdce38a99ceeb9d2780dc7b03b4a4f/README.md)

> | [GNU grep](https://www.gnu.org/software/grep/) | `grep -E -r -n --include='*.c' --include='*.h' -w '[A-Z]+_SUSPEND'` | 447 | 0.674s (10.69x) |
>
> — [github.com/BurntSushi/ripgrep/blob/2057023dc5eb2b2ab28d03d2b902f3b5…](https://github.com/BurntSushi/ripgrep/blob/2057023dc5eb2b2ab28d03d2b902f3b57ce93165/README.md)

</details>
