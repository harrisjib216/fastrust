# headstart (early-metadata pipelining for rustc and cargo)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Compile times](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · No open-source license · `Rust (patches to rustc and cargo)` · 🟢 active

> rustc and cargo patches that start dependent crates on early interface metadata, cutting clean cargo check by up to 54% and cargo build by up to 42% on 16 cores.

| | |
|---|---|
| **Beats** | Upstream cargo check / cargo build behaviour (dependents wait for each dependency's full .rmeta), measured with the same patched rustc and cargo with headstart off; one ripgrep run against rustup's nightly-2026-10-12 |
| **Claimed result** | 13 real projects, 16 cores: up to 54% faster cargo check and up to 42% faster cargo build, none slower; rust-analyzer check 90.1 s vs 41.5 s, build 137.9 s vs 79.9 s; zola check 117.2 s vs 114.7 s (2%), build 0%; on 4 cores rust-analyzer check 24% faster, build 13–15%; ripgrep on 6 cores vs nightly-2026-10-12: check 3.76 s vs 2.64 s, build 7.28 s vs 5.85 s |
| **Workload** | Clean cargo check and cargo build (default dev profile) of 13 open-source projects (rust-analyzer, polars, wasmtime, bevy, zed, lemmy, helix and others) and 21 rustc-perf benchmarks, alternating headstart off and on |
| **Metric** | wall time of clean builds (median of 3 runs for real projects, 5 for rustc-perf) |
| **Hardware** | AMD EPYC 9554P VM, 16 jobs (load average 3-5 from another user); also a 4-core container and a 6-core machine for the nightly comparison |
| **OS** | Linux |
| **Toolchain** | Development rustc and cargo with headstart's 6 rustc and 3 cargo patches (-Zearly-metadata, -Zheadstart), headstart off as baseline; nightly comparison uses a PGO+BOLT build from scripts/release.sh |
| **Measured** | 2026-10 |
| **Last commit** | 2026-10-20 |
| **Platforms** | Linux and macOS (measured on Linux x86_64 and an Apple M2 Max) |
| **Install** | scripts/setup.sh builds the patched rustc and cargo; then cargo check -Zheadstart with RUSTC pointing at the patched compiler |
| **Links** | [repository](https://github.com/powderworkscode/headstart) · [documentation](https://github.com/powderworkscode/headstart/blob/02ec0bf314ca9628844f6dbfdd6cc8a9e7ea1fe7/docs/design.md) · [benchmark](https://github.com/powderworkscode/headstart/blob/02ec0bf314ca9628844f6dbfdd6cc8a9e7ea1fe7/docs/results.md) |

## Verdict

Clean builds of 13 real projects on 16 cores, alternating headstart off and on with the same binaries, were never slower and gained most on deep workspaces: rust-analyzer check 90.1 s to 41.5 s (54%) and build 137.9 s to 79.9 s (42%), while zola, which ends in one big crate, gained 2% and 0%. Against shipped nightly on a 6-core ripgrep build, a PGO+BOLT build of the patched compiler checks in 2.64 s vs 3.76 s and builds in 5.85 s vs 7.28 s. Gains shrink on fewer cores (rust-analyzer check 24% faster on 4), the work is unmerged compiler patches, and a known bug can make a second incremental session panic.

**Why tier A:** Patches, benchmark scripts and the pinned project list are public, and the results name the machine (AMD EPYC 9554P VM, 16 jobs), the run count and the comparison method; written by the author of the patches.

## Use it when

- Your workspace is a deep chain of crates (rust-analyzer, polars and wasmtime style) and clean builds leave cores idle
- You can build and run a patched toolchain for experiments

## Skip it when

- You need a released or rustup toolchain: these are unmerged compiler patches
- Your build ends in one large crate (zola, vaultwarden) or runs on few cores, where gains are small
- You rely on sccache or another rustc wrapper, which turns headstart off

## How it is fast

rustc writes an early .rmeta as soon as item interfaces are type-checked, before function bodies, and cargo starts dependent crates on it; for builds, dependents pause before code generation until the full metadata exists and give their job slot back. Deep chains of workspace crates that used to compile one after another overlap and use otherwise idle cores.

## What it costs

- More memory in use at once and downstream work thrown away when a body has an error
- Errors in dependencies are reported slightly later

## Problems with the evidence

- First-party measurements on a shared VM with load average 3-5; off and on runs alternate so both share the load
- Known bug: a second incremental session of a crate can fail with an SVH mismatch between early and full metadata
- Most timings compare the patched compiler with headstart off and on; only the ripgrep table compares with shipped nightly

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> On rustc's default front end, headstart makes clean builds of 13 real projects (rust-analyzer, zed, bevy, lemmy, polars and others) up to 54% faster for `cargo check`, and up to 42% for `cargo build`. None is slower.
>
> — [github.com/powderworkscode/headstart/blob/02ec0bf314ca9628844f6dbfd…](https://github.com/powderworkscode/headstart/blob/02ec0bf314ca9628844f6dbfdd6cc8a9e7ea1fe7/README.md)

> On 4 cores, rust-analyzer's check is 24% faster and its build 13–15%
>
> — [github.com/powderworkscode/headstart/blob/02ec0bf314ca9628844f6dbfd…](https://github.com/powderworkscode/headstart/blob/02ec0bf314ca9628844f6dbfdd6cc8a9e7ea1fe7/README.md)

> build on 6 cores, against nightly-2026-10-12:
>
> — [github.com/powderworkscode/headstart/blob/02ec0bf314ca9628844f6dbfd…](https://github.com/powderworkscode/headstart/blob/02ec0bf314ca9628844f6dbfdd6cc8a9e7ea1fe7/README.md)

> | nightly | 3.76 s | 7.28 s |
>
> — [github.com/powderworkscode/headstart/blob/02ec0bf314ca9628844f6dbfd…](https://github.com/powderworkscode/headstart/blob/02ec0bf314ca9628844f6dbfdd6cc8a9e7ea1fe7/README.md)

> | `release.sh` rustc, headstart on | 2.64 s | 5.85 s |
>
> — [github.com/powderworkscode/headstart/blob/02ec0bf314ca9628844f6dbfd…](https://github.com/powderworkscode/headstart/blob/02ec0bf314ca9628844f6dbfdd6cc8a9e7ea1fe7/README.md)

> ## Real projects: Linux, AMD EPYC 9554P, 16 jobs, 3 runs
>
> — [github.com/powderworkscode/headstart/blob/02ec0bf314ca9628844f6dbfd…](https://github.com/powderworkscode/headstart/blob/02ec0bf314ca9628844f6dbfdd6cc8a9e7ea1fe7/docs/results.md)

> | rust-analyzer | 90.1 s | 41.5 s | 54% | 137.9 s | 79.9 s | 42% |
>
> — [github.com/powderworkscode/headstart/blob/02ec0bf314ca9628844f6dbfd…](https://github.com/powderworkscode/headstart/blob/02ec0bf314ca9628844f6dbfdd6cc8a9e7ea1fe7/docs/results.md)

> | zola | 117.2 s | 114.7 s | 2% | 126.1 s | 125.9 s | 0% |
>
> — [github.com/powderworkscode/headstart/blob/02ec0bf314ca9628844f6dbfd…](https://github.com/powderworkscode/headstart/blob/02ec0bf314ca9628844f6dbfdd6cc8a9e7ea1fe7/docs/results.md)

> another user's jobs kept the VM's load average at 3–5 before each pass started
>
> — [github.com/powderworkscode/headstart/blob/02ec0bf314ca9628844f6dbfd…](https://github.com/powderworkscode/headstart/blob/02ec0bf314ca9628844f6dbfdd6cc8a9e7ea1fe7/docs/results.md)

> A second incremental session of the same crate can fail with "early and full metadata disagree on the SVH".
>
> — [github.com/powderworkscode/headstart/blob/02ec0bf314ca9628844f6dbfd…](https://github.com/powderworkscode/headstart/blob/02ec0bf314ca9628844f6dbfdd6cc8a9e7ea1fe7/docs/results.md)

</details>
