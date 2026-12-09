# bustd (userspace out-of-memory killer daemon)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (with a small C helper)` · `MIT` · 🟢 active

> Small Linux OOM-killer daemon that polls the sysinfo syscall and PSI memory pressure; its README shows 8 KB of RSS against earlyoom's 688 KB from a single ps snapshot.

| | |
|---|---|
| **Beats** | earlyoom (the C userspace OOM killer), at commit 509df07 |
| **Claimed result** | Resident memory (ps RSS column): bustd 8 vs earlyoom 688; virtual size (SZ, pages): 151 vs 597 |
| **Workload** | Both daemons idle on the author's Linux desktop, inspected once with ps -F |
| **Metric** | Resident set size and virtual size reported by ps |
| **OS** | Linux |
| **Toolchain** | bustd built for x86_64-unknown-linux-musl in release mode; earlyoom with glibc and GCC 11.1 |
| **Measured** | 2021 |
| **Last commit** | 2026-08-26 |
| **Platforms** | Linux 4.20 or later built with CONFIG_PSI=y |
| **Install** | cargo install bustd, the AUR or Gentoo GURU packages, or build from the repository |
| **Links** | [repository](https://github.com/vrmiguel/bustd) · [benchmark](https://github.com/vrmiguel/bustd/blob/780f25887b9d733aa27da9ea2262f3aca8838bf3/README.md) |

## Verdict

The only number is a single ps snapshot from 2021 in which bustd shows an RSS of 8 KB against 688 KB for earlyoom. A resident set of two pages is implausibly small for a running process that calls mlockall, the binaries were built against different C libraries (musl vs glibc), and the README itself hedges ('seems to use less memory'). Both daemons are well under a megabyte, so the saving is immaterial on any machine that needs an OOM killer; no CPU or reaction-time comparison is published.

**Why tier C:** First-party console output from one run with both commits and compilers named; no repeated measurements, benchmark script or hardware.

## Use it when

- You want a PSI-driven OOM killer with a tiny footprint on a kernel built with CONFIG_PSI
- You prefer a single static binary over a distribution's earlyoom or systemd-oomd setup

## Skip it when

- Your kernel lacks PSI (before 4.20 or built without CONFIG_PSI)
- You need desktop notifications, which bustd does not send yet
- You already run systemd-oomd or earlyoom: the memory saving is a few hundred kilobytes at most

## How it is fast

Avoids heap allocation after start-up, reads free memory with the sysinfo syscall rather than parsing /proc/meminfo, and decides to kill based on the kernel's memory pressure stall information instead of free-memory thresholds alone.

## What it costs

- The sysinfo syscall's free-RAM figure does not count reclaimable cache, so bustd leans on PSI to avoid premature kills
- Fewer configuration and notification options than earlyoom

## Problems with the evidence

- One ps snapshot from 2021 with different libc builds; the README notes that different configurations would likely change the figures
- An 8 KB resident set is smaller than a running mlockall-ed process plausibly occupies, so the measurement is suspect
- No comparison of kill latency or CPU use, the properties that matter for an OOM killer

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> `bustd` seems to use less memory than some other lean daemons such as `earlyoom`:
>
> — [github.com/vrmiguel/bustd/blob/780f25887b9d733aa27da9ea2262f3aca883…](https://github.com/vrmiguel/bustd/blob/780f25887b9d733aa27da9ea2262f3aca8838bf3/README.md)

> vrmiguel  353609  187407  5   151     8   2 01:20 pts/2    00:00:00 target/x86_64-unknown-linux-musl/release/bustd -V -n
>
> — [github.com/vrmiguel/bustd/blob/780f25887b9d733aa27da9ea2262f3aca883…](https://github.com/vrmiguel/bustd/blob/780f25887b9d733aa27da9ea2262f3aca8838bf3/README.md)

> vrmiguel  350497    9498  0   597   688   6 01:12 pts/1    00:00:00 ./earlyoom/
>
> — [github.com/vrmiguel/bustd/blob/780f25887b9d733aa27da9ea2262f3aca883…](https://github.com/vrmiguel/bustd/blob/780f25887b9d733aa27da9ea2262f3aca8838bf3/README.md)

> ¹: RSS stands for resident set size and represents the portion of RAM occupied by a process.
>
> — [github.com/vrmiguel/bustd/blob/780f25887b9d733aa27da9ea2262f3aca883…](https://github.com/vrmiguel/bustd/blob/780f25887b9d733aa27da9ea2262f3aca8838bf3/README.md)

> `bustd` compiled with musl libc and earlyoom with glibc through GCC 11.1. Different configurations would likely change these figures.
>
> — [github.com/vrmiguel/bustd/blob/780f25887b9d733aa27da9ea2262f3aca883…](https://github.com/vrmiguel/bustd/blob/780f25887b9d733aa27da9ea2262f3aca8838bf3/README.md)

> Much like `earlyoom`, `bustd` uses [`mlockall`]
>
> — [github.com/vrmiguel/bustd/blob/780f25887b9d733aa27da9ea2262f3aca883…](https://github.com/vrmiguel/bustd/blob/780f25887b9d733aa27da9ea2262f3aca8838bf3/README.md)

</details>
