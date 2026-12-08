# split-debuginfo = "unpacked" on macOS (no dsymutil)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Compile times](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Ships with Rust · `Rust` · 🟢 active

> On macOS, leaving debug info in the object files instead of running dsymutil made incremental debug builds 1.6-6x faster; Cargo's default since 1.53.

| | |
|---|---|
| **Beats** | cargo build on macOS before Cargo 1.53, where debug builds ran dsymutil over every final binary to pack a .dSYM bundle (split-debuginfo = "packed") |
| **Claimed result** | Cargo incremental build 69s to 11s (over 6x) and full build 164s to 87s (about 2x); before the change ~7s of a ~10s Cargo incremental build was dsymutil; WebRender wrench incremental 8.7s to 3.0s; influxdb_iox incremental 30.47s to 11.39s; a 26k-line project 3.1s to 1.9s incremental and 120s to 110s full |
| **Workload** | Incremental (touch a source file, rebuild) and full debug builds of Cargo, WebRender's wrench, influxdb_iox and user projects on macOS |
| **Metric** | build time |
| **Hardware** | Unnamed Macs |
| **OS** | macOS (one tester on Big Sur 11.2.2) |
| **Toolchain** | nightly rustc from 2021-02-06 onward with CARGO_PROFILE_DEV_SPLIT_DEBUGINFO=unpacked |
| **Measured** | 2021-02 |
| **Platforms** | macOS hosts and targets (the default described here is macOS-only) |
| **Install** | Default for macOS profiles with debug info since Cargo 1.53; set [profile.dev] split-debuginfo = "unpacked" explicitly on older toolchains |
| **Links** | [documentation](https://doc.rust-lang.org/cargo/reference/profiles.html) · [benchmark](https://internals.rust-lang.org/t/help-test-faster-incremental-debug-macos-builds-on-nightly/14016) |

## Verdict

Cargo team members and testers measured incremental debug builds on macOS 1.6x to 6x faster once dsymutil was skipped (Cargo itself: 69 s to 11 s). Cargo made unpacked the macOS default in 1.53, so current toolchains already have it; only projects that set split-debuginfo = "packed" back are on the slow path.

**Why tier B:** Measured by the Cargo team and by users answering the Cargo team's call for testing on the Rust internals forum; individual timings with no published harness or hardware.

## Use it when

- Debug and test builds on macOS: it is already the default, so keep it
- Older toolchains (before 1.53) on macOS: set it in the dev and test profiles

## Skip it when

- You ship or move the binary and need its debug info to travel with it: use packed and keep the .dSYM
- Tooling that requires .dSYM bundles to exist

## How it is fast

With packed debug info, rustc ran dsymutil after every link to collect all DWARF from the binary and its dependencies into a .dSYM bundle. dsymutil is not incremental, so even a one-line change paid for re-collecting the whole program's debug info. With unpacked, rustc leaves the .o files in the build directory and skips dsymutil; backtraces and LLDB read debug info from those object files directly.

## What it costs

- Debug info lives in the target directory's object files, so a binary moved elsewhere loses it
- Target directories were smaller in the reports (Cargo 1.1 GB to 0.8 GB), because debug info is no longer stored twice

## Problems with the evidence

- The numbers are individual forum reports from February 2021 on unnamed hardware, not a controlled benchmark; the Rust 1.51 release post says the project had not run extensive benchmarks
- Plain cargo build timings were close in one tester's runs (Cargo 1:19 to 1:11, druid essentially unchanged); the large wins are on incremental rebuilds, where dsymutil dominated
- Already the default on macOS since Cargo 1.53, so there is nothing to gain on a current toolchain unless a project overrides it

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-08</summary>

> I've personally measured locally that of a ~10s incremental build time locally on macOS for Cargo itself ~7s are spent purely in dsymutil.
>
> — [internals.rust-lang.org/t/help-test-faster-incremental-debug-macos-…](https://internals.rust-lang.org/t/help-test-faster-incremental-debug-macos-builds-on-nightly/14016)

> For me, building cargo itself, a full build is about 2x faster (164s to 87s) and an incremental build is over 6x faster (69s to 11s). The target directory size went from 1.1GB to 0.8GB.
>
> — [internals.rust-lang.org/t/help-test-faster-incremental-debug-macos-…](https://internals.rust-lang.org/t/help-test-faster-incremental-debug-macos-builds-on-nightly/14016)

> Minimal incremental WebRender wrench builds go from 8.7s to 3.0s for me with this change.
>
> — [internals.rust-lang.org/t/help-test-faster-incremental-debug-macos-…](https://internals.rust-lang.org/t/help-test-faster-incremental-debug-macos-builds-on-nightly/14016)

> Finished dev [unoptimized + debuginfo] target(s) in 30.47s
>
> — [internals.rust-lang.org/t/help-test-faster-incremental-debug-macos-…](https://internals.rust-lang.org/t/help-test-faster-incremental-debug-macos-builds-on-nightly/14016)

> Finished dev [unoptimized + debuginfo] target(s) in 11.39s
>
> — [internals.rust-lang.org/t/help-test-faster-incremental-debug-macos-…](https://internals.rust-lang.org/t/help-test-faster-incremental-debug-macos-builds-on-nightly/14016)

> Before: Full build: 120s After: Full build: 110s
>
> — [internals.rust-lang.org/t/help-test-faster-incremental-debug-macos-…](https://internals.rust-lang.org/t/help-test-faster-incremental-debug-macos-builds-on-nightly/14016)

> Before: Incremental build: 3.1s After: Incremental build: 1.9s
>
> — [internals.rust-lang.org/t/help-test-faster-incremental-debug-macos-…](https://internals.rust-lang.org/t/help-test-faster-incremental-debug-macos-builds-on-nightly/14016)

> project is 26k lines of rust.
>
> — [internals.rust-lang.org/t/help-test-faster-incremental-debug-macos-…](https://internals.rust-lang.org/t/help-test-faster-incremental-debug-macos-builds-on-nightly/14016)

> We haven't run extensive benchmarks, but have seen a lot of reports of people's builds being a lot faster on macOS with this behavior.
>
> — [blog.rust-lang.org/2021/03/25/Rust-1.51.0/](https://blog.rust-lang.org/2021/03/25/Rust-1.51.0/)

> macOS targets now default to unpacked split-debuginfo.
>
> — [doc.rust-lang.org/cargo/CHANGELOG.html](https://doc.rust-lang.org/cargo/CHANGELOG.html)

> The default value for this option is unpacked on macOS for profiles that have debug information otherwise enabled.
>
> — [doc.rust-lang.org/cargo/reference/profiles.html](https://doc.rust-lang.org/cargo/reference/profiles.html)

</details>
