# hyperfetch (system information fetcher)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Rust system-information fetcher that caches slow hardware probes; 1.8 ms vs 8.3 ms for fastfetch in the author's hyperfine run, with configurations and cached data not matched.

| | |
|---|---|
| **Beats** | fastfetch (the C fetcher) and neofetch (the Bash script), each with its default configuration |
| **Claimed result** | hyperfine -N --warmup 100: hyperfetch 1.8 ms, fastfetch 8.3 ms, neofetch 569 ms mean; '4.6× faster than fastfetch', '315× faster than neofetch'. |
| **Workload** | Running each fetcher once to print system information to the terminal, default configuration of each tool |
| **Metric** | wall time (ms, hyperfine mean) |
| **Hardware** | Intel Core i5-12500H |
| **OS** | CachyOS (Arch Linux) |
| **Toolchain** | cargo build --release (opt-level 3, lto = fat, codegen-units = 1); rustc version not stated |
| **Last commit** | 2026-03-16 |
| **Platforms** | Linux |
| **Install** | AUR package hyperfetch, a release binary, or cargo build --release from the repository |
| **Links** | [repository](https://github.com/revanthnemtoor/hyperfetch) · [documentation](https://github.com/revanthnemtoor/hyperfetch/blob/55c40b7e6068ca64e6b4023f7471981d05251a61/README.md) · [benchmark](https://github.com/revanthnemtoor/hyperfetch/blob/55c40b7e6068ca64e6b4023f7471981d05251a61/README.md) |

## Verdict

The README's hyperfine run has hyperfetch at 1.8 ms against 8.3 ms for fastfetch (4.6x) and 569 ms for neofetch (315x), but each tool ran its own default configuration, so they printed different modules, and hyperfetch serves GPU and display details from a JSON cache that stays valid for 24 hours; after 100 warmup runs the timed runs never detect that hardware.

**Why tier C:** First-party; the command, CPU and OS are given, but not the tool versions, the configurations or the toolchain, and only mean times are shown.

## Use it when

- You print a fetch on every new shell and want it to add as little latency as possible
- Cached hardware details that refresh once a day are acceptable

## Skip it when

- You rely on fastfetch's breadth of modules, logos and platforms
- You need always-fresh GPU or display information

## How it is fast

Most modules read /proc, /sys and package-database directories directly (counting entries in /var/lib/pacman/local rather than calling the package manager), modules are collected in parallel with rayon, and expensive GPU and display detection is stored in ~/.cache/fetch/hardware.json and reused for 24 hours.

## What it costs

- Stale hardware information for up to a day after a change
- Linux only and far fewer modules and options than fastfetch

## Problems with the evidence

- Default configurations of the three tools were compared, so the work done per run differs
- GPU and display data come from a 24-hour cache that the 100 warmup runs fill; first-run cost is not reported
- Tool versions, run counts and variance are not given

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> hyperfine -N --warmup 100 "hyperfetch" "fastfetch" "neofetch"
>
> — [github.com/revanthnemtoor/hyperfetch/blob/55c40b7e6068ca64e6b4023f7…](https://github.com/revanthnemtoor/hyperfetch/blob/55c40b7e6068ca64e6b4023f7471981d05251a61/README.md)

> | **hyperfetch** | **1.8 ms** | | fastfetch      | 8.3 ms     | | neofetch       | 569 ms     |
>
> — [github.com/revanthnemtoor/hyperfetch/blob/55c40b7e6068ca64e6b4023f7…](https://github.com/revanthnemtoor/hyperfetch/blob/55c40b7e6068ca64e6b4023f7471981d05251a61/README.md)

> - **4.6× faster than fastfetch** - **315× faster than neofetch**
>
> — [github.com/revanthnemtoor/hyperfetch/blob/55c40b7e6068ca64e6b4023f7…](https://github.com/revanthnemtoor/hyperfetch/blob/55c40b7e6068ca64e6b4023f7471981d05251a61/README.md)

> - **CPU**: Intel Core i5-12500H   - **OS**: CachyOS (Arch Linux)
>
> — [github.com/revanthnemtoor/hyperfetch/blob/55c40b7e6068ca64e6b4023f7…](https://github.com/revanthnemtoor/hyperfetch/blob/55c40b7e6068ca64e6b4023f7471981d05251a61/README.md)

> 🧠 **Hardware Caching** – Efficiently benchmarks hardware once and caches expensive values.
>
> — [github.com/revanthnemtoor/hyperfetch/blob/55c40b7e6068ca64e6b4023f7…](https://github.com/revanthnemtoor/hyperfetch/blob/55c40b7e6068ca64e6b4023f7471981d05251a61/README.md)

> /// Automatically invalidates and returns a fresh cache if the data is older than 24 hours.
>
> — [github.com/revanthnemtoor/hyperfetch/blob/55c40b7e6068ca64e6b4023f7…](https://github.com/revanthnemtoor/hyperfetch/blob/55c40b7e6068ca64e6b4023f7471981d05251a61/src/core/cache.rs)

</details>
