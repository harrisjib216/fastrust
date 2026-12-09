# rustledger (Beancount-compatible plain-text accounting, against Beancount 3)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Plain-text accounting](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `GPL-3.0-only` · 🟢 active

> Beancount-compatible ledger engine in Rust: about 45-130x faster than Beancount 3 and 16-33x faster than hledger on hledger's own benchmark journals, with identical balances.

| | |
|---|---|
| **Beats** | Beancount 3.2.3 (Python 3.11, pip-installed), the tool rustledger is a drop-in replacement for; hledger 2.0, Ledger 3.4.1 and Tackler 26.10.1 alongside |
| **Claimed result** | 100K-transaction flat balance, first run: rustledger 0.13s vs Beancount 3 10s vs hledger 2.4s; 1M: 0.78s vs 103s vs 26s. Check at 100K: 0.11s vs 8.1s. Docs: 16-33x hledger and 45-132x Beancount on the balance report; 44-143x Beancount on the beancount-native shape; booking-method check 60-67x Beancount |
| **Workload** | hledger's generatejournal synthetic journals (10K, 100K, 1M two-posting transactions over 1000 accounts and 26 commodities) converted to beancount syntax, plus a beancount-native ledger with lots, metadata, balance assertions and prices, and a lot-heavy booking ledger; flat balance, print, register and check, one report per process |
| **Metric** | wall time (hyperfine mean; single run at 1M) and peak RSS |
| **Hardware** | GitHub ubuntu-latest runner, 4 vCPUs, 16 GB (AMD EPYC 9V45 for the 10K/100K run) |
| **OS** | Ubuntu 26.04 |
| **Toolchain** | rustledger built as released (fat LTO, mimalloc, PGO); Beancount 3.2.3 on Python 3.11; hledger 2.0; Ledger 3.4.1; Tackler 26.10.1; hyperfine 2.0.0 |
| **Measured** | 2026-12-05 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Linux, macOS, Windows (CLI binaries); also an LSP server and WASM build |
| **Install** | cargo install rustledger (provides rledger and bean-* compatible commands) |
| **Links** | [repository](https://github.com/rustledger/rustledger) · [documentation](https://docs.rs/rustledger-core) · [benchmark](https://github.com/rustledger/rustledger/blob/56e12a9f96fd1763fdb64300d1b64152b000f4c2/docs/reference/performance.md) |

## Verdict

On hledger's own synthetic journals, timed nightly on GitHub runners with every tool version pinned and all five apps cross-checked to report identical balances, rustledger's first (uncached) run was 77x faster than Beancount 3 on a 100K-transaction balance (0.13 s vs 10 s) and 74x on check (0.11 s vs 8.1 s) (derived from page data), and the docs give 45-132x across sizes. On a Beancount-native ledger with lots, metadata and assertions the gap is 44-143x. The 'more than 10x faster' headline is, if anything, conservative.

**Why tier A:** First-party, but the harness is a public CI workflow with every competitor version pinned (install-tools.sh), the runner and CPU stated, hyperfine means reported, outputs cross-checked row by row, and the caveats (±15% shared-runner noise, Tackler doing less work, a parser fast path that suits the synthetic journal) spelled out.

## Use it when

- You keep a Beancount ledger and bean-check / bean-query / Fava reloads have become slow
- Large ledgers (100K+ transactions) or scripted checks in CI or editor save hooks

## Skip it when

- You depend on Beancount Python plugins or importers that rustledger does not reimplement
- Small personal ledgers where Beancount already answers in under a second

## How it is fast

It parses and books in native code with mimalloc and a PGO build, converts clean transactions, prices and balances straight into directives without building a syntax tree (covering 99% of the benchmark journal's entries), and keeps an optional load cache that roughly halves repeat runs.

## What it costs

- GPL-3.0-only, unlike Beancount's GPL-2.0
- Its first run at 10K uses slightly more memory than Tackler or Ledger

## Problems with the evidence

- Shared CI runners vary by about ±15% between runs
- The hledger journal shape suits rustledger's tree-less parser fast path; the docs say it covers about 83% of real ledgers in their corpus
- Times include process startup, which dominates rustledger's 10K numbers
- Tackler, the closest competitor, does deliberately less work per transaction

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> on GitHub's `ubuntu-latest` runner (Ubuntu 26.04, 4 vCPUs, 16 GB; the 10K and 100K run got an AMD EPYC 9V45), with rustledger built as the release ships it (fat LTO, mimalloc, PGO;
>
> — [github.com/rustledger/rustledger/blob/56e12a9f96fd1763fdb64300d1b64…](https://github.com/rustledger/rustledger/blob/56e12a9f96fd1763fdb64300d1b64152b000f4c2/docs/reference/performance.md)

> | rustledger | 0.02s, 54 MB | 0.13s, 147 MB | 0.78s¹, 844 MB | | Tackler | 0.03s, 43 MB | 0.18s, 152 MB | 1.2s¹, 1.1 GB | | hledger | 0.32s, 120 MB | 2.4s, 510 MB | 26s¹, 5.2 GB |
>
> — [github.com/rustledger/rustledger/blob/56e12a9f96fd1763fdb64300d1b64…](https://github.com/rustledger/rustledger/blob/56e12a9f96fd1763fdb64300d1b64152b000f4c2/docs/reference/performance.md)

> | Beancount 3 | 0.91s, 70 MB | 10s¹, 368 MB | 103s¹, 3.2 GB |
>
> — [github.com/rustledger/rustledger/blob/56e12a9f96fd1763fdb64300d1b64…](https://github.com/rustledger/rustledger/blob/56e12a9f96fd1763fdb64300d1b64152b000f4c2/docs/reference/performance.md)

> | rustledger | 0.01s, 52 MB | 0.11s, 145 MB | 0.71s¹, 859 MB |
>
> — [github.com/rustledger/rustledger/blob/56e12a9f96fd1763fdb64300d1b64…](https://github.com/rustledger/rustledger/blob/56e12a9f96fd1763fdb64300d1b64152b000f4c2/docs/reference/performance.md)

> | Beancount 3 | 0.64s, 61 MB | 8.1s¹, 360 MB | 92s¹, 3.2 GB |
>
> — [github.com/rustledger/rustledger/blob/56e12a9f96fd1763fdb64300d1b64…](https://github.com/rustledger/rustledger/blob/56e12a9f96fd1763fdb64300d1b64152b000f4c2/docs/reference/performance.md)

> rustledger's first run is 16-33x hledger on the flat balance (0.13s   against 2.4s at 100K, 0.78s against 26s at 1M) and 45-132x Beancount (10s and 103s).
>
> — [github.com/rustledger/rustledger/blob/56e12a9f96fd1763fdb64300d1b64…](https://github.com/rustledger/rustledger/blob/56e12a9f96fd1763fdb64300d1b64152b000f4c2/docs/reference/performance.md)

> rustledger's first run is 44-143x faster than Beancount's (0.14s   against 20s for a 100K balance), and cached 11-88x.
>
> — [github.com/rustledger/rustledger/blob/56e12a9f96fd1763fdb64300d1b64…](https://github.com/rustledger/rustledger/blob/56e12a9f96fd1763fdb64300d1b64152b000f4c2/docs/reference/performance.md)

> Every method takes rustledger about the same time, and Beancount 60-67x as long.
>
> — [github.com/rustledger/rustledger/blob/56e12a9f96fd1763fdb64300d1b64…](https://github.com/rustledger/rustledger/blob/56e12a9f96fd1763fdb64300d1b64152b000f4c2/docs/reference/performance.md)

> | Beancount 3 | 3.2.3, with beanquery 0.2.0 | `pip install` into a virtualenv, Python 3.11 |
>
> — [github.com/rustledger/rustledger/blob/56e12a9f96fd1763fdb64300d1b64…](https://github.com/rustledger/rustledger/blob/56e12a9f96fd1763fdb64300d1b64152b000f4c2/docs/reference/performance.md)

> **Wall clock on shared runners varies by about ±15%** from run to run.
>
> — [github.com/rustledger/rustledger/blob/56e12a9f96fd1763fdb64300d1b64…](https://github.com/rustledger/rustledger/blob/56e12a9f96fd1763fdb64300d1b64152b000f4c2/docs/reference/performance.md)

> which covers 99% of this journal's entries   and about 83% of the real ledgers in its compatibility corpus.
>
> — [github.com/rustledger/rustledger/blob/56e12a9f96fd1763fdb64300d1b64…](https://github.com/rustledger/rustledger/blob/56e12a9f96fd1763fdb64300d1b64152b000f4c2/docs/reference/performance.md)

</details>
