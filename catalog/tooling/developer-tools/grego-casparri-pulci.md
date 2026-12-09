# pulci (Rust file-watching daemon that runs ruff, ty and pytest for coding agents)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust daemon with an MCP / state.json interface` · `Apache-2.0` · 🟡 stale

> A Rust watch daemon that keeps ruff/ty/pytest results warm for coding agents; ~15% faster per edit, with the 5x burst win coming from running the checks once instead of per file.

| | |
|---|---|
| **Beats** | Running ruff check, ty check and pytest directly, or prek (pre-commit-style runner) |
| **Claimed result** | Burst of 5 edits: 0.52 s vs 2.81 s manual (5.4x, manual reruns all tools after every file); single edit mean 397 ms vs 469 ms direct (~15%), p95 555 vs 542 ms; prek 630 ms (~1.6×) |
| **Workload** | Edit files in a 28-file Python fixture project, then get ruff + ty + pytest results; 50 iterations; burst = 5 files written back to back |
| **Metric** | mean and p95 wall time until results are readable, and output tokens per call |
| **Hardware** | WSL2 / Linux 6.6.114 / 9p mount (CPU not stated) |
| **OS** | Linux (WSL2) |
| **Last commit** | 2026-05-20 |
| **Platforms** | Linux, macOS and Windows |
| **Install** | pip install pulci |
| **Links** | [repository](https://github.com/grego-casparri/pulci) · [documentation](https://pypi.org/project/pulci/) · [benchmark](https://github.com/grego-casparri/pulci/blob/217db88778598ac4a39356e4e5a1bfae26dc9ddd/README.md) |

## Verdict

The 5.4x burst headline (2.81 s vs 0.52 s per 5-file burst) comes from batching, not from faster checking. In 'manual' mode, benchmarks/bench_modes.py reruns whole-project ruff, ty and pytest after each of the 5 file writes. pulci debounces them into one run, and an agent could also run the tools once after the batch. For a single edit, which is the like-for-like case, pulci averages 397 ms vs 469 ms for direct invocation (about 15% faster), with a slightly worse p95 (555 vs 542 ms), and is 1.6x faster than prek. The runs are on WSL2 over a 9p mount, and no CPU is named.

**Why tier C:** First-party, with a committed harness and fixture, but the hardware is described only as WSL2 / Linux 6.6.114 / 9p mount, and no tool versions are given.

## Use it when

- An agent edits many files in a row and would otherwise rerun the full toolchain after each

## Skip it when

- You already run checks once per batch of edits
- You want faster ruff or pytest themselves (pulci runs the same tools)

## How it is fast

A long-running daemon watches files, debounces edits into one check run, and publishes results to a state file, so callers skip process start-up and repeated runs.

## What it costs

- A background daemon per project

## Problems with the evidence

- Manual burst baseline reruns every tool after each of 5 files
- Single-edit p95 is slightly worse than direct invocation
- Measured on WSL2 over a 9p mount

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> | manual (5 separate tool invocations) | 12,040 | 2.81 | | **pulci** (one daemon read for the whole batch) | **2,337** | **0.52** |
>
> — [github.com/grego-casparri/pulci/blob/217db88778598ac4a39356e4e5a1bf…](https://github.com/grego-casparri/pulci/blob/217db88778598ac4a39356e4e5a1bfae26dc9ddd/README.md)

> That is a **5.2× token reduction and 5.4× faster** because pulci batches the changes through one debounce window and exposes the result as a single state read, while manual invocation pays the cold start per file.
>
> — [github.com/grego-casparri/pulci/blob/217db88778598ac4a39356e4e5a1bf…](https://github.com/grego-casparri/pulci/blob/217db88778598ac4a39356e4e5a1bfae26dc9ddd/README.md)

> | manual (`ruff` + `ty` + `pytest` per iteration) | 469 | 542 | 2,397 | | **pulci** (daemon warm, agent reads `state.json`) | **397** | 555 | 2,312 | | prek (`prek run --all-files` per iteration) | 630 | 1,058 | 2,491 |
>
> — [github.com/grego-casparri/pulci/blob/217db88778598ac4a39356e4e5a1bf…](https://github.com/grego-casparri/pulci/blob/217db88778598ac4a39356e4e5a1bfae26dc9ddd/README.md)

> Single-edit latency: pulci is ~15% faster than direct invocation and ~1.6× faster than prek.
>
> — [github.com/grego-casparri/pulci/blob/217db88778598ac4a39356e4e5a1bf…](https://github.com/grego-casparri/pulci/blob/217db88778598ac4a39356e4e5a1bfae26dc9ddd/README.md)

> | Mode | mean ms | p95 ms | tokens/call |
>
> — [github.com/grego-casparri/pulci/blob/217db88778598ac4a39356e4e5a1bf…](https://github.com/grego-casparri/pulci/blob/217db88778598ac4a39356e4e5a1bfae26dc9ddd/README.md)

> Tested on WSL2 / Linux 6.6.114 / 9p mount.
>
> — [github.com/grego-casparri/pulci/blob/217db88778598ac4a39356e4e5a1bf…](https://github.com/grego-casparri/pulci/blob/217db88778598ac4a39356e4e5a1bfae26dc9ddd/benchmarks/README.md)

> **28 Python files**
>
> — [github.com/grego-casparri/pulci/blob/217db88778598ac4a39356e4e5a1bf…](https://github.com/grego-casparri/pulci/blob/217db88778598ac4a39356e4e5a1bfae26dc9ddd/benchmarks/README.md)

>         for i, (f, content) in enumerate(zip(files, contents, strict=True)):             f.write_text(content + f"# burst={b} i={i}\n")             r_ruff = subprocess.run(
>
> — [github.com/grego-casparri/pulci/blob/217db88778598ac4a39356e4e5a1bf…](https://github.com/grego-casparri/pulci/blob/217db88778598ac4a39356e4e5a1bfae26dc9ddd/benchmarks/bench_modes.py)

</details>
