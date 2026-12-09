# acme-disk-use (cached disk-usage scanner, against du)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> du replacement that caches per-directory totals: repeat scans of unchanged trees return in milliseconds, first scans run at du speed.

| | |
|---|---|
| **Beats** | du -sb (GNU) or du -sk (macOS) over the same tree |
| **Claimed result** | ~220,000 files: warm cache 36.06 ms vs cold cache 4459.78 ms vs du 4861.26 ms; README: warm cache ~135x faster than du, and ~10x on typical workloads |
| **Workload** | Total size of a generated nested tree of 222,220 files (about 910 MB), rescanned without changes |
| **Metric** | wall time (average of 5 runs) |
| **Last commit** | 2026-02-13 |
| **Platforms** | Linux and macOS |
| **Install** | cargo install acme-disk-use |
| **Links** | [repository](https://github.com/blackwhitehere/acme-disk-use) · [documentation](https://docs.rs/acme-disk-use) · [benchmark](https://github.com/blackwhitehere/acme-disk-use/blob/6d190c2ac090e4fe934cb87a3b42630aea8147dd/README.md) |

## Verdict

The '~135x faster than du' compares a run answered from acme-disk-use's own cache (36 ms) with a full du traversal (4,861 ms) of 222,220 files; on a first scan it took 4,460 ms, about 1.09x faster than du (derived from page data). The cached answer is only valid because it trusts directory mtimes, which change when entries are added or removed but not when an existing file grows in place, so the speedup depends on the append-only, immutable-file workloads the tool is designed for.

**Why tier C:** First-party; the benchmark script and its raw JSON results (5 runs per method) are in the repository, but the machine, OS and filesystem are not stated.

## Use it when

- Repeatedly measuring large trees of write-once files (data lakes, log or artifact directories) that only grow by new files and directories

## Skip it when

- Trees where files are modified or truncated in place, since directory mtimes do not change and cached totals go stale
- One-off scans, where it is about as fast as du

## How it is fast

It stores each directory's total and mtime in a binary cache and, on later runs, only re-walks directories whose mtime changed or that gained subdirectories, reusing cached totals for the rest.

## What it costs

- Keeps a cache file under ~/.cache that can be stale for in-place modifications

## Problems with the evidence

- Headline compares a cache hit with a full traversal
- No hardware or filesystem stated

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> | **Rust (Warm Cache)** | **36.06** | Instant result from cache | | Rust (Cold Cache) | 4459.78 | Initial scan + cache write | | du | 4861.26 | Standard traversal |
>
> — [github.com/blackwhitehere/acme-disk-use/blob/6d190c2ac090e4fe934cb8…](https://github.com/blackwhitehere/acme-disk-use/blob/6d190c2ac090e4fe934cb87a3b42630aea8147dd/README.md)

> > Note: Rust (warm cache) is **~135x faster** than `du` in this scenario.
>
> — [github.com/blackwhitehere/acme-disk-use/blob/6d190c2ac090e4fe934cb8…](https://github.com/blackwhitehere/acme-disk-use/blob/6d190c2ac090e4fe934cb87a3b42630aea8147dd/README.md)

> The result: `acme-disk-use` with a warm cache is **~10x faster** than `du` on typical workloads
>
> — [github.com/blackwhitehere/acme-disk-use/blob/6d190c2ac090e4fe934cb8…](https://github.com/blackwhitehere/acme-disk-use/blob/6d190c2ac090e4fe934cb87a3b42630aea8147dd/README.md)

> Performance comparison scanning ~220,000 files (nested directory structure):
>
> — [github.com/blackwhitehere/acme-disk-use/blob/6d190c2ac090e4fe934cb8…](https://github.com/blackwhitehere/acme-disk-use/blob/6d190c2ac090e4fe934cb87a3b42630aea8147dd/README.md)

> **Smart Invalidation**: On subsequent runs, checks each directory's modification time (mtime) and presence of new subdirectories to identify what has changed
>
> — [github.com/blackwhitehere/acme-disk-use/blob/6d190c2ac090e4fe934cb8…](https://github.com/blackwhitehere/acme-disk-use/blob/6d190c2ac090e4fe934cb87a3b42630aea8147dd/README.md)

> "total_files": 222220
>
> — [github.com/blackwhitehere/acme-disk-use/blob/6d190c2ac090e4fe934cb8…](https://github.com/blackwhitehere/acme-disk-use/blob/6d190c2ac090e4fe934cb87a3b42630aea8147dd/benches/benchmark_results.json)

</details>
