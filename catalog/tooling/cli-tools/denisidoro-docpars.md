# docpars (docopt parser for shell scripts)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🔴 abandoned

> Native docopt parser for shell scripts; its 5.7x lead was over the Python docopts, which has since been rewritten as a Go binary.

| | |
|---|---|
| **Beats** | docopts, the docopt helper for shell scripts, in its original Python implementation |
| **Claimed result** | naval_fate parse: docopt 39.6 ms ± 0.6 ms vs docpars 6.9 ms ± 0.6 ms; README: up to 5.7 times faster than the Python equivalent |
| **Workload** | One shell-script call parsing `naval_fate` arguments (mine remove 2 4 --moored) against its docopt usage text |
| **Metric** | Wall-clock time per invocation (hyperfine mean ± σ) |
| **Hardware** | 2018 MacBook Pro |
| **OS** | macOS (implied by the machine) |
| **Measured** | 2020 |
| **Last commit** | 2022-08-01 |
| **Platforms** | Any Rust target; ships as a ~1MB static binary |
| **Install** | cargo install docpars |
| **Links** | [repository](https://github.com/denisidoro/docpars) · [documentation](https://docs.rs/docpars) · [benchmark](https://github.com/denisidoro/docpars/blob/bc8cd345ff85910a9bc1d21f260b7c7666c99bcf/docs/benchmark.md) |

## Verdict

The benchmark parses a naval_fate usage string from a shell script with hyperfine: docpars 6.9 ms against 39.6 ms for the Python docopts, the 5.7x in the README. Almost all of that gap is starting a Python interpreter on every call. docopts itself has since been rewritten in Go as a native binary that needs no Python, so the Python baseline is gone, and no comparison against the Go version is published.

**Why tier C:** hyperfine results and the benchmark script are published with the machine named only as a 2018 MacBook Pro; first-party.

## Use it when

- Shell scripts on machines without Python that want docopt-style argument parsing

## Skip it when

- You can install the current docopts, which is now a Go binary and needs no Python
- Parsing happens once per script run, where a few milliseconds do not matter

## How it is fast

A static native binary parses the usage text and arguments and prints shell variable assignments, so each call avoids starting a Python interpreter.

## What it costs

- A less widely used reimplementation of docopt semantics

## Problems with the evidence

- The baseline is the old Python docopts; the current docopts is written in Go
- The measured gap is mostly interpreter start-up rather than parsing
- Single first-party run

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> was run on a 2018 Macbook Pro using docpars 0.2.0.
>
> — [github.com/denisidoro/docpars/blob/bc8cd345ff85910a9bc1d21f260b7c76…](https://github.com/denisidoro/docpars/blob/bc8cd345ff85910a9bc1d21f260b7c7666c99bcf/docs/benchmark.md)

> | docopt | 39.6 ms ± 0.6 ms | 38.4 ms … 41.5 ms | 66 |
>
> — [github.com/denisidoro/docpars/blob/bc8cd345ff85910a9bc1d21f260b7c76…](https://github.com/denisidoro/docpars/blob/bc8cd345ff85910a9bc1d21f260b7c7666c99bcf/docs/benchmark.md)

> | docpars | 6.9 ms ± 0.6 ms | 6.2 ms … 10.9 ms | 249 |
>
> — [github.com/denisidoro/docpars/blob/bc8cd345ff85910a9bc1d21f260b7c76…](https://github.com/denisidoro/docpars/blob/bc8cd345ff85910a9bc1d21f260b7c7666c99bcf/docs/benchmark.md)

> show that *docpars* is up to 5.7 times faster than the Python equivalent.
>
> — [github.com/denisidoro/docpars/blob/bc8cd345ff85910a9bc1d21f260b7c76…](https://github.com/denisidoro/docpars/blob/bc8cd345ff85910a9bc1d21f260b7c7666c99bcf/README.md)

> hyperfine --warmup 1 "$bin -h \"$msg\" : mine remove 2 4 --moored"
>
> — [github.com/denisidoro/docpars/blob/bc8cd345ff85910a9bc1d21f260b7c76…](https://github.com/denisidoro/docpars/blob/bc8cd345ff85910a9bc1d21f260b7c7666c99bcf/tests/benchmark.sh)

> The current version is written in [go](https://golang.org/) and is almost 100% compatible with previous Python-based `docopts`.
>
> — [github.com/docopt/docopts/blob/62aed3d4cb02f36864ace03ecb89f8a200e3…](https://github.com/docopt/docopts/blob/62aed3d4cb02f36864ace03ecb89f8a200e311ca/README.md)

> `docopts` doesn't need a python interpreter anymore, so it works on any legacy system too.
>
> — [github.com/docopt/docopts/blob/62aed3d4cb02f36864ace03ecb89f8a200e3…](https://github.com/docopt/docopts/blob/62aed3d4cb02f36864ace03ecb89f8a200e311ca/README.md)

</details>
