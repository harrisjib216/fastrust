# Rude (Python linter for custom rules on a Rust semantic engine)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (tree-sitter and semantic engine) with rules written in Python` · `MIT` · 🟢 active

> Python linter for custom rules written in Python, about 17x faster than Flake8 on 10 rules (3.3x on a broad set) thanks to a Rust parsing and semantic core.

| | |
|---|---|
| **Beats** | Flake8 (Fixit and Ruff also shown) |
| **Claimed result** | Django, 901 files, tier 1 (10 rules), single process: Rude 0.76s vs Flake8 12.65s vs Fixit 7.38s vs Ruff 0.04s. Tier 2 (E,W,F,C): Rude 3.84s vs Flake8 12.59s |
| **Workload** | Linting the Django source tree (901 files) with equivalent rule sets, single process |
| **Metric** | Wall time, median of runs |
| **Last commit** | 2026-06-05 |
| **Platforms** | CPython wheels on PyPI |
| **Install** | uv tool install rude |
| **Links** | [repository](https://github.com/rude-dev/rude) · [documentation](https://pypi.org/project/rude/) · [benchmark](https://github.com/rude-dev/rude/blob/7182614d8780d7f90b82ac0419621baf034226ba/benches/comparative/compare.py) |

## Verdict

Linting Django's 901 files with 10 equivalent AST rules in one process takes 0.76 s against Flake8's 12.65 s (about 17x) and Fixit's 7.38 s. The project positions itself honestly against Ruff, which does the same rules in 0.04 s but cannot run custom Python rules. The gap narrows with a broad rule set: on the E,W,F,C tier Rude takes 3.84 s against Flake8's 12.59 s, about 3.3x (derived from page data). Hardware and versions are not stated on the charts.

**Why tier C:** First-party; the comparison script and rule lists are public, but the charts give no machine or tool versions.

## Use it when

- You maintain custom Flake8 plugins and want them faster, or rules Ruff cannot express

## Skip it when

- Ruff already covers your rules: it is about 19x faster than Rude

## How it is fast

Files are parsed with tree-sitter and analysed by a Rust semantic engine; Python rule code is invoked only for the node types each rule subscribes to.

## What it costs

- Custom rules use Rude's own API, not Flake8's plugin interface

## Problems with the evidence

- No hardware or versions on the published charts
- Alpha release

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> <strong>17x faster</strong> than Flake8 single-threaded.
>
> — [github.com/rude-dev/rude/blob/7182614d8780d7f90b82ac0419621baf03422…](https://github.com/rude-dev/rude/blob/7182614d8780d7f90b82ac0419621baf034226ba/README.md)

> Linting Django (901 files) -- 10 equivalent AST rules, single process
>
> — [github.com/rude-dev/rude/blob/7182614d8780d7f90b82ac0419621baf03422…](https://github.com/rude-dev/rude/blob/7182614d8780d7f90b82ac0419621baf034226ba/README.md)

> time: 0.76s; tool: Rude
>
> — [github.com/rude-dev/rude/blob/7182614d8780d7f90b82ac0419621baf03422…](https://github.com/rude-dev/rude/blob/7182614d8780d7f90b82ac0419621baf034226ba/docs/_static/benchmark-tier1.svg)

> time: 12.65s; tool: Flake8
>
> — [github.com/rude-dev/rude/blob/7182614d8780d7f90b82ac0419621baf03422…](https://github.com/rude-dev/rude/blob/7182614d8780d7f90b82ac0419621baf034226ba/docs/_static/benchmark-tier1.svg)

> time: 7.38s; tool: Fixit
>
> — [github.com/rude-dev/rude/blob/7182614d8780d7f90b82ac0419621baf03422…](https://github.com/rude-dev/rude/blob/7182614d8780d7f90b82ac0419621baf034226ba/docs/_static/benchmark-tier1.svg)

> time: 0.04s; tool: Ruff
>
> — [github.com/rude-dev/rude/blob/7182614d8780d7f90b82ac0419621baf03422…](https://github.com/rude-dev/rude/blob/7182614d8780d7f90b82ac0419621baf034226ba/docs/_static/benchmark-tier1.svg)

> time: 3.84s; tool: Rude
>
> — [github.com/rude-dev/rude/blob/7182614d8780d7f90b82ac0419621baf03422…](https://github.com/rude-dev/rude/blob/7182614d8780d7f90b82ac0419621baf034226ba/docs/_static/benchmark-tier2.svg)

> time: 12.59s; tool: Flake8
>
> — [github.com/rude-dev/rude/blob/7182614d8780d7f90b82ac0419621baf03422…](https://github.com/rude-dev/rude/blob/7182614d8780d7f90b82ac0419621baf034226ba/docs/_static/benchmark-tier2.svg)

> TIER1_RULES = "E711,E712,E721,E722,E731,E741,E401,F631,F901,C901" TIER2_RULES = "E,W,F,C"
>
> — [github.com/rude-dev/rude/blob/7182614d8780d7f90b82ac0419621baf03422…](https://github.com/rude-dev/rude/blob/7182614d8780d7f90b82ac0419621baf034226ba/benches/comparative/compare.py)

</details>
