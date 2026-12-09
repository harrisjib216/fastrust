# project_init (pi, project scaffolding, against cookiecutter)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `BSD-3-Clause` · 🔴 abandoned

> A Rust project-scaffolding CLI with mustache templates that generated projects 31x to 48x faster than cookiecutter in its README timings.

| | |
|---|---|
| **Beats** | cookiecutter (Python project templating) |
| **Claimed result** | Time to render a template, measured with Haskell's bench: vim example plugin pi init 10.10 ms, pi new 6.672 ms, cookiecutter 317.1 ms; Rust library pi init 8.809 ms, pi new 8.653 ms, cookiecutter 316.9 ms; the README calls it 30x faster for the vim plugin. About 31x to 48x (derived from page data) |
| **Workload** | Generating a new project from a template: the sample vim plugin and a Rust library |
| **Metric** | wall-clock time per run (ms) |
| **Measured** | 2017-05 |
| **Last commit** | 2021-05-05 |
| **Platforms** | Command line on Linux, macOS and Windows |
| **Install** | cargo install project_init |
| **Links** | [repository](https://github.com/vmchale/project-init) · [documentation](https://docs.rs/crate/project_init) · [benchmark](https://github.com/vmchale/project-init/blob/722b36504c554814c3cdfe374810d789527ad872/README.md) |

## Verdict

The README's timings have pi generating a project in 7 to 10 ms against about 317 ms for cookiecutter, 31x to 48x faster, a gap far larger than any missing setup detail. Most of it is Python start-up and Jinja, and at a third of a second per project the saving rarely matters.

**Why tier C:** First-party timings taken with Haskell's bench tool, but no hardware, versions or exact commands.

## Use it when

- You script project creation in a loop or a shell hook where 300 ms per call adds up
- Logic-less templates are enough

## Skip it when

- You rely on cookiecutter's Jinja logic, hooks or its template ecosystem
- You need a maintained tool; pi's last commit was in 2021

## How it is fast

pi is a native binary that reads a small TOML template description and renders logic-less mustache templates. cookiecutter starts a Python interpreter, imports its dependencies and renders Jinja templates, which costs about 300 ms before any files are written.

## What it costs

- Mustache templates are far less expressive than Jinja
- Small template ecosystem

## Problems with the evidence

- No hardware, versions or commands given; 2017
- The gap is mostly interpreter start-up, which matters only for one-off runs

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> Benchmarks (with Haskell's [bench](https://github.com/Gabriel439/bench)):
>
> — [github.com/vmchale/project-init/blob/722b36504c554814c3cdfe374810d7…](https://github.com/vmchale/project-init/blob/722b36504c554814c3cdfe374810d789527ad872/README.md)

> | pi init | rust | 10.10 ms | 8.809 ms | | pi new | rust | 6.672 ms | 8.653 ms | | cookiecutter | python | 317.1 ms | 316.9 ms |
>
> — [github.com/vmchale/project-init/blob/722b36504c554814c3cdfe374810d7…](https://github.com/vmchale/project-init/blob/722b36504c554814c3cdfe374810d789527ad872/README.md)

> *Fast*. pi is **30x faster** than cookiecutter when rendering the sample vim     plugin template.
>
> — [github.com/vmchale/project-init/blob/722b36504c554814c3cdfe374810d7…](https://github.com/vmchale/project-init/blob/722b36504c554814c3cdfe374810d789527ad872/README.md)

> cookiecutter uses [jinja](http://jinja.pocoo.org/) templates, which are far more sophisticated.
>
> — [github.com/vmchale/project-init/blob/722b36504c554814c3cdfe374810d7…](https://github.com/vmchale/project-init/blob/722b36504c554814c3cdfe374810d789527ad872/README.md)

</details>
