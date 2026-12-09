# foxguard (static security scanner)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Security scanning and forensics](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Rust security scanner with tree-sitter rules and a Semgrep-compatible YAML bridge, 5-22x faster than Semgrep in a comparison that uses different rule sets.

| | |
|---|---|
| **Beats** | Semgrep with --config auto (its registry rule set), single timed run including startup |
| **Claimed result** | express (15K JS) 0.28s vs 6.09s (22x); flask (14K Py) 0.33s vs 6.51s (20x); gin (18K Go) 0.50s vs 4.95s (10x); sentry (1.3M Py) 35s vs 194s (5x) |
| **Workload** | Scan four open-source repositories (express, flask, gin, sentry) with each tool's own default rules |
| **Metric** | wall time of one scan including startup |
| **Measured** | 2026-09 |
| **Last commit** | 2026-12-07 |
| **Platforms** | Linux, macOS, Windows release binaries |
| **Install** | cargo install foxguard, or the 0security installer |
| **Links** | [repository](https://github.com/0sec-labs/foxguard) · [documentation](https://foxguard.dev) · [benchmark](https://github.com/0sec-labs/foxguard/blob/8c7c843ecf89eb6f040d2c989d24a77133eee0f1/README.md#benchmarks) |

## Verdict

The README's 5x-22x figures come from the benchmark's default mode, which the project itself calls 'a product comparison, not a same-rules comparison': foxguard runs its 200+ built-in rules while Semgrep runs --config auto, which pulls its rule set from the Semgrep registry (the project notes first and second runs differ materially) and reports different findings. The script times one run per tool with startup included, and the README table states no machine or Semgrep version. A same-rules 'compat' mode exists in the harness, but no results from it are published.

**Why tier C:** First-party with a public script, but no hardware, OS or tool versions are published with the table, and the headline mode compares different rule sets.

## Use it when

- You want a fast local or pre-commit security scan with built-in rules
- You want to run existing Semgrep YAML rules without the Semgrep runtime

## Skip it when

- You need Semgrep's full rule registry semantics or its Pro engine findings
- You need a measured same-rules speed comparison before switching

## How it is fast

A single native binary parses source with tree-sitter and runs compiled built-in rules in parallel, with no Python startup and no rule download from a registry.

## What it costs

- Smaller and different rule coverage than the Semgrep registry

## Problems with the evidence

- Default-mode timings compare foxguard's built-in rules with Semgrep's auto rules, so the work and findings differ
- Semgrep --config auto resolves its registry rules at run time; the project notes that first and second runs differ materially, and the README doesn't say which was timed
- One run per tool; no hardware, OS or Semgrep version given with the README table

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> | express | 15K JS | 0.28s | 6.09s | **22x** | | flask | 14K Py | 0.33s | 6.51s | **20x** | | gin | 18K Go | 0.50s | 4.95s | **10x** | | sentry | 1.3M Py | 35s | 194s | **5x** |
>
> — [github.com/0sec-labs/foxguard/blob/8c7c843ecf89eb6f040d2c989d24a771…](https://github.com/0sec-labs/foxguard/blob/8c7c843ecf89eb6f040d2c989d24a77133eee0f1/README.md)

> - `default` mode is a product comparison, not a same-rules comparison
>
> — [github.com/0sec-labs/foxguard/blob/8c7c843ecf89eb6f040d2c989d24a771…](https://github.com/0sec-labs/foxguard/blob/8c7c843ecf89eb6f040d2c989d24a77133eee0f1/benchmarks/README.md)

> foxguard built-in rules vs Semgrep/OpenGrep `auto`
>
> — [github.com/0sec-labs/foxguard/blob/8c7c843ecf89eb6f040d2c989d24a771…](https://github.com/0sec-labs/foxguard/blob/8c7c843ecf89eb6f040d2c989d24a77133eee0f1/benchmarks/README.md)

> - Timing includes startup overhead
>
> — [github.com/0sec-labs/foxguard/blob/8c7c843ecf89eb6f040d2c989d24a771…](https://github.com/0sec-labs/foxguard/blob/8c7c843ecf89eb6f040d2c989d24a77133eee0f1/benchmarks/README.md)

> > Status: 2026-09-14. Living document.
>
> — [github.com/0sec-labs/foxguard/blob/8c7c843ecf89eb6f040d2c989d24a771…](https://github.com/0sec-labs/foxguard/blob/8c7c843ecf89eb6f040d2c989d24a77133eee0f1/benchmarks/README.md)

> first run vs. second run of `--config auto` has materially different timings
>
> — [github.com/0sec-labs/foxguard/blob/8c7c843ecf89eb6f040d2c989d24a771…](https://github.com/0sec-labs/foxguard/blob/8c7c843ecf89eb6f040d2c989d24a77133eee0f1/benchmarks/README.md)

> sem_output=$($SEMGREP_BIN --config auto --json --quiet "$repo_path" 2>/dev/null || true)
>
> — [github.com/0sec-labs/foxguard/blob/8c7c843ecf89eb6f040d2c989d24a771…](https://github.com/0sec-labs/foxguard/blob/8c7c843ecf89eb6f040d2c989d24a77133eee0f1/benchmarks/run.sh)

</details>
