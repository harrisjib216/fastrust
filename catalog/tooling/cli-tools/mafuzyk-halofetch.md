# halofetch (system information fetcher with a live monitor)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `GPL-3.0-or-later` · 🟢 active

> Rust system fetch with configurable layouts and a live monitor; 58 ms vs 147 ms for fastfetch with the same 13 fields on NixOS, where the two count Nix packages differently.

| | |
|---|---|
| **Beats** | fastfetch 2.70.0 configured with the same 13 modules |
| **Claimed result** | Median of 30 runs after 5 warmups, same 13 modules: ANSI output 58.0 ms vs 147.0 ms ('39.5% of fastfetch'); p95 60 ms vs 151 ms ('2.5× lower tail'); through a shell (sharky -c exec) 59 ms vs 145 ms ('41% of fastfetch'). |
| **Workload** | One fetch of 13 system-information fields with no image and no halofetch cache, stdout redirected to /dev/null, on NixOS |
| **Metric** | wall time (ms, median and p95) |
| **OS** | NixOS, Linux 7.2.15-zen1 x86_64 |
| **Last commit** | 2026-11-22 |
| **Platforms** | Linux and Windows |
| **Install** | nix profile install github:mafuzyk/halofetch, a prebuilt release binary, or cargo build --release |
| **Links** | [repository](https://github.com/mafuzyk/halofetch) · [documentation](https://github.com/mafuzyk/halofetch/blob/b7f72c377a043218706fa6f2b343a5f40df3c369/README.md) · [benchmark](https://github.com/mafuzyk/halofetch/blob/b7f72c377a043218706fa6f2b343a5f40df3c369/README.md) |

## Verdict

With the same 13 fields, halofetch's median was 58.0 ms against 147.0 ms for fastfetch (39.5% of its time), but the README itself says the package counts are not comparable: fastfetch walks the Nix system and user profile closures while halofetch reads manifests and direct references, so part of the gap is a different, cheaper package count on NixOS.

**Why tier C:** First-party; the kernel, distribution, fastfetch version, run counts and medians are stated, but the harness is a shell script kept outside the repository, the CPU is not named and the measurement was on NixOS only.

## Use it when

- You run a fetch in every interactive shell on NixOS and want it to take less time
- You want a fetch that doubles as a live monitor above your shell

## Skip it when

- You need fastfetch's package count semantics (full Nix closures) or its breadth of platforms and modules
- Your fetch already takes a few milliseconds, as fastfetch does on many non-Nix systems

## How it is fast

Only enabled fields are collected, each read directly from /proc, /sys and /etc or a few local commands; on NixOS packages are counted from profile manifests and direct references, deduplicated by store path, rather than by walking the full profile closures.

## What it costs

- A different, smaller package count than fastfetch reports on Nix
- Fewer supported platforms and modules than fastfetch

## Problems with the evidence

- The README says the package counts are not directly comparable: fastfetch counts the nix-system and nix-user profile closures, a larger and costlier number
- The harness is not in the repository; the CPU and halofetch build settings are not stated
- Measured on NixOS only, where package counting is unusually expensive

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> Median wall-clock time on the reference machine (`Linux 7.2.15-zen1 x86_64`, NixOS, `fastfetch 2.70.0`), same 13 modules, 30 measured runs after 5 warmups, no halofetch cache, stdout redirected to `/dev/null`:
>
> — [github.com/mafuzyk/halofetch/blob/b7f72c377a043218706fa6f2b343a5f40…](https://github.com/mafuzyk/halofetch/blob/b7f72c377a043218706fa6f2b343a5f40df3c369/README.md)

> | ANSI, median | **58.0 ms** | 147.0 ms | **39.5% of fastfetch** | | ANSI, p95 | **60 ms** | 151 ms | 2.5× lower tail | | `sharky -c exec` (shell startup included) | **59 ms** | 145 ms | 41% of fastfetch |
>
> — [github.com/mafuzyk/halofetch/blob/b7f72c377a043218706fa6f2b343a5f40…](https://github.com/mafuzyk/halofetch/blob/b7f72c377a043218706fa6f2b343a5f40df3c369/README.md)

> The package counts are not directly comparable. halofetch reports **265 Nix packages** across the system and user profiles by reading manifests and direct profile references, then deduplicating store paths.
>
> — [github.com/mafuzyk/halofetch/blob/b7f72c377a043218706fa6f2b343a5f40…](https://github.com/mafuzyk/halofetch/blob/b7f72c377a043218706fa6f2b343a5f40df3c369/README.md)

> fastfetch reports the `nix-system` and `nix-user` profile closures. That includes dependencies and produces a much larger number. We ran both anyway, and halofetch still took 39.5% of fastfetch's time.
>
> — [github.com/mafuzyk/halofetch/blob/b7f72c377a043218706fa6f2b343a5f40…](https://github.com/mafuzyk/halofetch/blob/b7f72c377a043218706fa6f2b343a5f40df3c369/README.md)

> The harness is a shell script kept outside the repository.
>
> — [github.com/mafuzyk/halofetch/blob/b7f72c377a043218706fa6f2b343a5f40…](https://github.com/mafuzyk/halofetch/blob/b7f72c377a043218706fa6f2b343a5f40df3c369/README.md)

</details>
