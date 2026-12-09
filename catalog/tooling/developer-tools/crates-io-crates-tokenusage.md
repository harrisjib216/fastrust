# tokenusage (tu)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · ⚪ unknown

> Rust CLI that totals Claude Code and Codex token usage from local logs; about 23x faster than ccusage cold, with a 214x headline that depends on its own cache.

| | |
|---|---|
| **Beats** | ccusage and @ccusage/codex 18.0.8 (TypeScript, launched with bunx) |
| **Claimed result** | Apple M3 Max: Codex logs (91 JSONL files, 1.7 GB) tu 0.92s cold, 0.15s warm vs 20.76s for @ccusage/codex (22.6x, 138x); Claude logs (1 521 JSONL files, 2.2 GB) tu 0.73s cold, 0.08s warm vs 17.15s for ccusage (23.5x, 214x). |
| **Workload** | Default daily report (no date filters, online pricing, network enabled) over local Codex and Claude Code JSONL session logs; cold rebuilds tu's cache, warm is best of 5 / average of 3. |
| **Metric** | wall time per report |
| **Hardware** | Apple M3 Max |
| **OS** | macOS 15.6.1 |
| **Measured** | 2026-03 |
| **Platforms** | Distributed through crates.io, npm, PyPI and cargo-binstall |
| **Install** | cargo install tokenusage --bin tu |
| **Links** | [documentation](https://docs.rs/tokenusage) · [benchmark](https://docs.rs/crate/tokenusage/1.5.2) |

## Verdict

Cold runs, where tu rebuilds its cache, were 22.6x (Codex logs) and 23.5x (Claude logs) faster than ccusage. The headline 214x and 138x compare tu's warm runs, which read its own cache, with ccusage runs that reparse every log file each time. One developer machine and the author's own logs; the source repository is no longer public.

**Why tier C:** First-party numbers in the crate's README; machine, OS, versions and log sizes are stated, but the GitHub repository has gone private or been deleted, so the method can't be inspected or rerun from source.

## Use it when

- You run usage reports often over gigabytes of Claude Code or Codex logs

## Skip it when

- You need to audit or build from source: only the published packages remain

## How it is fast

A native binary scans the JSONL session files in parallel and caches parsed results, so warm reports only read what changed; ccusage is a TypeScript tool started through bunx that reparses every file on each run.

## What it costs

- Keeps an on-disk cache alongside the logs

## Problems with the evidence

- The 138x and 214x figures compare a cached tu run with an uncached ccusage run
- ccusage's time includes launching through bunx
- Single machine and the author's own logs; tu 1.2.6 was measured, several releases older than the current 1.5.2

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-08</summary>

> 214x faster than ccusage (Rust + parallel scan + cache)
>
> — [docs.rs/crate/tokenusage/1.5.2](https://docs.rs/crate/tokenusage/1.5.2)

> Machine: Apple M3 Max, macOS 15.6.1
>
> — [docs.rs/crate/tokenusage/1.5.2](https://docs.rs/crate/tokenusage/1.5.2)

> Codex — 91 JSONL files, 1.7 GB
>
> — [docs.rs/crate/tokenusage/1.5.2](https://docs.rs/crate/tokenusage/1.5.2)

> Cold (rebuild cache) 0.92s 20.76s 22.6x
>
> — [docs.rs/crate/tokenusage/1.5.2](https://docs.rs/crate/tokenusage/1.5.2)

> Warm (best of 5 / avg of 3) 0.15s 20.76s 138x
>
> — [docs.rs/crate/tokenusage/1.5.2](https://docs.rs/crate/tokenusage/1.5.2)

> Claude — 1 521 JSONL files, 2.2 GB
>
> — [docs.rs/crate/tokenusage/1.5.2](https://docs.rs/crate/tokenusage/1.5.2)

> Cold (rebuild cache) 0.73s 17.15s 23.5x
>
> — [docs.rs/crate/tokenusage/1.5.2](https://docs.rs/crate/tokenusage/1.5.2)

> Warm (best of 5 / avg of 3) 0.08s 17.15s 214x
>
> — [docs.rs/crate/tokenusage/1.5.2](https://docs.rs/crate/tokenusage/1.5.2)

</details>
