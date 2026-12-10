# tex-fmt (LaTeX formatter)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> LaTeX formatter in Rust; its README times it at 0.055 s against latexindent's 106 s on its own 94k-line test suite, from a one-run latexindent measurement in 2024.

| | |
|---|---|
| **Beats** | latexindent (latexindent.pl), the Perl formatter shipped with TeX Live, with and without its -m line-wrapping mode |
| **Claimed result** | 51 files, 94k lines, 3.5M: tex-fmt 0.055s vs latexindent 106s [x1927] and latexindent -m 127s [x2309]; README: over a thousand times faster than latexindent |
| **Workload** | Formatting every source and target file of tex-fmt's test suite (51 files, 94k lines, 3.5 MB of LaTeX) in one invocation of each tool, files restored before each run |
| **Metric** | wall time (hyperfine mean; latexindent a single run) |
| **Toolchain** | tex-fmt 0.4.7 built with cargo build --release and RUSTFLAGS="-C target-cpu=native"; latexindent version not stated |
| **Measured** | 2024-11-15 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux, macOS and Windows; also built to WebAssembly for a web app; packaged in nixpkgs and as a pre-commit hook |
| **Install** | cargo install tex-fmt (or nix-shell -p tex-fmt, or the pre-commit hook) |
| **Links** | [repository](https://github.com/WGUNDERWOOD/tex-fmt) · [documentation](https://docs.rs/tex-fmt) · [benchmark](https://github.com/WGUNDERWOOD/tex-fmt/blob/e052c1e87e3a4eb4d5d5a6507ea5fe280de86d41/README.md) |

## Verdict

The README says tex-fmt is over a thousand times faster than latexindent: formatting its 51 test files (94k lines) took 0.055s against 106s for latexindent and 127s with -m. A gap of that order is plausible for a native binary against a Perl script, but the latexindent figures were measured once (one run, no warm-up) in October 2024 and have not changed since while tex-fmt's were rerun, the tex-fmt binary was built with target-cpu=native, the corpus is tex-fmt's own test suite, and no machine or latexindent version is given.

**Why tier B:** The README table is first-party (hyperfine script in the repository, no hardware or latexindent version). The author of the competing badness formatter published independent hyperfine runs of tex-fmt and latexindent with versions, CPU and OS stated, on documents fetched from a pinned tex-fmt release.

## Use it when

- Format-on-save or pre-commit formatting of large LaTeX documents, where latexindent takes seconds per file
- You want a formatter with few options and no Perl dependency

## Skip it when

- You rely on latexindent's extensive configuration (alignment of tabular environments, custom indentation rules)
- You need formatting that understands LaTeX semantics: tex-fmt does not parse it

## How it is fast

tex-fmt is a native binary that formats line by line with a small set of indentation and wrapping rules, avoiding a full LaTeX parse; its 2024 commit history shows gains from caching pattern matches, trimming lines in place and fewer allocations in wrapping. latexindent is a Perl script that applies many configurable regular-expression passes per file, which is where most of its time goes on large documents.

## What it costs

- Few configuration options compared with latexindent
- No semantic parsing, linting or syntax-error correction (the README lists these as limitations)

## Problems with the evidence

- First-party; no hardware, OS or latexindent version stated
- latexindent was timed with a single run and no warm-up, and its 106s and 127s have not been re-measured since October 2024
- tex-fmt was built with target-cpu=native
- The corpus is tex-fmt's own test suite, which its rules are tuned for
- The two tools produce different output; latexindent does far more configurable work
- The author of the competing badness formatter timed tex-fmt 0.5.7 against latexindent 3.24.7 with hyperfine on an AMD Ryzen 9 7900 under Linux (September 2026): 9.3448 vs 25787.0356 ms on a 27,482-line PhD thesis (about 2,760x) and 2.5175 vs 1619.6812 ms on a 2,458-line dissertation (about 640x), but only about 33x on a 48-line file, where process startup dominates (ratios derived from page data).

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-10</summary>

> When formatting all of the test cases, tex-fmt is over a thousand times faster than latexindent.
>
> — [github.com/WGUNDERWOOD/tex-fmt/blob/e052c1e87e3a4eb4d5d5a6507ea5fe2…](https://github.com/WGUNDERWOOD/tex-fmt/blob/e052c1e87e3a4eb4d5d5a6507ea5fe280de86d41/README.md)

> | **Files** | **Lines** | **Size** | **tex-fmt** | **latexindent** | **latexindent -m** | | --- | --- | --- | --- | --- | --- | | 51 | 94k | 3.5M | **0.055s** | 106s [x1927] | 127s [x2309] |
>
> — [github.com/WGUNDERWOOD/tex-fmt/blob/e052c1e87e3a4eb4d5d5a6507ea5fe2…](https://github.com/WGUNDERWOOD/tex-fmt/blob/e052c1e87e3a4eb4d5d5a6507ea5fe280de86d41/README.md)

> - Semantic parsing of LaTeX code not conducted
>
> — [github.com/WGUNDERWOOD/tex-fmt/blob/e052c1e87e3a4eb4d5d5a6507ea5fe2…](https://github.com/WGUNDERWOOD/tex-fmt/blob/e052c1e87e3a4eb4d5d5a6507ea5fe280de86d41/README.md)

> RUSTFLAGS="-C target-cpu=native" cargo build --release
>
> — [github.com/WGUNDERWOOD/tex-fmt/blob/e052c1e87e3a4eb4d5d5a6507ea5fe2…](https://github.com/WGUNDERWOOD/tex-fmt/blob/e052c1e87e3a4eb4d5d5a6507ea5fe280de86d41/extra/perf.sh)

> hyperfine --warmup 10 \     --min-runs 20 \
>
> — [github.com/WGUNDERWOOD/tex-fmt/blob/e052c1e87e3a4eb4d5d5a6507ea5fe2…](https://github.com/WGUNDERWOOD/tex-fmt/blob/e052c1e87e3a4eb4d5d5a6507ea5fe280de86d41/extra/perf.sh)

> hyperfine --warmup 0 \     --export-csv $LATEXINDENTFILE \     --runs 1 \
>
> — [github.com/WGUNDERWOOD/tex-fmt/blob/e052c1e87e3a4eb4d5d5a6507ea5fe2…](https://github.com/WGUNDERWOOD/tex-fmt/blob/e052c1e87e3a4eb4d5d5a6507ea5fe280de86d41/extra/perf.sh)

> "latexindent $DIR/*/source/* $DIR/*/target/*"
>
> — [github.com/WGUNDERWOOD/tex-fmt/blob/e052c1e87e3a4eb4d5d5a6507ea5fe2…](https://github.com/WGUNDERWOOD/tex-fmt/blob/e052c1e87e3a4eb4d5d5a6507ea5fe280de86d41/extra/perf.sh)

> badness : 0.23.0 tex-fmt : 0.5.7 latexindent : 3.24.7 backend : hyperfine (min runs: 3) host : linux/x86_64, AMD Ryzen 9 7900 12-Core Processor generated : 2026-09-21T14:09:42Z
>
> — [badness.dev/reference/benchmarks](https://badness.dev/reference/benchmarks)

> phd_dissertation.tex (730369 bytes, 27482 lines)
>
> — [badness.dev/reference/benchmarks](https://badness.dev/reference/benchmarks)

> tex-fmt 9.3448 8.5763 12.3872 22.0× faster
>
> — [badness.dev/reference/benchmarks](https://badness.dev/reference/benchmarks)

> latexindent 25787.0356 25586.9122 25980.9774 125.1× slower
>
> — [badness.dev/reference/benchmarks](https://badness.dev/reference/benchmarks)

> tex-fmt 2.5175 2.1186 5.6226 8.4× faster
>
> — [badness.dev/reference/benchmarks](https://badness.dev/reference/benchmarks)

> latexindent 1619.6812 1616.0399 1624.4684 76.2× slower
>
> — [badness.dev/reference/benchmarks](https://badness.dev/reference/benchmarks)

> tex-fmt 1.8447 1.4077 5.2116 1.2× faster
>
> — [badness.dev/reference/benchmarks](https://badness.dev/reference/benchmarks)

> latexindent 60.4411 58.3468 63.3773 27.1× slower
>
> — [badness.dev/reference/benchmarks](https://badness.dev/reference/benchmarks)

</details>
