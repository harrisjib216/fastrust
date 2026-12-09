# Qryon (formerly rust-monorepo-analyzer; static security scanner, against Semgrep)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Security scanning and forensics](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (tree-sitter)` · `MIT OR Apache-2.0` · 🟡 stale

> Rust security scanner compiling Semgrep-style rules to native matchers; its 10x over Semgrep is one unnamed repository with a quarter of the rules.

| | |
|---|---|
| **Beats** | Semgrep OSS (semgrep --config auto) |
| **Claimed result** | 500K LOC monorepo: Qryon 23 seconds vs Semgrep 4 minutes 12 seconds; README table 1M lines 45s vs 8+ min. Headline: Qryon is 10x faster |
| **Workload** | Scanning a 500K-line monorepo for security issues with each tool's default rule set |
| **Metric** | wall time per scan (hyperfine) |
| **Last commit** | 2026-02-12 |
| **Platforms** | Linux, macOS and Windows (npm-distributed binary or cargo install) |
| **Install** | cargo install rma-cli |
| **Links** | [repository](https://github.com/bumahkib7/qryon) · [benchmark](https://github.com/bumahkib7/qryon/blob/227241f2e0f8b256787d2b08b603287175d7ecda/README.md) |

## Verdict

The only measurement is one unnamed 500K-line monorepo scanned in 23 seconds against 4 minutes 12 seconds for Semgrep (about 11x, derived from page data), with no hardware, versions or finding counts. The two tools did not run the same rules: Semgrep's --config auto pulls registry rules over the network, and the README's own table lists 647+ Qryon rules against 2500+ for Semgrep. Semgrep's engine is compiled OCaml, so 'no interpreter overhead' is not the explanation offered by the evidence.

**Why tier C:** First-party single anecdote with the hyperfine command shown but no repository, machine or rule-parity details.

## Use it when

- Fast local security scans in CI where its 647+ bundled rules cover your languages

## Skip it when

- You depend on Semgrep's wider registry or custom rule authoring workflow
- You need audited, reproducible detection coverage comparisons

## How it is fast

Semgrep YAML rules are compiled into Rust matchers at build time and run over tree-sitter syntax trees in parallel, so there is no rule parsing or pattern compilation at scan time.

## What it costs

- Fewer rules than Semgrep's registry (647+ vs 2500+)

## Problems with the evidence

- No rule-parity or findings comparison with Semgrep
- Semgrep timed with --config auto, which fetches rules over the network

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> **Qryon is 10x faster** because it compiles Semgrep rules to native Rust matchers at build time - no interpreter overhead.
>
> — [github.com/bumahkib7/qryon/blob/227241f2e0f8b256787d2b08b603287175d…](https://github.com/bumahkib7/qryon/blob/227241f2e0f8b256787d2b08b603287175d7ecda/README.md)

> hyperfine 'qryon scan /path/to/repo' 'semgrep --config auto /path/to/repo'
>
> — [github.com/bumahkib7/qryon/blob/227241f2e0f8b256787d2b08b603287175d…](https://github.com/bumahkib7/qryon/blob/227241f2e0f8b256787d2b08b603287175d7ecda/README.md)

> On a 500K LOC monorepo: - **Qryon**: 23 seconds - **Semgrep**: 4 minutes 12 seconds
>
> — [github.com/bumahkib7/qryon/blob/227241f2e0f8b256787d2b08b603287175d…](https://github.com/bumahkib7/qryon/blob/227241f2e0f8b256787d2b08b603287175d7ecda/README.md)

> | **Scan 1M lines** | 45s | 8+ min | 15+ min |
>
> — [github.com/bumahkib7/qryon/blob/227241f2e0f8b256787d2b08b603287175d…](https://github.com/bumahkib7/qryon/blob/227241f2e0f8b256787d2b08b603287175d7ecda/README.md)

> | **Rules** | 647+ | 2500+ | Varies |
>
> — [github.com/bumahkib7/qryon/blob/227241f2e0f8b256787d2b08b603287175d…](https://github.com/bumahkib7/qryon/blob/227241f2e0f8b256787d2b08b603287175d7ecda/README.md)

</details>
