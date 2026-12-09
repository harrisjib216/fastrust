# minifind (find reimplementation, against GNU find)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Minimal parallel find: lists a warm Linux kernel tree 3.5x faster than GNU find on 8 threads, mostly from parallelism.

| | |
|---|---|
| **Beats** | GNU find listing every entry of the same tree, run as a subprocess |
| **Claimed result** | Linux kernel tree, warm cache: minifind 26.702 ms vs find 92.998 ms (about 3.5× faster) |
| **Workload** | Listing all 100,871 entries (6,201 directories) of a shallow Linux kernel clone with default options, warm page cache |
| **Metric** | time per run (Criterion, 100 samples, including process start) |
| **Hardware** | Intel Xeon E5-1630 v3 @ 3.70 GHz (4 cores / 8 threads), 48 GB RAM |
| **OS** | Linux |
| **Last commit** | 2026-10-10 |
| **Platforms** | Linux, macOS, BSD, Windows |
| **Install** | cargo install minifind |
| **Links** | [repository](https://github.com/dkorunic/minifind) · [documentation](https://docs.rs/crate/minifind) · [benchmark](https://github.com/dkorunic/minifind/blob/57aa7099945cc3e920217bcba7b0bda7cd8ba66d/README.md) |

## Verdict

Walking a Linux kernel checkout (100,871 entries) with a warm page cache, minifind took 26.702 ms against GNU find's 92.998 ms over 100 Criterion samples on a 4-core/8-thread Xeon, about 3.5x, with both tools spawned as subprocesses and their output captured. The README attributes most of the gap to parallel traversal (GNU find is single-threaded) and says it shrinks toward parity on 1-2 cores and on a cold cache; it does not compare against fd or other parallel walkers.

**Why tier A:** First-party, but the Criterion harness (benches/walk.rs) clones the dataset itself and is public, and the CPU, dataset and cache state are stated; the find version and rustc version are not.

## Use it when

- Scripted listings of large warm directory trees on multi-core machines
- You want find-like flags without fd's gitignore semantics

## Skip it when

- Single-core hosts or cold-cache spinning disks, where the README expects near parity
- You need find's full expression language (-exec, boolean operators)

## How it is fast

A work-stealing walker with one worker per core reads directories with raw getdents64, filters on d_type without extra stat calls, and streams batched output to a dedicated writer thread; uses mimalloc.

## What it costs

- Output order is not deterministic across runs

## Problems with the evidence

- Most of the gain is parallelism
- Warm cache only
- No comparison with fd

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> Hardware: 4-core / 8-thread Intel Xeon E5-1630 v3 @ 3.70 GHz, 48 GB RAM.
>
> — [github.com/dkorunic/minifind/blob/57aa7099945cc3e920217bcba7b0bda7c…](https://github.com/dkorunic/minifind/blob/57aa7099945cc3e920217bcba7b0bda7cd8ba66d/README.md)

> over a shallow clone of the mainline Linux kernel tree (100,871 entries across 6,201 directories, ~2.1 GB) with a warm page cache. Both `minifind` (defaults) and GNU `find` run as subprocesses, so each pays process-startup cost; output is discarded for both. 100 samples each:
>
> — [github.com/dkorunic/minifind/blob/57aa7099945cc3e920217bcba7b0bda7c…](https://github.com/dkorunic/minifind/blob/57aa7099945cc3e920217bcba7b0bda7cd8ba66d/README.md)

> walk_linux_kernel/minifind   time: [26.634 ms 26.702 ms 26.779 ms] walk_linux_kernel/find       time: [92.463 ms 92.998 ms 93.565 ms]
>
> — [github.com/dkorunic/minifind/blob/57aa7099945cc3e920217bcba7b0bda7c…](https://github.com/dkorunic/minifind/blob/57aa7099945cc3e920217bcba7b0bda7cd8ba66d/README.md)

> So `minifind` walks the tree in **~26.7 ms vs ~93.0 ms — about 3.5× faster**
>
> — [github.com/dkorunic/minifind/blob/57aa7099945cc3e920217bcba7b0bda7c…](https://github.com/dkorunic/minifind/blob/57aa7099945cc3e920217bcba7b0bda7cd8ba66d/README.md)

> GNU `find` walks on a single thread; `minifind`   fans out across all cores with its own work-stealing walker (one worker per   core, minus one thread reserved for output), overlapping directory reads. On   this 8-thread machine that accounts for most of the gap — the advantage   scales with core count and shrinks toward parity on a 1–2 core host.
>
> — [github.com/dkorunic/minifind/blob/57aa7099945cc3e920217bcba7b0bda7c…](https://github.com/dkorunic/minifind/blob/57aa7099945cc3e920217bcba7b0bda7cd8ba66d/README.md)

> Command::new("find").arg(root).output().expect("failed to spawn find");
>
> — [github.com/dkorunic/minifind/blob/57aa7099945cc3e920217bcba7b0bda7c…](https://github.com/dkorunic/minifind/blob/57aa7099945cc3e920217bcba7b0bda7cd8ba66d/benches/walk.rs)

</details>
