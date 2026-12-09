# Graphicle (Rust port of Graphify)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Rust port of the Graphify code-graph tool for coding agents, plus memory; builds and updates the Kubernetes graph about 6-10x faster.

| | |
|---|---|
| **Beats** | Graphify 0.9.108 (Python, the graphifyy wheel from PyPI), the code-graph tool for coding agents whose engine Graphicle ports |
| **Claimed result** | Kubernetes code-only graph, one run each, Graphicle vs Graphify: first build 199.7 s vs 1,991.1 s; median update after a commit 269.5 s vs 1,673.8 s; second update with nothing changed 20.7 s vs 527.7 s. Earlier survey of 13 repositories against Graphify 0.9.91: 3.0 to 22.7 times less time in all 39 measurements |
| **Workload** | Extracting a code-only graph of Kubernetes v1.37.1 into a fresh output folder, then updating it after each of the preceding commits; both programs limited to a 1 GiB graph, Graphify with 4 workers. |
| **Metric** | time (wall clock) |
| **Hardware** | Serverless Linux machine with 4 vCPUs (Intel Xeon) and 15 GB (Kubernetes run); one node with two Xeon Platinum 8480C, 3 CPUs used (13-repository survey) |
| **OS** | Linux |
| **Measured** | 2026-11-13 |
| **Last commit** | 2026-12-09 |
| **Platforms** | macOS, Linux, Windows (preview) |
| **Install** | brew install graphicle-ai/tap/graphicle |
| **Links** | [repository](https://github.com/graphicle-ai/graphicle) · [benchmark](https://github.com/graphicle-ai/graphicle/blob/98523a9b49b43fb13ef6362dde6d8e6175a4a0a8/docs/benchmarks.md) |

## Verdict

On Kubernetes, building the same 437,234-node graph takes 199.7 s against 1,991.1 s (about 10x), and incremental updates are about 6x faster; an earlier 13-repository survey found 3.0 to 22.7 times less time in all 39 measurements. Peak memory is not lower.

**Why tier C:** First-party, with programs, versions, machine, repository commits and commands described; the Kubernetes comparison is one run of each operation and was not registered beforehand.

## Use it when

- Keeping a code graph of a large repository current after every commit for a coding agent
- You already use Graphify and want the same graph faster (it has a migration guide)

## Skip it when

- Memory is the constraint: Graphicle peaked at 3.0-7.3 GB against Graphify largest process at 2.8-6.9 GB in the Kubernetes run
- You need Graphify-identical community grouping (22,325 vs 22,474 communities on the same graph)

## How it is fast

Parsing and graph building run on threads in one native process instead of Python worker processes, and an update with nothing changed skips the rebuild (21 s against 8 min 48 s on Kubernetes).

## What it costs

- A separate port that has to follow Graphify releases
- Higher peak memory in one process

## Problems with the evidence

- First-party; one run per operation on Kubernetes, not registered before it was measured
- Graphify updates after commits 5 to 10 were not measured because the run hit its 4-hour limit
- The 13-repository survey used a pre-release build whose graphs differed slightly from Graphify 0.9.91

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> | First build (extract, code only) | 199.7 s | 1,991.1 s |
>
> — [github.com/graphicle-ai/graphicle/blob/98523a9b49b43fb13ef6362dde6d…](https://github.com/graphicle-ai/graphicle/blob/98523a9b49b43fb13ef6362dde6d8e6175a4a0a8/docs/benchmarks.md)

> | Second update, nothing changed | 20.7 s | 527.7 s |
>
> — [github.com/graphicle-ai/graphicle/blob/98523a9b49b43fb13ef6362dde6d…](https://github.com/graphicle-ai/graphicle/blob/98523a9b49b43fb13ef6362dde6d8e6175a4a0a8/docs/benchmarks.md)

> Over the four commits both programs ran, the median update took 269.5 s for Graphicle and 1,673.8 s for Graphify.
>
> — [github.com/graphicle-ai/graphicle/blob/98523a9b49b43fb13ef6362dde6d…](https://github.com/graphicle-ai/graphicle/blob/98523a9b49b43fb13ef6362dde6d8e6175a4a0a8/docs/benchmarks.md)

> **Machine.** One serverless Linux machine with 4 vCPUs (Intel Xeon, x86-64) and 15 GB of memory
>
> — [github.com/graphicle-ai/graphicle/blob/98523a9b49b43fb13ef6362dde6d…](https://github.com/graphicle-ai/graphicle/blob/98523a9b49b43fb13ef6362dde6d8e6175a4a0a8/docs/benchmarks.md)

> repositories are the 13 registered for the survey above
>
> — [github.com/graphicle-ai/graphicle/blob/98523a9b49b43fb13ef6362dde6d…](https://github.com/graphicle-ai/graphicle/blob/98523a9b49b43fb13ef6362dde6d8e6175a4a0a8/docs/benchmarks.md)

> - **Less time in all 39 measurements**, 3.0 to 22.7 times less
>
> — [github.com/graphicle-ai/graphicle/blob/98523a9b49b43fb13ef6362dde6d…](https://github.com/graphicle-ai/graphicle/blob/98523a9b49b43fb13ef6362dde6d8e6175a4a0a8/docs/benchmarks.md)

> the largest Graphify process peaked at 2.8 GB in the first build and 6.7 to 6.9 GB in the updates after commits, against Graphicle's 3.0 GB and 7.2 to 7.3 GB.
>
> — [github.com/graphicle-ai/graphicle/blob/98523a9b49b43fb13ef6362dde6d…](https://github.com/graphicle-ai/graphicle/blob/98523a9b49b43fb13ef6362dde6d8e6175a4a0a8/docs/benchmarks.md)

</details>
