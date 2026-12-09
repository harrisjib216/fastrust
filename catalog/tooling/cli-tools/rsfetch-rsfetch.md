# rsfetch

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

> System-info fetch tool in Rust that ran in about 20 ms against 454 ms for neofetch in its README benchmark.

| | |
|---|---|
| **Beats** | neofetch (Bash), with ufetch, pfetch, aura and screenFetch in the same run |
| **Claimed result** | 20.5 ms ± 20.2 ms vs 454.2 ms for neofetch and 647.4 ms for screenFetch; "22.19 ± 21.93 times faster" than neofetch |
| **Workload** | Print system information once (fetch tools with comparable fields enabled) |
| **Metric** | Wall-clock time per run (hyperfine) |
| **OS** | Linux |
| **Last commit** | 2021-01-21 |
| **Platforms** | Linux (FreeBSD port exists) |
| **Install** | cargo install rsfetch |
| **Links** | [repository](https://github.com/rsfetch/rsfetch) · [benchmark](https://github.com/rsfetch/rsfetch/blob/6c2e1db8f2bdee047b3010a6d61e140c46eab935/README.md) |

## Verdict

The README's hyperfine run has rsfetch at 20.5 ms against 454.2 ms for a trimmed neofetch, "22.19 ± 21.93 times faster", but the error bar is as large as the ratio (rsfetch 20.5 ± 20.2 ms from a cold first run), the author marks the benchmarks as out of date, and the project stopped in early 2021. Native fetch tools such as fastfetch (C) have since made "faster than neofetch" the norm rather than a distinction.

**Why tier C:** First-party hyperfine output with the exact commands; no hardware, OS details or toolchain, and the author says the numbers are stale.

## Use it when

- You want a fetch banner in shell startup and care about tens of milliseconds

## Skip it when

- You want a maintained tool: fastfetch is the usual fast replacement for neofetch now

## How it is fast

It reads /proc, /etc/os-release and similar files directly in one native process instead of a Bash script that spawns many subprocesses (uname, grep, awk) for each field.

## What it costs

- Fewer fields and less distro art than neofetch

## Problems with the evidence

- Author notes the benchmarks are out of date by a lot
- rsfetch's own run has a standard deviation nearly equal to its mean (first run 117.2 ms)
- No hardware or OS version stated

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> TODO: Update benchmarks. They are out of date by a lot.
>
> — [github.com/rsfetch/rsfetch/blob/6c2e1db8f2bdee047b3010a6d61e140c46e…](https://github.com/rsfetch/rsfetch/blob/6c2e1db8f2bdee047b3010a6d61e140c46eab935/README.md)

> Time (mean ± σ): 20.5 ms ± 20.2 ms [User: 10.8 ms, System: 5.3 ms]
>
> — [github.com/rsfetch/rsfetch/blob/6c2e1db8f2bdee047b3010a6d61e140c46e…](https://github.com/rsfetch/rsfetch/blob/6c2e1db8f2bdee047b3010a6d61e140c46eab935/README.md)

> Time (mean ± σ): 454.2 ms ± 23.6 ms [User: 327.3 ms, System: 101.6 ms]
>
> — [github.com/rsfetch/rsfetch/blob/6c2e1db8f2bdee047b3010a6d61e140c46e…](https://github.com/rsfetch/rsfetch/blob/6c2e1db8f2bdee047b3010a6d61e140c46eab935/README.md)

> Time (mean ± σ): 647.4 ms ± 33.1 ms [User: 480.3 ms, System: 133.6 ms]
>
> — [github.com/rsfetch/rsfetch/blob/6c2e1db8f2bdee047b3010a6d61e140c46e…](https://github.com/rsfetch/rsfetch/blob/6c2e1db8f2bdee047b3010a6d61e140c46eab935/README.md)

> 22.19 ± 21.93 times faster than 'neofetch --disable resolution --disable theme --disable icons --disable term --disable cpu --disable memory'
>
> — [github.com/rsfetch/rsfetch/blob/6c2e1db8f2bdee047b3010a6d61e140c46e…](https://github.com/rsfetch/rsfetch/blob/6c2e1db8f2bdee047b3010a6d61e140c46eab935/README.md)

</details>
