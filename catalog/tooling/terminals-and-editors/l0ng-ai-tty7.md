# tty7 (terminal workbench)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Terminals, editors and shells](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> A gpui-based Rust terminal workbench whose '~2x throughput' claim over Alacritty, Ghostty and Kitty rests on a cat test its own notes call a PTY drain benchmark.

| | |
|---|---|
| **Beats** | Alacritty, Ghostty and Kitty 0.47.4 on the same Mac at the same 155x40 grid (Alacritty and Ghostty versions not stated) |
| **Claimed result** | Same machine, 155×40 grid, five-run averages (2026-07-04): 11 MB cat tty7 95 ms vs Alacritty 239 ms vs Ghostty 179 ms vs Kitty 185 ms; DOOM-fire 888 fps vs 485 vs 552 vs 617 fps; cold-launch memory 116 MB vs 105 vs 128 vs 130 MB. An earlier pass (2026-07-03) had tty7 at 161 ms vs Alacritty 232 ms, Ghostty 183 ms, Kitty 217 ms. README: '~2× the throughput of Alacritty, Ghostty, or Kitty' |
| **Workload** | Each terminal opens a real window whose shell runs the benchmark: cat of an 11 MB text file (5 runs), DOOM-fire-zig frame rate (5 runs of about 14 s), and RSS after a cold launch, following moktavizen/terminal-benchmark's method |
| **Metric** | wall time to finish cat; average frames per second; resident memory |
| **Hardware** | Apple M1 Pro, 32 GB |
| **OS** | macOS 26.3.1 |
| **Toolchain** | release builds, defaults (Rust toolchain not stated) |
| **Measured** | 2026-07-04 |
| **Last commit** | 2026-11-21 |
| **Platforms** | macOS, Windows, Linux (benchmarks macOS only) |
| **Install** | Download a release from GitHub |
| **Links** | [repository](https://github.com/l0ng-ai/tty7) · [documentation](https://github.com/l0ng-ai/tty7#readme) · [benchmark](https://github.com/l0ng-ai/tty7/blob/5cc39fd486becd36425691184f98beb56ec4d8a2/scripts/bench/README.md) |

## Verdict

The README's '~2× the throughput' rests on an 11 MB cat finishing in 95 ms against 239 ms (Alacritty), 179 ms (Ghostty) and 185 ms (Kitty), and on DOOM-fire at 888 fps against 485-617 fps. The project's own methodology notes say the cat time is a PTY drain benchmark, not a render benchmark: tty7's daemon buffers up to 16 MiB so the burst leaves the PTY while the GUI parses behind, and DOOM-fire is producer-bound with tty7's figure swinging with machine load more than competitors'. Sustained plaintext drain (148 MB/s) is the more comparable number, and no competitor figure is given for it.

**Why tier C:** First-party, with committed driver scripts and a stated machine (Apple M1 Pro, macOS 26.3.1) and grid; no Rust toolchain, single machine, competitor versions only partly stated, and frame-rate results the authors say vary by session.

## Use it when

- You want shells that survive quitting the app and rebooting, without tmux
- You run many coding agents across repositories and want their status and git context in one place

## Skip it when

- You want a minimal terminal: the daemon and GUI together use more memory than Alacritty at launch
- Input latency is your concern: it was not measured

## How it is fast

A background daemon owns the PTYs and streams output to the GUI: a VecDeque replay ring (replacing an 8 MiB memmove per ~1 KiB read), coalesced Output frames, a 16 MiB backpressure gate that lets bursts leave the PTY at device speed, 256 KiB socket buffers, batched parser passes and SIMD memchr in the OSC tokenizer. The VT core is alacritty_terminal and rendering is on Zed's gpui.

## What it costs

- A persistent server process (11 MB) runs alongside the GUI
- Much larger feature surface (agents, remote development) than a plain terminal

## Problems with the evidence

- The cat test measures how fast the PTY is drained, which tty7's 16 MiB buffering gate favours; it does not show faster rendering
- DOOM-fire is producer-bound at roughly 1,050-1,100 fps on this machine, and tty7's figure varies with ambient load; the authors say to compare fire numbers only within a session
- First-party, one Mac; Alacritty and Ghostty versions not stated; iTerm2 and Terminal.app not benchmarked

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-09</summary>

> - **Performance** — ~2× the throughput of Alacritty, Ghostty, or Kitty ([benchmarks](#benchmarks))
>
> — [github.com/l0ng-ai/tty7/blob/5cc39fd486becd36425691184f98beb56ec4d8…](https://github.com/l0ng-ai/tty7/blob/5cc39fd486becd36425691184f98beb56ec4d8a2/README.md)

> Same machine, same day, same 155×40 grid — Apple M1 Pro, macOS 26.3.1, five-run averages (2026-07-04):
>
> — [github.com/l0ng-ai/tty7/blob/5cc39fd486becd36425691184f98beb56ec4d8…](https://github.com/l0ng-ai/tty7/blob/5cc39fd486becd36425691184f98beb56ec4d8a2/README.md)

> | Plaintext I/O — 11 MB `cat` <sub>(lower = better)</sub> | **95 ms** | 239 ms | 179 ms | 185 ms |
>
> — [github.com/l0ng-ai/tty7/blob/5cc39fd486becd36425691184f98beb56ec4d8…](https://github.com/l0ng-ai/tty7/blob/5cc39fd486becd36425691184f98beb56ec4d8a2/README.md)

> frame rate <sub>(higher = better)</sub> | **888 fps** | 485 fps | 552 fps | 617 fps |
>
> — [github.com/l0ng-ai/tty7/blob/5cc39fd486becd36425691184f98beb56ec4d8…](https://github.com/l0ng-ai/tty7/blob/5cc39fd486becd36425691184f98beb56ec4d8a2/README.md)

> | Cold-launch memory | 116 MB¹ | 105 MB | 128 MB | 130 MB |
>
> — [github.com/l0ng-ai/tty7/blob/5cc39fd486becd36425691184f98beb56ec4d8…](https://github.com/l0ng-ai/tty7/blob/5cc39fd486becd36425691184f98beb56ec4d8a2/README.md)

> Apple M1 Pro, 32 GB, macOS 26.3.1, grid 155×40, release builds, defaults.
>
> — [github.com/l0ng-ai/tty7/blob/5cc39fd486becd36425691184f98beb56ec4d8…](https://github.com/l0ng-ai/tty7/blob/5cc39fd486becd36425691184f98beb56ec4d8a2/scripts/bench/README.md)

> | Plaintext IO, 5-run avg | 2030 ms | **161 ms** | 232 ms | 183 ms | 217 ms |
>
> — [github.com/l0ng-ai/tty7/blob/5cc39fd486becd36425691184f98beb56ec4d8…](https://github.com/l0ng-ai/tty7/blob/5cc39fd486becd36425691184f98beb56ec4d8a2/scripts/bench/README.md)

> Kitty (0.47.4) was measured the same day at the same 155×40 grid
>
> — [github.com/l0ng-ai/tty7/blob/5cc39fd486becd36425691184f98beb56ec4d8…](https://github.com/l0ng-ai/tty7/blob/5cc39fd486becd36425691184f98beb56ec4d8a2/scripts/bench/README.md)

> - **`cat` completion time is a drain benchmark, not a render benchmark.** The   16 MiB gate lets an 11 MB burst leave the PTY at device speed while the   client parses behind; sustained plaintext drain is 148 MB/s against a   ~170 MB/s raw-reader ceiling
>
> — [github.com/l0ng-ai/tty7/blob/5cc39fd486becd36425691184f98beb56ec4d8…](https://github.com/l0ng-ai/tty7/blob/5cc39fd486becd36425691184f98beb56ec4d8a2/scripts/bench/README.md)

> - **DOOM-fire is producer-bound, not terminal-bound, at this level.**
>
> — [github.com/l0ng-ai/tty7/blob/5cc39fd486becd36425691184f98beb56ec4d8…](https://github.com/l0ng-ai/tty7/blob/5cc39fd486becd36425691184f98beb56ec4d8a2/scripts/bench/README.md)

> Only compare tty7-vs-tty7 fire numbers from the same session.
>
> — [github.com/l0ng-ai/tty7/blob/5cc39fd486becd36425691184f98beb56ec4d8…](https://github.com/l0ng-ai/tty7/blob/5cc39fd486becd36425691184f98beb56ec4d8a2/scripts/bench/README.md)

> | **Plaintext IO** | `cat` an 11 MB text file inside the terminal, 5 runs | elapsed ms per run (lower = better) |
>
> — [github.com/l0ng-ai/tty7/blob/5cc39fd486becd36425691184f98beb56ec4d8…](https://github.com/l0ng-ai/tty7/blob/5cc39fd486becd36425691184f98beb56ec4d8a2/scripts/bench/README.md)

> the backpressure high-water grows to 16 MiB so a big burst drains at PTY speed while the client parses in its own time
>
> — [github.com/l0ng-ai/tty7/blob/5cc39fd486becd36425691184f98beb56ec4d8…](https://github.com/l0ng-ai/tty7/blob/5cc39fd486becd36425691184f98beb56ec4d8a2/CHANGELOG.md)

</details>
