# cargo-hakari (workspace-hack crate manager)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Compile times](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Generates and maintains a workspace-hack crate so dependencies keep one feature set; 1.7x less cumulative build time on a large workspace.

| | |
|---|---|
| **Beats** | cargo build in the same workspace without a workspace-hack crate (Cargo's default per-invocation feature unification), Rust 1.80.1 |
| **Claimed result** | Cumulative wall-clock time over 14 cargo build commands on Omicron, each series from cargo clean: 418 seconds with hakari vs 717 seconds without, "a roughly 1.7x speedup". Per command: cargo build -p nexus-db-queries 0.630 vs 48.048 s and cargo build -p reconfigurator-cli 0.530 vs 47.856 s (76x and 90x) (derived from page data). Full cargo build 123.04 vs 126.17 s, cargo build --all-targets 138.07 vs 150.49 s; cargo build -p 'nexus-db-*' --all-targets 17.566 s with hakari vs 17.06 s without. target/debug 55GB vs 78GB |
| **Workload** | Oxide's Omicron workspace at commit f0b804818b89: a fixed sequence of 14 cargo build commands (whole workspace, --all-targets and single packages) taken from the author's own week of work, run after cargo clean, with and without the hakari-managed workspace-hack; best of three runs. |
| **Metric** | build time (wall clock), target directory size |
| **Hardware** | AMD Ryzen 9 7950X, 16 cores/32 threads, 64 GB DDR5, NVMe drives |
| **OS** | Pop!_OS 22.04, Linux kernel 6.9.3 |
| **Toolchain** | Rust 1.80.1 (pinned by Omicron's rust-toolchain.toml), dev profile, mold linker |
| **Measured** | 2024-10 |
| **Last commit** | 2026-11-16 |
| **Platforms** | Unix; Windows works, but the workspace-hack Cargo.toml must use LF line endings |
| **Install** | cargo install --locked cargo-hakari (or cargo binstall cargo-hakari), then cargo hakari init and cargo hakari generate |
| **Links** | [repository](https://github.com/guppy-rs/guppy) · [documentation](https://docs.rs/cargo-hakari) · [benchmark](https://github.com/guppy-rs/hakari-on-omicron-perf) |

## Verdict

On Oxide's Omicron workspace, a session of 14 cargo build commands, each series starting from cargo clean, took 418 s with hakari vs 717 s without, matching the cumulative 1.7x claim. The 'up to 100x' headline rounds up the largest measured gap (about 90x, a sub-second no-op against a 48 s rebuild); full workspace builds were only 3-9% faster and one command was slightly slower. The gain depends on a large workspace with diverging feature sets, and it is one first-party run on one repository from 2024.

**Why tier A:** The data repository gives the Omicron commit, the exact commands, the Rust version, linker, CPU, OS and raw timings, so the run can be repeated; it was measured by hakari's maintainer on her employer's repository.

## Use it when

- Large workspaces with hundreds of third-party dependencies where you often build or check individual packages or subsets.
- Repositories whose crates are not published to crates.io, or where you can run hakari's publish workflow.

## Skip it when

- Small workspaces or single-crate projects: the documented benefit grows with workspace size.
- Builds that are almost always full workspace builds from scratch, such as clean CI runs: those were only 3-9% faster.
- You can use Cargo's own workspace-wide feature unification, which is available on nightly as -Z feature-unification with resolver.feature-unification = "workspace".

## How it is fast

Cargo unifies a dependency's features only across the packages selected for the current command, so building a different subset of a workspace can change the features of a shared dependency such as syn and force it, and everything that depends on it, to rebuild. hakari simulates Cargo's resolver for every package and platform, writes a workspace-hack crate that depends on each such dependency with the union of features, and adds it to every workspace member, so all commands see one feature set and reuse the cached artifacts.

## What it costs

- The first build after cargo clean or a Rust upgrade can take longer, since more dependencies and features are built.
- Crates can silently depend on features that only the workspace-hack turns on, which shows up when they are published or built alone.
- Publishing to a registry and consuming crates by git path need extra steps to keep the workspace-hack out of their dependencies.

## Problems with the evidence

- First-party: measured by hakari's maintainer on Omicron, the repository of her employer, which already used hakari.
- One repository and one command sequence; the ratios for single commands compare sub-second no-op builds with full rebuilds.
- Measured with Rust 1.80.1 in October 2024; the gap will shrink if Cargo stabilizes workspace feature unification (RFC 3692).

## Evidence

<details>
<summary>19 quotes from the sources, checked 2026-12-05</summary>

> local `cargo build` and `cargo check` commands by up to **100x**, and cumulatively by up to
>
> — [github.com/guppy-rs/guppy/blob/0cbe52c4cbf4ac55bc2fa9ba7f8f5d14288f…](https://github.com/guppy-rs/guppy/blob/0cbe52c4cbf4ac55bc2fa9ba7f8f5d14288fe478/tools/cargo-hakari/README.md)

> - **With hakari:** 418 seconds
>
> — [github.com/guppy-rs/hakari-on-omicron-perf/blob/1ca8b8837c94f936f5d…](https://github.com/guppy-rs/hakari-on-omicron-perf/blob/1ca8b8837c94f936f5db58c514c7da2b75601b38/README.md)

> - **Without hakari**: 717 seconds
>
> — [github.com/guppy-rs/hakari-on-omicron-perf/blob/1ca8b8837c94f936f5d…](https://github.com/guppy-rs/hakari-on-omicron-perf/blob/1ca8b8837c94f936f5db58c514c7da2b75601b38/README.md)

> With hakari, this is a roughly 1.7x speedup.
>
> — [github.com/guppy-rs/hakari-on-omicron-perf/blob/1ca8b8837c94f936f5d…](https://github.com/guppy-rs/hakari-on-omicron-perf/blob/1ca8b8837c94f936f5db58c514c7da2b75601b38/README.md)

> 14. `cargo build -p 'oximeter*'`
>
> — [github.com/guppy-rs/hakari-on-omicron-perf/blob/1ca8b8837c94f936f5d…](https://github.com/guppy-rs/hakari-on-omicron-perf/blob/1ca8b8837c94f936f5db58c514c7da2b75601b38/README.md)

> Before each series of commands, `cargo clean` was run.
>
> — [github.com/guppy-rs/hakari-on-omicron-perf/blob/1ca8b8837c94f936f5d…](https://github.com/guppy-rs/hakari-on-omicron-perf/blob/1ca8b8837c94f936f5db58c514c7da2b75601b38/README.md)

> 1 123.04 131.51 126.17
>
> — [github.com/guppy-rs/hakari-on-omicron-perf/blob/1ca8b8837c94f936f5d…](https://github.com/guppy-rs/hakari-on-omicron-perf/blob/1ca8b8837c94f936f5db58c514c7da2b75601b38/input_data.txt)

> 2 138.07 143.39 150.49
>
> — [github.com/guppy-rs/hakari-on-omicron-perf/blob/1ca8b8837c94f936f5d…](https://github.com/guppy-rs/hakari-on-omicron-perf/blob/1ca8b8837c94f936f5db58c514c7da2b75601b38/input_data.txt)

> 4 0.630 38.644 48.048
>
> — [github.com/guppy-rs/hakari-on-omicron-perf/blob/1ca8b8837c94f936f5d…](https://github.com/guppy-rs/hakari-on-omicron-perf/blob/1ca8b8837c94f936f5db58c514c7da2b75601b38/input_data.txt)

> 9 0.530 5.120 47.856
>
> — [github.com/guppy-rs/hakari-on-omicron-perf/blob/1ca8b8837c94f936f5d…](https://github.com/guppy-rs/hakari-on-omicron-perf/blob/1ca8b8837c94f936f5db58c514c7da2b75601b38/input_data.txt)

> 12 17.566 17.717 17.06
>
> — [github.com/guppy-rs/hakari-on-omicron-perf/blob/1ca8b8837c94f936f5d…](https://github.com/guppy-rs/hakari-on-omicron-perf/blob/1ca8b8837c94f936f5db58c514c7da2b75601b38/input_data.txt)

> - With hakari, `target/debug` is 55GB after all of the above commands.
>
> — [github.com/guppy-rs/hakari-on-omicron-perf/blob/1ca8b8837c94f936f5d…](https://github.com/guppy-rs/hakari-on-omicron-perf/blob/1ca8b8837c94f936f5db58c514c7da2b75601b38/README.md)

> - Without hakari, `target/debug` is 78GB.
>
> — [github.com/guppy-rs/hakari-on-omicron-perf/blob/1ca8b8837c94f936f5d…](https://github.com/guppy-rs/hakari-on-omicron-perf/blob/1ca8b8837c94f936f5db58c514c7da2b75601b38/README.md)

> - Processor: AMD Ryzen 7950x, 16c/32t
>
> — [github.com/guppy-rs/hakari-on-omicron-perf/blob/1ca8b8837c94f936f5d…](https://github.com/guppy-rs/hakari-on-omicron-perf/blob/1ca8b8837c94f936f5db58c514c7da2b75601b38/README.md)

> - Rust version: 1.80.1 (pinned via
>
> — [github.com/guppy-rs/hakari-on-omicron-perf/blob/1ca8b8837c94f936f5d…](https://github.com/guppy-rs/hakari-on-omicron-perf/blob/1ca8b8837c94f936f5db58c514c7da2b75601b38/README.md)

> - Best of three runs. The measurements were all within 2-3% of each other
>
> — [github.com/guppy-rs/hakari-on-omicron-perf/blob/1ca8b8837c94f936f5d…](https://github.com/guppy-rs/hakari-on-omicron-perf/blob/1ca8b8837c94f936f5db58c514c7da2b75601b38/README.md)

> (Oxide is Rain's employer as of October 2024.)
>
> — [github.com/guppy-rs/hakari-on-omicron-perf/blob/1ca8b8837c94f936f5d…](https://github.com/guppy-rs/hakari-on-omicron-perf/blob/1ca8b8837c94f936f5db58c514c7da2b75601b38/README.md)

> The -Z feature-unification enables the resolver.feature-unification configuration option to control how features are unified across a workspace.
>
> — [doc.rust-lang.org/cargo/reference/unstable.html](https://doc.rust-lang.org/cargo/reference/unstable.html)

> workspace: Merge dependency features across all workspace members,
>
> — [doc.rust-lang.org/cargo/reference/unstable.html](https://doc.rust-lang.org/cargo/reference/unstable.html)

</details>
