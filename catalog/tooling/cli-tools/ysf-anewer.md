# anewer (append-only-new-lines tool)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `GPL-3.0` · 🟢 active

> Rust rewrite of anew that keeps 64-bit line hashes instead of lines; 1.6-2.2x faster in dry runs and up to 8.7x when appending, largely from buffered writes.

| | |
|---|---|
| **Beats** | tomnomnom/anew (Go) |
| **Claimed result** | 500,000 known + 500,000 input lines on an Apple M2: 1.6 - 2.2x faster in dry runs, 4.4 - 8.7x faster in quiet append mode, 73–93% less peak memory |
| **Workload** | Read 500,000 lines from stdin, compare against a file of 500,000 known lines, and append (or, in a dry run, only print) the unseen ones |
| **Metric** | wall-clock time and peak memory |
| **Hardware** | Apple M2 |
| **Last commit** | 2026-08-31 |
| **Platforms** | Linux, macOS, Windows; static x86-64 and ARM64 release binaries |
| **Install** | cargo install anewer |
| **Links** | [repository](https://github.com/ysf/anewer) · [documentation](https://crates.io/crates/anewer) · [benchmark](https://github.com/ysf/anewer/blob/3862947c435c41072f3f87bd6436c346e69d3d91/README.md) |

## Verdict

The README reports an Apple M2 run with 500,000 known lines and 500,000 input lines: 1.6x to 2.2x faster than anew in dry runs, 4.4x to 8.7x faster in quiet append mode, with 73% to 93% less peak memory. No harness or raw timings are published. Most of the append-mode gap comes from output buffering rather than the fingerprinting the README credits: anew writes each new line to the file with its own fmt.Fprintf call on an unbuffered os.File, while anewer goes through a BufWriter. The dry-run figure is the closer like-for-like comparison.

**Why tier C:** First-party claim with the hardware and input sizes stated; no benchmark script, versions or raw numbers.

## Use it when

- Recon or log pipelines that append newly seen lines to large known-lists
- Memory-constrained boxes where anew's full-line set is too big

## Skip it when

- You cannot accept any chance of a dropped line: a 64-bit fingerprint collision would treat a new line as already seen

## How it is fast

Stores a 64-bit aHash fingerprint per known line in a HashSet with an identity hasher instead of the lines themselves, and writes output through BufWriters rather than one write call per line.

## What it costs

- Probabilistic dedup (64-bit hashes, random seed per run)
- GPL-3.0 licence

## Problems with the evidence

- No published harness or raw timings
- Append-mode gap mostly reflects anew's unbuffered per-line writes
- anew version not stated

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> Running on an Apple M2 benchmark with 500,000 known lines and 500,000 lines as input, `anewer` is 1.6 - 2.2x faster in dry runs and 4.4 - 8.7x faster in quiet append mode while using 73–93% less peak memory.
>
> — [github.com/ysf/anewer/blob/3862947c435c41072f3f87bd6436c346e69d3d91…](https://github.com/ysf/anewer/blob/3862947c435c41072f3f87bd6436c346e69d3d91/README.md)

> It uses zero-copy to store [aHash](https://github.com/tkaitchuck/aHash) fingerprints in memory instead of complete lines.
>
> — [github.com/ysf/anewer/blob/3862947c435c41072f3f87bd6436c346e69d3d91…](https://github.com/ysf/anewer/blob/3862947c435c41072f3f87bd6436c346e69d3d91/README.md)

> set: HashSet<u64, BuildHasherDefault<hasher::IdentityHasher>>,
>
> — [github.com/ysf/anewer/blob/3862947c435c41072f3f87bd6436c346e69d3d91…](https://github.com/ysf/anewer/blob/3862947c435c41072f3f87bd6436c346e69d3d91/src/filter.rs)

> self.out_file = Some(BufWriter::with_capacity(BUFSIZE, f));
>
> — [github.com/ysf/anewer/blob/3862947c435c41072f3f87bd6436c346e69d3d91…](https://github.com/ysf/anewer/blob/3862947c435c41072f3f87bd6436c346e69d3d91/src/filter.rs)

> f, err = os.OpenFile(fn, os.O_APPEND|os.O_WRONLY|os.O_CREATE, 0644)
>
> — [github.com/tomnomnom/anew/blob/d67d68db0d56469fdea7505c5a9209c0a465…](https://github.com/tomnomnom/anew/blob/d67d68db0d56469fdea7505c5a9209c0a465effa/main.go)

> fmt.Fprintf(f, "%s\n", line)
>
> — [github.com/tomnomnom/anew/blob/d67d68db0d56469fdea7505c5a9209c0a465…](https://github.com/tomnomnom/anew/blob/d67d68db0d56469fdea7505c5a9209c0a465effa/main.go)

</details>
