# nx-fetch / nxfetch (system info fetcher, against neofetch and fastfetch)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `GPL-3.0-or-later` · 🟡 stale

> Minimal Rust fetcher: 3.8 ms vs fastfetch 47 ms and neofetch 545 ms, but it prints far less and ties other minimal fetchers.

| | |
|---|---|
| **Beats** | neofetch (the Bash script most people mean by a fetcher) and fastfetch (the C replacement), plus pfetch, inxi and other fetchers |
| **Claimed result** | nx-fetch 3.8 ms vs fastfetch 47.1 ms (12.54 ± 1.96 times faster), neofetch 545.1 ms (145.28 ± 21.58), profetch 3.9 ms (1.03 ± 0.20) |
| **Workload** | Printing the default system-information summary once per run |
| **Metric** | wall time per invocation (hyperfine mean) |
| **Last commit** | 2024-10-19 |
| **Platforms** | Linux (Nix flake provided) |
| **Install** | cargo install nxfetch |
| **Links** | [repository](https://git.sr.ht/~sntx/nx-fetch) · [documentation](https://docs.rs/crate/nxfetch) · [benchmark](https://docs.rs/crate/nxfetch/0.3.0/source/README.md) |

## Verdict

One hyperfine run shows nx-fetch at 3.8 ms against 47.1 ms for fastfetch (12.54x) and 545.1 ms for neofetch (145.28x), but it is roughly tied with the other minimal fetchers (1.03x over profetch, 1.24x over bunnyfetch). The tools do different amounts of work: nx-fetch's module list has no package count, GPU or display detection, while neofetch shells out for package counts and fastfetch probes many more modules by default, so this measures feature set and process start rather than equivalent work. Machine and tool versions are not given, and the repository's last commit is from October 2024.

**Why tier C:** First-party; the benchmark is a Nix flake target and the hyperfine output is complete, but the machine, OS and fetcher versions are not stated.

## Use it when

- A shell-startup fetcher where a few milliseconds matter and a short module list is enough

## Skip it when

- You want package counts, GPU or display details that fastfetch and neofetch show

## How it is fast

Reads a small fixed set of values (kernel, memory, uptime, shell, CPU, disks) straight from /proc and syscalls with no subprocesses or package-manager queries.

## What it costs

- Small fixed module list

## Problems with the evidence

- Different module sets across tools
- Startup-dominated single-digit-millisecond timings
- No machine or versions stated

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> nxfetch 0.2.0 has been tested with [hyperfine](https://lib.rs/crates/hyperfine).
>
> — [docs.rs/crate/nxfetch/0.3.0/source/README.md](https://docs.rs/crate/nxfetch/0.3.0/source/README.md)

> Benchmark 1: nxfetch   Time (mean ± σ):       3.8 ms ±   0.4 ms
>
> — [docs.rs/crate/nxfetch/0.3.0/source/README.md](https://docs.rs/crate/nxfetch/0.3.0/source/README.md)

> Benchmark 4: fastfetch   Time (mean ± σ):      47.1 ms ±   4.9 ms
>
> — [docs.rs/crate/nxfetch/0.3.0/source/README.md](https://docs.rs/crate/nxfetch/0.3.0/source/README.md)

> Benchmark 6: neofetch   Time (mean ± σ):     545.1 ms ±  50.4 ms
>
> — [docs.rs/crate/nxfetch/0.3.0/source/README.md](https://docs.rs/crate/nxfetch/0.3.0/source/README.md)

> Benchmark 8: profetch   Time (mean ± σ):       3.9 ms ±   0.6 ms
>
> — [docs.rs/crate/nxfetch/0.3.0/source/README.md](https://docs.rs/crate/nxfetch/0.3.0/source/README.md)

> 1.03 ± 0.20 times faster than profetch     1.24 ± 0.19 times faster than bunnyfetch
>
> — [docs.rs/crate/nxfetch/0.3.0/source/README.md](https://docs.rs/crate/nxfetch/0.3.0/source/README.md)

> 12.54 ± 1.96 times faster than fastfetch
>
> — [docs.rs/crate/nxfetch/0.3.0/source/README.md](https://docs.rs/crate/nxfetch/0.3.0/source/README.md)

> 145.28 ± 21.58 times faster than neofetch
>
> — [docs.rs/crate/nxfetch/0.3.0/source/README.md](https://docs.rs/crate/nxfetch/0.3.0/source/README.md)

> A list of module names nxfetch should display [possible values: colours, colours-bright, colours-dual, cpu, disk, disks, desktop, empty, host, kernel, memory, os, shell, term, terminal, title, uptime, user]
>
> — [docs.rs/crate/nxfetch/0.3.0/source/README.md](https://docs.rs/crate/nxfetch/0.3.0/source/README.md)

</details>
