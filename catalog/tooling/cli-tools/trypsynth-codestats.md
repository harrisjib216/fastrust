# codestats (lines-of-code counter)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> A lines-of-code counter that counted linux in 169 ms against tokei's 995 ms and scc's 574 ms on equal work, using less memory than either.

| | |
|---|---|
| **Beats** | tokei 15.0.0 (the usual Rust code counter) and scc 4.1.0 (Go); mezura 3.5.0 and gocloc also measured |
| **Claimed result** | Equal work (each tool counts the same files), median time codestats / mezura / scc / tokei: cpython 15 ms / 21 ms / 51 ms / 106 ms; jdk 109 / 125 / 305 / 767 ms; linux (36M lines) 169 / 188 / 574 / 995 ms. Peak memory on linux: 87 MB vs 140 / 347 / 251 MB. Default settings: rust repo 90 ms vs tokei 460 ms and scc 227 ms; linux 239 ms vs 1.45 s and 952 ms. That is about 5.9-7.1x faster than tokei and 2.8-3.4x faster than scc on equal work (derived from page data) |
| **Workload** | Counting code, comment and blank lines across whole repositories (cpython, jdk, linux and, with default settings, ripgrep, cli, nvda, wxWidgets, kubernetes, rust) with files already in the page cache; linebench pins each repository commit, turns off each tool's filters for the equal-work tables and checks file and line counts agree within 1%; each tool ran 30 times, half in reverse order. |
| **Metric** | wall time (median) and peak memory |
| **Hardware** | AMD Ryzen 7 PRO 5850U (8 cores, 16 threads), 32 GB RAM |
| **OS** | Linux (x86-64 glibc build) |
| **Toolchain** | The release binary CI built at commit d3c937a: fat LTO, codegen-units 1 and profile-guided optimization; rustc version not stated |
| **Measured** | 2026-11 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux (glibc and static), Windows x64 and macOS binaries |
| **Install** | cargo install codestats (release binaries are PGO-built and faster) |
| **Links** | [repository](https://github.com/trypsynth/codestats) · [benchmark](https://github.com/trypsynth/codestats/blob/8be2cd1682eea3cdb5366b90da740414cb21d82e/README.md) |

## Verdict

With every tool forced to count the same files, codestats was 5.9-7x faster than tokei and 2.8-3.4x faster than scc on cpython, jdk and linux, with lower peak memory than both; with default settings it stayed fastest on all eight repositories. The closest rival is mezura, 11-40% slower in the equal-work table, so the win over tokei and scc is large but the lead over the fastest alternative is modest.

**Why tier A:** First-party, but run through linebench with pinned repository commits and a published command line, 30 runs per tool in alternating order, on a stated CPU with the CI-built release binary.

## Use it when

- Counting lines in large repositories or across many checkouts in CI, where tokei or scc take hundreds of milliseconds to seconds
- You care about correct counts on tricky syntax: it agrees with all 107 LineJudge cases against tokei's 50 and scc's 77

## Skip it when

- You need tokei's library API or its output formats in an existing pipeline
- A few milliseconds on a small repository don't matter: on ripgrep the difference is 3.7 ms vs 10 ms

## How it is fast

A work-stealing parallel walk (the ignore crate's walker with crossbeam-deque) feeding per-language line classification that scans bytes with memchr and aho-corasick, memory maps for files of 64 KB or more, mimalloc, and a release build with fat LTO, one codegen unit and profile-guided optimization; low per-file overhead is what dominates on repositories with tens of thousands of small files.

## What it costs

- Memory-maps large files, so files modified during a count can give wrong results, as the README warns
- A younger tool than tokei, with a smaller ecosystem of integrations

## Problems with the evidence

- Run by the codestats author; tools were measured at the versions linebench 0.4.1 fetches, and the release binaries are PGO-built while a plain cargo install is not
- Warm page cache only; cold-cache times, which the forum post cites (8.1 s for 3.76 GB), are not compared against other tools
- In the default-settings tables the tools count different file sets, which the README warns about

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-08</summary>

> All times are for files already in the file cache, on an AMD Ryzen 7 PRO 5850U (8 cores, 16 threads) with 32 GB of RAM. They use the x86-64 Linux glibc binary that CI built at commit `d3c937a`, which is the same build a release ships.
>
> — [github.com/trypsynth/codestats/blob/8be2cd1682eea3cdb5366b90da74041…](https://github.com/trypsynth/codestats/blob/8be2cd1682eea3cdb5366b90da740414cb21d82e/README.md)

> | [cpython](https://github.com/python/cpython) | 3,554 | 2.2M | **15 ms** | 21 ms | 51 ms | 106 ms | | [jdk](https://github.com/openjdk/jdk) | 61,420 | 13M | **109 ms** | 125 ms | 305 ms | 767 ms | | [linux](https://github.com/torvalds/linux) | 63,738 | 36M | **169 ms** | 188 ms | 574 ms | 995 ms |
>
> — [github.com/trypsynth/codestats/blob/8be2cd1682eea3cdb5366b90da74041…](https://github.com/trypsynth/codestats/blob/8be2cd1682eea3cdb5366b90da740414cb21d82e/README.md)

> | [linux](https://github.com/torvalds/linux) | **87 MB** | 140 MB | 347 MB | 251 MB |
>
> — [github.com/trypsynth/codestats/blob/8be2cd1682eea3cdb5366b90da74041…](https://github.com/trypsynth/codestats/blob/8be2cd1682eea3cdb5366b90da740414cb21d82e/README.md)

> | [rust](https://github.com/rust-lang/rust) | 44,338 | 5.1M | **90 ms** | 110 ms | 460 ms | 227 ms | 2.41 s | | [linux](https://github.com/torvalds/linux) | 92,882 | 44M | **239 ms** | 257 ms | 1.45 s | 952 ms | 11.0 s |
>
> — [github.com/trypsynth/codestats/blob/8be2cd1682eea3cdb5366b90da74041…](https://github.com/trypsynth/codestats/blob/8be2cd1682eea3cdb5366b90da740414cb21d82e/README.md)

> | [ripgrep](https://github.com/BurntSushi/ripgrep) | 156 | 65K | **3.7 ms** | 6.9 ms | 10 ms | 13 ms | 41 ms |
>
> — [github.com/trypsynth/codestats/blob/8be2cd1682eea3cdb5366b90da74041…](https://github.com/trypsynth/codestats/blob/8be2cd1682eea3cdb5366b90da740414cb21d82e/README.md)

> Each tool ran 30 times, half of them in reverse order. These tables measure codestats, mezura 3.5.0, scc 4.1.0, and tokei 15.0.0, the versions linebench 0.4.1 fetches.
>
> — [github.com/trypsynth/codestats/blob/8be2cd1682eea3cdb5366b90da74041…](https://github.com/trypsynth/codestats/blob/8be2cd1682eea3cdb5366b90da740414cb21d82e/README.md)

> | codestats 1.1.2 | **107** | | mezura 3.5.0 | **107** | | scc 4.1.0 | 77 | | cloc 2.10 | 53 | | tokei 15.0.0 | 50 |
>
> — [github.com/trypsynth/codestats/blob/8be2cd1682eea3cdb5366b90da74041…](https://github.com/trypsynth/codestats/blob/8be2cd1682eea3cdb5366b90da740414cb21d82e/README.md)

> Release binaries are built with profile-guided optimization, so they run faster than a build from `cargo install`.
>
> — [github.com/trypsynth/codestats/blob/8be2cd1682eea3cdb5366b90da74041…](https://github.com/trypsynth/codestats/blob/8be2cd1682eea3cdb5366b90da740414cb21d82e/README.md)

> With all of my filesystem caches cleared, it analyzes my Linux home directory, containing about 3.76 GB of code, in 8.1 seconds.
>
> — [users.rust-lang.org/t/codestats-a-light-weight-accessible-and-blazi…](https://users.rust-lang.org/t/codestats-a-light-weight-accessible-and-blazing-fast-code-analyzer/136631)

> crossbeam-deque = "0.8.8" ignore = "0.4.35" memchr = "2.8.4" memmap2 = "0.9.12"
>
> — [github.com/trypsynth/codestats/blob/8be2cd1682eea3cdb5366b90da74041…](https://github.com/trypsynth/codestats/blob/8be2cd1682eea3cdb5366b90da740414cb21d82e/Cargo.toml)

</details>
