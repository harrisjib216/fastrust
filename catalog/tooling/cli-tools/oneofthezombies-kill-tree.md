# Kill Tree (recursive process-tree killer, crate kill_tree)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟡 stale

> Cross-platform library/CLI that kills a process and all descendants: 3.8-5x faster than taskkill /T on Windows.

| | |
|---|---|
| **Beats** | taskkill /F /T on Windows (and npm tree-kill, which shells out to it) |
| **Claimed result** | 300 kills: 4427 ms total (14 ms average) vs taskkill 22351 ms (74 ms), 5x; 100 kills: 1616 ms (16 ms) vs 6167 ms (61 ms), 3.8x; README: more than 3-5x faster |
| **Workload** | Starting 100/200/300 idle Node.js processes, then killing each one (tree-kill mode) by running the CLI once per PID |
| **Metric** | total and average time per kill |
| **Hardware** | 8-core / 16-thread x86-64 PC, 16 GB RAM |
| **OS** | Windows 11 Pro (build 22621) |
| **Toolchain** | rustc 1.78.0-nightly (2024-02-11), cargo build --release |
| **Measured** | 2024-02 |
| **Last commit** | 2024-04-08 |
| **Platforms** | Windows, Linux, macOS |
| **Install** | cargo add kill_tree (cargo install kill_tree_cli) |
| **Links** | [repository](https://github.com/oneofthezombies/kill-tree) · [documentation](https://docs.rs/kill_tree) · [benchmark](https://github.com/oneofthezombies/kill-tree/blob/3fbba7474bbcc4f4db55fe0f9b1e4a35bd965194/docs/bench.md) |

## Verdict

Killing 100-300 idle Node.js processes one CLI call at a time, the kill_tree CLI averaged 13-16 ms per kill against taskkill's 61-74 ms, 3.8x to 5x, consistent with the '3-5x' claim. Both sides are spawned as external executables by the same harness, so the comparison is fair; it is a Windows-only result and the absolute saving is ~50 ms per kill.

**Why tier A:** First-party, but the harness is in the repository and the page states rustc 1.78.0-nightly, the --release build, core count, RAM and Windows build.

## Use it when

- Tearing down spawned process trees on Windows from Rust or CI tooling
- You want one API for recursive kill on Windows, Linux and macOS

## Skip it when

- Occasional kills: the saving is about 50 ms each

## How it is fast

Takes one Toolhelp32 snapshot of the process table, builds the parent-child tree in memory and calls TerminateProcess on each member directly, inside one short-lived process.

## Problems with the evidence

- Windows-only benchmark
- Target processes have no children, so tree walking is barely exercised
- CPU model not named

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> Even my program is more than __3-5x faster__ than `taskkill`.
>
> — [github.com/oneofthezombies/kill-tree/blob/3fbba7474bbcc4f4db55fe0f9…](https://github.com/oneofthezombies/kill-tree/blob/3fbba7474bbcc4f4db55fe0f9b1e4a35bd965194/README.md)

> | Kill Tree | 100 | 1616 | 16 | 3.8x | | Taskkill | 100 | 6167 | 61 | 1x |
>
> — [github.com/oneofthezombies/kill-tree/blob/3fbba7474bbcc4f4db55fe0f9…](https://github.com/oneofthezombies/kill-tree/blob/3fbba7474bbcc4f4db55fe0f9b1e4a35bd965194/docs/bench.md)

> | Kill Tree | 300 | 4427 | 14 | 5x | | Taskkill | 300 | 22351 | 74 | 1x |
>
> — [github.com/oneofthezombies/kill-tree/blob/3fbba7474bbcc4f4db55fe0f9…](https://github.com/oneofthezombies/kill-tree/blob/3fbba7474bbcc4f4db55fe0f9b1e4a35bd965194/docs/bench.md)

> build: `cargo build --package kill_tree_cli --bins --release`
>
> — [github.com/oneofthezombies/kill-tree/blob/3fbba7474bbcc4f4db55fe0f9…](https://github.com/oneofthezombies/kill-tree/blob/3fbba7474bbcc4f4db55fe0f9b1e4a35bd965194/docs/bench.md)

> rustc 1.78.0-nightly (1a648b397 2024-02-11)
>
> — [github.com/oneofthezombies/kill-tree/blob/3fbba7474bbcc4f4db55fe0f9…](https://github.com/oneofthezombies/kill-tree/blob/3fbba7474bbcc4f4db55fe0f9b1e4a35bd965194/docs/bench.md)

> OS Name: Microsoft Windows 11 Pro
>
> — [github.com/oneofthezombies/kill-tree/blob/3fbba7474bbcc4f4db55fe0f9…](https://github.com/oneofthezombies/kill-tree/blob/3fbba7474bbcc4f4db55fe0f9b1e4a35bd965194/docs/bench.md)

</details>
