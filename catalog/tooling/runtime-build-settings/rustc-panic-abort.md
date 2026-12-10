# panic = "abort" in the release profile

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Build settings for faster binaries](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Ships with Rust · `Rust` · 🟢 active

> Aborting instead of unwinding on panic shrinks binaries; the runtime gain is slight, 1% to 3% CPU in one measured web server.

| | |
|---|---|
| **Beats** | cargo build --release with the default panic = "unwind" |
| **Claimed result** | No numbers: 'might reduce binary size and increase runtime speed slightly' (Rust Performance Book); 'another small reduction in warm build time' (third-party warm-build test) |
| **Workload** | Release builds with panic = "abort" against unwinding; one measured application (mergeable-rs webhook handling, process CPU per request and binary size) |
| **Metric** | time; binary size |
| **Platforms** | All targets |
| **Install** | [profile.release] panic = "abort" |
| **Links** | [documentation](https://doc.rust-lang.org/cargo/reference/profiles.html) · [benchmark](https://nnethercote.github.io/perf-book/build-configuration.html) |

## Verdict

The Rust Performance Book only says it might increase runtime speed slightly, and the one independent application measurement found puts the gain at 1% to 3% of CPU time. The measurable effects reported are smaller binaries and slightly faster builds, and it changes program behaviour.

**Why tier B:** One independent application measurement (mergeable-rs, November 2026, median of 5 interleaved runs) gives runtime numbers for panic = "abort" against unwinding; the official sources give directions only.

## Use it when

- Binaries that never catch panics and want smaller output

## Skip it when

- Code that uses catch_unwind, or servers that isolate panics per request or thread
- Libraries whose users may rely on unwinding
- Tests, benchmarks, build scripts and proc macros, which ignore the setting anyway

## How it is fast

With unwinding, the compiler emits landing pads and unwind tables so destructors run while a panic propagates. With abort, a panic ends the process at once, so that code is not generated; the main reported effect is a smaller binary.

## What it costs

- Destructors do not run on panic
- No recovery with catch_unwind

## Problems with the evidence

- Only one published runtime measurement was found, a single web server on Apple Silicon; treat any speed gain as small and unproven for your program
- Independent measurement (November 2026, the mergeable-rs GitHub webhook server, Apple Silicon under macOS, fat LTO and codegen-units=1, process CPU time per webhook sampled with ps, median of 5 interleaved runs of 20,000 webhooks): panic = "abort" cut CPU per webhook from 392 to 380 µs on the read path and 654 to 649 µs on the write path (about 3% and 1%) and the binary from 12.1 to 10.3 MB; the project kept unwinding because an abort would take down the whole server.

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-10</summary>

> This might reduce binary size and increase runtime speed slightly, and may even reduce compile times slightly.
>
> — [nnethercote.github.io/perf-book/build-configuration.html](https://nnethercote.github.io/perf-book/build-configuration.html)

> which from my measurements gives another small reduction in warm build time.
>
> — [davidlattimore.github.io/posts/2024/02/04/speeding-up-the-rust-edit…](https://davidlattimore.github.io/posts/2024/02/04/speeding-up-the-rust-edit-build-run-cycle.html)

> Tests, benchmarks, build scripts, and proc macros ignore the panic setting.
>
> — [doc.rust-lang.org/cargo/reference/profiles.html](https://doc.rust-lang.org/cargo/reference/profiles.html)

> so the metric is the app process's own CPU time per webhook (sampled with ps), median of 5 interleaved runs.
>
> — [raw.githubusercontent.com/Ch4s3r/mergeable-rs/41fc45e76f0e3ad82dbd9…](https://raw.githubusercontent.com/Ch4s3r/mergeable-rs/41fc45e76f0e3ad82dbd9f2d8b795d74fc62833a/BENCHMARK.md)

> | fat LTO + codegen-units=1 + lazy log payloads, panic=unwind (**chosen**) | 392 (-3%) | 654 (-6%) | 12.1 MB (-27%) | 45 s |
>
> — [raw.githubusercontent.com/Ch4s3r/mergeable-rs/41fc45e76f0e3ad82dbd9…](https://raw.githubusercontent.com/Ch4s3r/mergeable-rs/41fc45e76f0e3ad82dbd9f2d8b795d74fc62833a/BENCHMARK.md)

> | same with panic=abort | 380 (-6%) | 649 (-7%) | 10.3 MB | 42 s |
>
> — [raw.githubusercontent.com/Ch4s3r/mergeable-rs/41fc45e76f0e3ad82dbd9…](https://raw.githubusercontent.com/Ch4s3r/mergeable-rs/41fc45e76f0e3ad82dbd9f2d8b795d74fc62833a/BENCHMARK.md)

> `panic = "abort"` (1-3% more, but a panic in one webhook would abort the whole server instead of failing that webhook)
>
> — [raw.githubusercontent.com/Ch4s3r/mergeable-rs/41fc45e76f0e3ad82dbd9…](https://raw.githubusercontent.com/Ch4s3r/mergeable-rs/41fc45e76f0e3ad82dbd9f2d8b795d74fc62833a/BENCHMARK.md)

> Apple Silicon, macOS, release build.
>
> — [raw.githubusercontent.com/Ch4s3r/mergeable-rs/41fc45e76f0e3ad82dbd9…](https://raw.githubusercontent.com/Ch4s3r/mergeable-rs/41fc45e76f0e3ad82dbd9f2d8b795d74fc62833a/BENCHMARK.md)

</details>
