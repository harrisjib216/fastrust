# Fortitude (Fortran linter)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Ruff-style Fortran linter in Rust; on 72 GS2 files it was 28x-55x faster than Flint, Stylist and CamFort while running far more rules, though not the hundreds of times its README says.

| | |
|---|---|
| **Beats** | The open-source Fortran linters it replaces: Flint 0.7.1 (Python, regular expressions), Stylist 0.5.dev (Python, fparser) and CamFort 1.3.dev (Haskell) |
| **Claimed result** | hyperfine mean on 72 GS2 .f90 files: Fortitude 0.9.0 with all 102 rules 455.6 ms (User: 1986.1 ms) vs Flint 12.915 s (User: 11.952 s), Stylist 14.830 s (User: 14.416 s) and CamFort 25.135 s, 28x, 33x and 55x faster (derived from page data). README: up to hundreds of times faster than other open-source Fortran linters. JOSS paper: over 25 times more quickly than its fastest competitor |
| **Workload** | Linting the 72 Fortran source files of the GS2 turbulence code: Fortitude with --select=ALL --preview (102 rules), Stylist with its 11 rules, CamFort basic-checks (5 rules) and Flint's default 38 rules (one file excluded after a parse error); Flint and CamFort invoked once per file through find \| xargs |
| **Metric** | wall time (hyperfine mean, 3 warm-up runs, 10 runs, exit codes ignored) |
| **Hardware** | Laptop with a 4-core 11th-generation Intel Core i5 at 2.60GHz |
| **Toolchain** | Fortitude 0.9.0; Flint 0.7.1, Stylist 0.5.dev and CamFort 1.3.dev from GitHub |
| **Measured** | 2026-05-22 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux, macOS and Windows wheels on PyPI; builds from source with Cargo |
| **Install** | uv tool install fortitude-lint@latest (or pip install fortitude-lint) |
| **Links** | [repository](https://github.com/PlasmaFAIR/fortitude) · [documentation](https://fortitude.readthedocs.io/en/latest/) · [benchmark](https://github.com/PlasmaFAIR/fortitude/blob/7c25b0abd6ee8e2a5d0a6460c77e93813ab89303/joss/timings.txt) |

## Verdict

The README says Fortitude is up to hundreds of times faster than other open-source Fortran linters, but its own timings top out at 55x: on 72 GS2 files it took 455.6 ms against 12.915 s for Flint, 14.830 s for Stylist and 25.135 s for CamFort, 28x to 55x faster (derived from page data), and the JOSS paper itself says over 25 times. Fortitude ran on all four cores (1986.1 ms of user CPU), while Flint and CamFort were started once per file through xargs, so per CPU-second the lead over Flint and Stylist is about 6x to 7x (derived from page data).

**Why tier A:** The exact hyperfine commands, configuration files for Flint and Stylist, tool versions and the laptop (4-core 11th-generation Intel i5 at 2.60GHz) are published with the JOSS paper draft in the repository. First-party, and the GS2 revision is not pinned.

## Use it when

- Linting a Fortran code base in CI or pre-commit where Python linters take tens of seconds
- You want a broad rule set (over 100 rules) with automatic fixes and editor integration

## Skip it when

- You depend on a particular rule of Flint, Stylist or CamFort that Fortitude does not implement
- CamFort's refactoring and units checking, which is a different job from linting

## How it is fast

Fortitude is a native binary that parses each file with a tree-sitter Fortran grammar and runs its rules over the syntax tree, linting files in parallel on every core (its user CPU time was 4.4 times its wall time here). Flint is Python driven by regular expressions and was launched once per file, so it also pays 72 interpreter start-ups; Stylist is Python over fparser's AST on one thread; CamFort is a Haskell refactoring tool with its own parser, also launched per file.

## What it costs

- Rules are written for Fortitude specifically, so findings differ from the older linters
- Built on a tree-sitter grammar rather than a full Fortran compiler front end

## Problems with the evidence

- First-party measurement on one laptop and one code base; the GS2 revision is not stated
- The README's 'up to hundreds of times faster' is not supported by the project's own published timings, which peak at 55x
- The tools ran very different rule counts (102, 38, 11 and 5 rules), so this is not like-for-like work
- Flint and CamFort were launched once per file, so process start-up is part of their time; Fortitude also used four cores against one

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-08</summary>

> - :zap: Blazingly fast, up to hundreds of times faster than other open-source Fortran   linters.
>
> — [github.com/PlasmaFAIR/fortitude/blob/7c25b0abd6ee8e2a5d0a6460c77e93…](https://github.com/PlasmaFAIR/fortitude/blob/7c25b0abd6ee8e2a5d0a6460c77e93813ab89303/README.md)

> <i>Linting 72 files from the GS2 repo.</i>
>
> — [github.com/PlasmaFAIR/fortitude/blob/7c25b0abd6ee8e2a5d0a6460c77e93…](https://github.com/PlasmaFAIR/fortitude/blob/7c25b0abd6ee8e2a5d0a6460c77e93813ab89303/README.md)

> ❯ hyperfine --warmup 3 -i 'fortitude check --select=ALL --preview --file-extensions="f90" src'
>
> — [github.com/PlasmaFAIR/fortitude/blob/7c25b0abd6ee8e2a5d0a6460c77e93…](https://github.com/PlasmaFAIR/fortitude/blob/7c25b0abd6ee8e2a5d0a6460c77e93813ab89303/joss/timings.txt)

> Time (mean ± σ):     455.6 ms ±  21.1 ms    [User: 1986.1 ms, System: 37.4 ms]
>
> — [github.com/PlasmaFAIR/fortitude/blob/7c25b0abd6ee8e2a5d0a6460c77e93…](https://github.com/PlasmaFAIR/fortitude/blob/7c25b0abd6ee8e2a5d0a6460c77e93813ab89303/joss/timings.txt)

> ❯ hyperfine --warmup 3 -i 'find src -type f -name "*.f90" | xargs -I {} flint lint -r fortran_rc_default.yaml {}'
>
> — [github.com/PlasmaFAIR/fortitude/blob/7c25b0abd6ee8e2a5d0a6460c77e93…](https://github.com/PlasmaFAIR/fortitude/blob/7c25b0abd6ee8e2a5d0a6460c77e93813ab89303/joss/timings.txt)

> Time (mean ± σ):     12.915 s ±  0.058 s    [User: 11.952 s, System: 0.946 s]
>
> — [github.com/PlasmaFAIR/fortitude/blob/7c25b0abd6ee8e2a5d0a6460c77e93…](https://github.com/PlasmaFAIR/fortitude/blob/7c25b0abd6ee8e2a5d0a6460c77e93813ab89303/joss/timings.txt)

> ❯ hyperfine --warmup 3 -i 'stylist -configuration stylist.py -style simple src'
>
> — [github.com/PlasmaFAIR/fortitude/blob/7c25b0abd6ee8e2a5d0a6460c77e93…](https://github.com/PlasmaFAIR/fortitude/blob/7c25b0abd6ee8e2a5d0a6460c77e93813ab89303/joss/timings.txt)

> Time (mean ± σ):     14.830 s ±  0.137 s    [User: 14.416 s, System: 0.393 s]
>
> — [github.com/PlasmaFAIR/fortitude/blob/7c25b0abd6ee8e2a5d0a6460c77e93…](https://github.com/PlasmaFAIR/fortitude/blob/7c25b0abd6ee8e2a5d0a6460c77e93813ab89303/joss/timings.txt)

> ❯ hyperfine --warmup 3 -i 'find src -type f -name "*.f90" | xargs -I {} ../camfort/camfort basic-checks {} '
>
> — [github.com/PlasmaFAIR/fortitude/blob/7c25b0abd6ee8e2a5d0a6460c77e93…](https://github.com/PlasmaFAIR/fortitude/blob/7c25b0abd6ee8e2a5d0a6460c77e93813ab89303/joss/timings.txt)

> Time (mean ± σ):     25.135 s ±  0.201 s    [User: 34.791 s, System: 48.780 s]
>
> — [github.com/PlasmaFAIR/fortitude/blob/7c25b0abd6ee8e2a5d0a6460c77e93…](https://github.com/PlasmaFAIR/fortitude/blob/7c25b0abd6ee8e2a5d0a6460c77e93813ab89303/joss/timings.txt)

> - Fortitude v0.9.0: Activated all 102 rules. - Stylist v0.5.dev (latest on GitHub): Activated all 11 rules. - CamFort v1.3.dev (latest on GitHub): Activated the 5 rules in the   `basic-checks` command. - Flint v0.7.1: Activated the default set of 38 rules. One file had to be   excluded due to a parse error.
>
> — [github.com/PlasmaFAIR/fortitude/blob/7c25b0abd6ee8e2a5d0a6460c77e93…](https://github.com/PlasmaFAIR/fortitude/blob/7c25b0abd6ee8e2a5d0a6460c77e93813ab89303/joss/paper.md)

> the tests were run on a simple laptop featuring a 4-core 11th generation Intel i5 CPU running at 2.60GHz. Despite implementing many more checks than the alternatives, Fortitude was found to run over 25 times more quickly than its fastest competitor.
>
> — [github.com/PlasmaFAIR/fortitude/blob/7c25b0abd6ee8e2a5d0a6460c77e93…](https://github.com/PlasmaFAIR/fortitude/blob/7c25b0abd6ee8e2a5d0a6460c77e93813ab89303/joss/paper.md)

</details>
