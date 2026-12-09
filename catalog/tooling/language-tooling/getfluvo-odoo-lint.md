# odoo-lint (odl, linter for Odoo modules)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Rust port of pylint-odoo and OCA's module checks: 0.10 s against pylint's 25.8 s on a 173-module repository.

| | |
|---|---|
| **Beats** | pylint 3.1.1 with pylint-odoo 9.1.3, run in one process as OCA's pre-commit hook runs it |
| **Claimed result** | OCA/sale-workflow 18.0: 0.10 s (one thread 0.77 s) vs 25.8 s for pylint + pylint-odoo; README: 250x faster, 30x on a single core |
| **Workload** | Linting all 173 modules of OCA/sale-workflow 18.0 (1,333 Python files; odoo-lint also checks 1,268 .po files) |
| **Metric** | wall time (median of 5) |
| **Hardware** | 28-thread x86-64 machine |
| **OS** | Linux |
| **Measured** | 2026-10-08 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Linux, macOS, Windows (PyPI wheels as odoo-linter) |
| **Install** | cargo install odoo-lint (or uv tool install odoo-linter) |
| **Links** | [repository](https://github.com/GetFluvo/odoo-lint) · [documentation](https://odoo-lint.readthedocs.io/) · [benchmark](https://github.com/GetFluvo/odoo-lint/blob/519ea595d4e016425cfd55e8f03d51cb26c2acd7/docs/benchmarks.md) |

## Verdict

Linting all of OCA/sale-workflow 18.0 (173 modules, 1,333 Python files) took 0.10 s against 25.8 s for pylint with pylint-odoo, and 0.77 s with one thread (about 258x and 33x, derived from page data), while odoo-lint also checked the 1,268 .po files. As with Ruff against pylint, the comparison is a rule-for-rule port without pylint's whole-program inference. The figures are from 0.1.0-alpha.1 and were not re-measured as rules were added.

**Why tier C:** First-party; the script is public and the workload is a named public repository, but the machine is only a 28-thread x86-64 Linux box with no toolchain.

## Use it when

- Odoo projects running OCA's pylint-odoo and module checks in pre-commit or CI

## Skip it when

- You rely on pylint checks beyond the ported pylint-odoo and OCA rules

## How it is fast

Native parsing of Python, XML, CSV, .po and JavaScript files with rule checks run in parallel across files (Rayon), instead of pylint's astroid inference in one Python process.

## What it costs

- Alpha software; parity is defined by the upstream test suites

## Problems with the evidence

- Measured with 0.1.0-alpha.1 and not re-run since
- Different work on each side: odoo-lint runs more rules and file types, pylint does type inference
- Machine described only as 28-thread x86-64 Linux

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> | odoo-lint 0.1.0-alpha.1          | 0.10 s             |
>
> — [github.com/GetFluvo/odoo-lint/blob/519ea595d4e016425cfd55e8f03d51cb…](https://github.com/GetFluvo/odoo-lint/blob/519ea595d4e016425cfd55e8f03d51cb26c2acd7/docs/benchmarks.md)

> | odoo-lint, one thread            | 0.77 s             |
>
> — [github.com/GetFluvo/odoo-lint/blob/519ea595d4e016425cfd55e8f03d51cb…](https://github.com/GetFluvo/odoo-lint/blob/519ea595d4e016425cfd55e8f03d51cb26c2acd7/docs/benchmarks.md)

> | pylint 3.1.1 + pylint-odoo 9.1.3 | 25.8 s             |
>
> — [github.com/GetFluvo/odoo-lint/blob/519ea595d4e016425cfd55e8f03d51cb…](https://github.com/GetFluvo/odoo-lint/blob/519ea595d4e016425cfd55e8f03d51cb26c2acd7/docs/benchmarks.md)

> Measured on 2026-10-08 with odoo-lint 0.1.0-alpha.1, and not measured again since
>
> — [github.com/GetFluvo/odoo-lint/blob/519ea595d4e016425cfd55e8f03d51cb…](https://github.com/GetFluvo/odoo-lint/blob/519ea595d4e016425cfd55e8f03d51cb26c2acd7/docs/benchmarks.md)

> 18.0: 173 modules and 1333 Python files, measured on a 28-thread x86-64 Linux machine after one warm-up run.
>
> — [github.com/GetFluvo/odoo-lint/blob/519ea595d4e016425cfd55e8f03d51cb…](https://github.com/GetFluvo/odoo-lint/blob/519ea595d4e016425cfd55e8f03d51cb26c2acd7/docs/benchmarks.md)

> it also checks the 1268 `.po` files
>
> — [github.com/GetFluvo/odoo-lint/blob/519ea595d4e016425cfd55e8f03d51cb…](https://github.com/GetFluvo/odoo-lint/blob/519ea595d4e016425cfd55e8f03d51cb26c2acd7/docs/benchmarks.md)

> **250x faster** than pylint with pylint-odoo, and still 30x faster on a single core
>
> — [github.com/GetFluvo/odoo-lint/blob/519ea595d4e016425cfd55e8f03d51cb…](https://github.com/GetFluvo/odoo-lint/blob/519ea595d4e016425cfd55e8f03d51cb26c2acd7/README.md)

</details>
