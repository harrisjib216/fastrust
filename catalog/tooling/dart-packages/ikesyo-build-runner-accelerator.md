# build_runner_accelerator (Rust frontend for Dart's build_runner)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Dart and Flutter packages](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (build planner and incremental state) with a Dart worker` · `MIT` · 🟢 active

> Rust plans and tracks Dart code generation while a Dart worker runs the builders; no-op and one-file rebuilds 3-5x faster than stock build_runner, clean builds about 1.2x.

| | |
|---|---|
| **Beats** | Stock build_runner 2.16.2 (Dart's code-generation runner for json_serializable, Freezed, Riverpod and similar) |
| **Claimed result** | Wall seconds, median of three, stock build_runner vs accelerator, 500 feature modules (1,001 sources): clean (AOT-cold) 49.486 vs 40.748 (1.21x); no-op 1.329 vs 0.288 (4.62x); one-file edit 1.810 vs 0.549 (3.29x); broad edit 10.165 vs 5.550 (1.83x). README, user-reported real Flutter app: cache-warm clean builds 2.6× faster; clean with analyzer caches cleared about 1.1×; no-op 2.2–4.1× |
| **Workload** | A generated pure-Dart app of 500 feature modules, each with a JSON model, a Freezed union and a Riverpod provider (1,001 sources, 1,001 generated outputs, about 8 MB of generated code); clean, no-op, one-file and broad-edit builds. |
| **Metric** | build time (wall seconds) |
| **Hardware** | AMD EPYC 9V74, 3 visible CPUs with a 2-CPU cgroup quota, 8 GiB memory limit |
| **OS** | Debian 13 Linux x64 |
| **Toolchain** | Dart 3.13.3; Rust/Cargo 1.98.1 release frontend; build_runner 2.16.2, analyzer 14.5.0; accelerator 0.16.0 with its default two workers |
| **Measured** | 2026-10-24 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Dart >=3.11 with build_runner >=2.15.3 <2.18.0; validated builder configurations only |
| **Install** | Add build_runner_accelerator to the project's dev dependencies alongside build_runner and run builds through its launcher (see the README) |
| **Links** | [repository](https://github.com/ikesyo/build_runner_accelerator) · [documentation](https://github.com/ikesyo/build_runner_accelerator/blob/16a530288cec097989a335921126546b523d56c9/README.md) · [benchmark](https://github.com/ikesyo/build_runner_accelerator/blob/16a530288cec097989a335921126546b523d56c9/docs/benchmarks.md) |

## Verdict

The project's claims are modest and its synthetic benchmark supports them: on a 500-feature Freezed/json_serializable/Riverpod app, clean builds are 1.21x faster (49.5 vs 40.7 s) while no-op builds are 4.62x and one-file edits 3.29x faster. The 2.6x cache-warm clean build on a real Flutter app is a user report without repeat counts, and clean builds with caches cleared are only about 1.1x.

**Why tier A:** First-party, but with public generators and benchmark scripts, the fixture lockfile, Dart, Rust and build_runner versions, and the host CPU and cgroup limits stated; three samples per case with min-max ranges.

## Use it when

- Flutter or Dart apps with heavy code generation (Freezed, json_serializable, Riverpod) where watch or incremental rebuilds dominate
- CI runs that are mostly no-op or small-change builds

## Skip it when

- Builders outside its validated compatibility inventory
- Mostly clean builds from cold caches, where the gain is about 1.1-1.2x

## How it is fast

Stock build_runner spends much of an incremental run in Dart deciding what to rebuild: loading the asset graph, hashing inputs and checking each action. The accelerator moves action planning and the incremental state into a native frontend and only sends actions that must run to a Dart worker using build_runner's own APIs, so no-op and small-edit builds skip most of that overhead. Clean builds are dominated by the generators themselves, which still run in Dart.

## What it costs

- A separate frontend tied to a narrow range of build_runner versions
- Shared-library parts supported only within a documented boundary

## Problems with the evidence

- The synthetic app is simpler than real projects; the authors say results do not predict other projects or OSes
- The 2.6x real-app figure is user-reported without repeat count or variance

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-09</summary>

> A Rust-accelerated frontend for [build_runner](https://pub.dev/packages/build_runner).
>
> — [github.com/ikesyo/build_runner_accelerator/blob/16a530288cec097989a…](https://github.com/ikesyo/build_runner_accelerator/blob/16a530288cec097989a335921126546b523d56c9/README.md)

> **cache-warm clean builds were 2.6× faster** than stock build_runner (repeat count and variability not reported).
>
> — [github.com/ikesyo/build_runner_accelerator/blob/16a530288cec097989a…](https://github.com/ikesyo/build_runner_accelerator/blob/16a530288cec097989a335921126546b523d56c9/README.md)

> caches cleared were approximately **1.1× faster**, and no-op builds were **2.2–4.1× faster**.
>
> — [github.com/ikesyo/build_runner_accelerator/blob/16a530288cec097989a…](https://github.com/ikesyo/build_runner_accelerator/blob/16a530288cec097989a335921126546b523d56c9/README.md)

> ## Mixed application comparison (2026-10-24)
>
> — [github.com/ikesyo/build_runner_accelerator/blob/16a530288cec097989a…](https://github.com/ikesyo/build_runner_accelerator/blob/16a530288cec097989a335921126546b523d56c9/docs/benchmarks.md)

> It uses **500 feature modules**, with three repeats of four build cases.
>
> — [github.com/ikesyo/build_runner_accelerator/blob/16a530288cec097989a…](https://github.com/ikesyo/build_runner_accelerator/blob/16a530288cec097989a335921126546b523d56c9/docs/benchmarks.md)

> There are **1,001 Dart sources and 1,001 generated outputs**, totaling about
>
> — [github.com/ikesyo/build_runner_accelerator/blob/16a530288cec097989a…](https://github.com/ikesyo/build_runner_accelerator/blob/16a530288cec097989a335921126546b523d56c9/docs/benchmarks.md)

> - Host: Debian 13 Linux x64, AMD EPYC 9V74; 3 visible CPUs, cgroup quota 2 CPUs,
>
> — [github.com/ikesyo/build_runner_accelerator/blob/16a530288cec097989a…](https://github.com/ikesyo/build_runner_accelerator/blob/16a530288cec097989a335921126546b523d56c9/docs/benchmarks.md)

> - Dart 3.13.3; Rust/Cargo 1.98.1 release frontend; build_runner 2.16.2,
>
> — [github.com/ikesyo/build_runner_accelerator/blob/16a530288cec097989a…](https://github.com/ikesyo/build_runner_accelerator/blob/16a530288cec097989a335921126546b523d56c9/docs/benchmarks.md)

> | Clean (AOT-cold) | 49.486 (47.366–49.610) | 40.748 (39.938–40.861) | 1.21x |
>
> — [github.com/ikesyo/build_runner_accelerator/blob/16a530288cec097989a…](https://github.com/ikesyo/build_runner_accelerator/blob/16a530288cec097989a335921126546b523d56c9/docs/benchmarks.md)

> | no-op | 1.329 (1.319–1.367) | 0.288 (0.270–0.303) | 4.62x |
>
> — [github.com/ikesyo/build_runner_accelerator/blob/16a530288cec097989a…](https://github.com/ikesyo/build_runner_accelerator/blob/16a530288cec097989a335921126546b523d56c9/docs/benchmarks.md)

> | one-file | 1.810 (1.801–1.900) | 0.549 (0.534–0.563) | 3.29x |
>
> — [github.com/ikesyo/build_runner_accelerator/blob/16a530288cec097989a…](https://github.com/ikesyo/build_runner_accelerator/blob/16a530288cec097989a335921126546b523d56c9/docs/benchmarks.md)

> | broad | 10.165 (10.025–10.703) | 5.550 (5.372–6.026) | 1.83x |
>
> — [github.com/ikesyo/build_runner_accelerator/blob/16a530288cec097989a…](https://github.com/ikesyo/build_runner_accelerator/blob/16a530288cec097989a335921126546b523d56c9/docs/benchmarks.md)

> than a production application; the results do not predict other projects or OSes.
>
> — [github.com/ikesyo/build_runner_accelerator/blob/16a530288cec097989a…](https://github.com/ikesyo/build_runner_accelerator/blob/16a530288cec097989a335921126546b523d56c9/docs/benchmarks.md)

</details>
