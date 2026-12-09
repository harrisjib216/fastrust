# git-lazy-mount (FUSE-mounted lazy git checkout)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Version control](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> FUSE-mounted lazy git checkout for agent microVMs: ready 3x sooner than a shallow clone across 20 repos, but not compared with git partial clone.

| | |
|---|---|
| **Beats** | git clone --depth 1 (shallow clone) and a full-history git clone |
| **Claimed result** | 20 repositories: ready time 268.7 s for git clone --depth 1 vs 88.7 s for lazy-mount (3.0× faster); disk 7.3 GB vs 1.3 GB; agent task: 3394.2 s vs 1322.7 s (2.57×) in the README, 2649.6 s vs 835.9 s (3.17×) on the benchmark page |
| **Workload** | Get a working copy of 20 well-known repositories (703 to 179,000 files) cold in a fresh Firecracker microVM, then run a code-search, edit, commit and push agent task on each. |
| **Metric** | time to ready working copy; disk used; total session time |
| **Hardware** | Firecracker microVMs on an unspecified KVM host |
| **OS** | Linux (FUSE) |
| **Measured** | 2026-06 |
| **Last commit** | 2026-07-03 |
| **Platforms** | Linux only (FUSE) |
| **Install** | build from the repository (git lazy-mount subcommand) |
| **Links** | [repository](https://github.com/mohsen1/git-lazy-mount) · [benchmark](https://github.com/mohsen1/git-lazy-mount/blob/ecb969a95fdfe714b69e28d3df07292f238a52fd/benchmarks/README.md) |

## Verdict

Across 20 repositories a lazy mount was ready in 88.7 s total against 268.7 s for shallow clones and used 1.3 GB against 7.3 GB. But the baseline skips git's own partial clone (--filter=blob:none or tree:0, which the tool itself builds on), the agent task searches through a Sourcegraph-backed sgrep instead of reading files, and the README and benchmark page report different agent-task runs (2.57x with 19 of 20 wins, and 3.17x with 20 of 20).

**Why tier C:** First-party; the Firecracker harness is public, but the KVM host hardware is not stated and the two published agent-task runs disagree.

## Use it when

- Short-lived microVMs that run a coding agent against a large repository and touch few files

## Skip it when

- Workloads that read most files (rg, builds of the whole tree): they fetch everything anyway
- macOS or Windows

## How it is fast

Mounts a tree:0 partial clone through FUSE and fetches file contents only when they are read, so start-up downloads commits and trees, not blobs.

## What it costs

- Network fetch on first read of each file; needs FUSE

## Problems with the evidence

- No comparison with git clone --filter=blob:none or tree:0
- Two published agent-task runs disagree
- Agent searches use a Sourcegraph-backed index, not local reads

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> Across **20 repositories** — `facebook/react` to the 179k-file LLVM tree —
>
> — [github.com/mohsen1/git-lazy-mount/blob/ecb969a95fdfe714b69e28d3df07…](https://github.com/mohsen1/git-lazy-mount/blob/ecb969a95fdfe714b69e28d3df07292f238a52fd/README.md)

> Ready time is **268.7 s** for shallow clone vs **88.7 s** for lazy-mount (3.0× faster)
>
> — [github.com/mohsen1/git-lazy-mount/blob/ecb969a95fdfe714b69e28d3df07…](https://github.com/mohsen1/git-lazy-mount/blob/ecb969a95fdfe714b69e28d3df07292f238a52fd/README.md)

> `git clone --depth 1` totals **7.3 GB** vs **1.3 GB of lazy mounts (5.5× less)**.
>
> — [github.com/mohsen1/git-lazy-mount/blob/ecb969a95fdfe714b69e28d3df07…](https://github.com/mohsen1/git-lazy-mount/blob/ecb969a95fdfe714b69e28d3df07292f238a52fd/README.md)

> full clone+agent totaled **3394.2 s** vs **1322.7 s** for lazy mount+agent (**2.57× faster**)
>
> — [github.com/mohsen1/git-lazy-mount/blob/ecb969a95fdfe714b69e28d3df07…](https://github.com/mohsen1/git-lazy-mount/blob/ecb969a95fdfe714b69e28d3df07292f238a52fd/README.md)

> Full clone+agent time totaled **2649.6 s** vs **835.9 s** for lazy mount+agent, saving **1813.7 s** overall (**3.17× faster**).
>
> — [github.com/mohsen1/git-lazy-mount/blob/ecb969a95fdfe714b69e28d3df07…](https://github.com/mohsen1/git-lazy-mount/blob/ecb969a95fdfe714b69e28d3df07292f238a52fd/benchmarks/README.md)

> `git clone --depth 1` is the fastest ordinary clone baseline and drops history;
>
> — [github.com/mohsen1/git-lazy-mount/blob/ecb969a95fdfe714b69e28d3df07…](https://github.com/mohsen1/git-lazy-mount/blob/ecb969a95fdfe714b69e28d3df07292f238a52fd/benchmarks/README.md)

> Each repo runs cold in a fresh Firecracker microVM on a KVM host
>
> — [github.com/mohsen1/git-lazy-mount/blob/ecb969a95fdfe714b69e28d3df07…](https://github.com/mohsen1/git-lazy-mount/blob/ecb969a95fdfe714b69e28d3df07292f238a52fd/benchmarks/README.md)

</details>
