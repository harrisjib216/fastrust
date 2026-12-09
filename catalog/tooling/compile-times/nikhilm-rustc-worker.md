# rustc-worker (Bazel persistent worker for incremental rustc)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Compile times](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🔴 abandoned

> Bazel persistent worker that gives rustc a shared incremental cache; rebuilt one small crate about 2x faster than plain Bazel in 2020, but needs an unmerged rules_rust fork.

| | |
|---|---|
| **Beats** | Bazel rules_rust's default sandboxed rustc actions, which cannot use incremental compilation (cargo build shown alongside) |
| **Claimed result** | ninja-rs debug rebuild after a comment-only change, ThinkPad X230: bazel build without worker 2.47s, with worker 1.2s, cargo build (incremental) 1.65s; post: 'roughly 2x faster' (2.06x derived from page data) |
| **Workload** | Rebuilding the ninja binary of ninja-rs (bazel branch) after a comment-only change to build/src/lib.rs, debug profile |
| **Metric** | build time |
| **Hardware** | Lenovo ThinkPad X230 |
| **Measured** | 2020-09 |
| **Last commit** | 2021-03-06 |
| **Platforms** | Bazel 0.27 or later with the persistentworker branch of nikhilm/rules_rust; a prebuilt Linux binary |
| **Install** | Point io_bazel_rules_rust at the persistentworker branch of nikhilm/rules_rust and add the v0.1.0 rustc-worker binary as an http_file |
| **Links** | [repository](https://github.com/nikhilm/rustc-worker) · [documentation](https://nikhilism.com/post/2020/bazel-persistent-worker-rust/) · [benchmark](https://github.com/nikhilm/rustc-worker/blob/e3bf8e4524d39d703f9a86448d22bf9acd246cb6/README.md) |

## Verdict

On a ThinkPad X230, a comment-only change to ninja-rs rebuilt in 1.2 s with the worker against 2.47 s for plain Bazel and 1.65 s for incremental cargo, about 2x over Bazel. The author calls it not a benchmark: one machine, one crate, one edit. It also needs a branch of a rules_rust fork that the README says must be used until it is merged, and the project has had no commits since March 2021.

**Why tier C:** First-party single timings with machine, project and edit stated; no Bazel or rustc versions and no repeated runs.

## Use it when

- You build Rust with Bazel, iterate on large crates, and can maintain a patched rules_rust

## Skip it when

- You build with cargo, which is incremental by default
- You need something supported: it targets a 2020 fork of rules_rust and is unmaintained
- CI or release builds, where incremental state doesn't help and hermeticity matters more

## How it is fast

Bazel normally runs each rustc action in a fresh sandbox, so incremental compilation state is thrown away. The worker is a thin wrapper that keeps a per-crate -C incremental directory outside the sandbox, so a rebuild reuses unchanged parts of the crate as cargo does.

## What it costs

- Weakens Bazel's sandboxing by sharing a cache across builds
- Not a true persistent compiler: each request still starts rustc

## Problems with the evidence

- A single timing per configuration on one small project; the author says it is not a benchmark
- Relies on rustc's incremental compilation being sound across Bazel's otherwise hermetic actions

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> On my Thinkpad x230, building [ninja-rs](https://github.com/nikhilm/ninja-rs), here are the improvements I see when building the `ninja` binary, with a comment-only change to `build/src/lib.rs`. (Using the `bazel` branch.)
>
> — [github.com/nikhilm/rustc-worker/blob/e3bf8e4524d39d703f9a86448d22bf…](https://github.com/nikhilm/rustc-worker/blob/e3bf8e4524d39d703f9a86448d22bf9acd246cb6/README.md)

> cargo build (incremental by default)  1.65s bazel build (without worker)          2.47s bazel build (with worker)             1.2s
>
> — [github.com/nikhilm/rustc-worker/blob/e3bf8e4524d39d703f9a86448d22bf…](https://github.com/nikhilm/rustc-worker/blob/e3bf8e4524d39d703f9a86448d22bf9acd246cb6/README.md)

> This currently requires a special branch of `rules_rust` until it is accepted and merged into the original rules.
>
> — [github.com/nikhilm/rustc-worker/blob/e3bf8e4524d39d703f9a86448d22bf…](https://github.com/nikhilm/rustc-worker/blob/e3bf8e4524d39d703f9a86448d22bf9acd246cb6/README.md)

> Bazel 0.27 and higher will use workers by default when available.
>
> — [github.com/nikhilm/rustc-worker/blob/e3bf8e4524d39d703f9a86448d22bf…](https://github.com/nikhilm/rustc-worker/blob/e3bf8e4524d39d703f9a86448d22bf9acd246cb6/README.md)

> Rebuilds of ninjars are roughly 2x faster with workers. This is not a benchmark by any means, but clearly there is an improvement.
>
> — [nikhilism.com/post/2020/bazel-persistent-worker-rust/](https://nikhilism.com/post/2020/bazel-persistent-worker-rust/)

</details>
