# Cargo's sparse registry protocol for crates.io (default since Rust 1.70)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Compile times](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Ships with Rust · `Rust` · 🟢 active

> Since Rust 1.70, Cargo fetches only the crates.io index files a project needs over HTTPS instead of cloning the whole git index, cutting cold index updates from minutes to seconds.

| | |
|---|---|
| **Beats** | Cargo's git index for crates.io, a local clone of the whole rust-lang/crates.io-index repository updated by git fetch: the default before Rust 1.70 |
| **Claimed result** | cargo update on one project: 4.924s with the git index vs 0.245s with sparse (about 20x, derived from page data); an index update that took 10+ minutes finished in less than 10 seconds; CI index update and crate download: 75s vs 21s; Bazel rules_rust version resolution: 2-4 minutes down to <10 seconds; full git clone of the index: 215MiB vs about 39MiB for every index file compressed individually, as of the RFC. Slower against an up-to-date git index: cargo update 0.3s (git) vs 1.0s (sparse); miri install 718.3 ms (git) vs 1.340 s (sparse) |
| **Workload** | Resolving and fetching crates.io dependencies (cargo update, cargo fetch, cargo install and CI builds) with the nightly -Z sparse-registry flag in 2022 and the opt-in protocol setting in 2023, reported by individual testers: a personal project, a host with a stale index, Databend's CI, Bazel's rules_rust and Miri's install script |
| **Metric** | time |
| **Toolchain** | Cargo nightly with -Z sparse-registry (June to September 2022); Rust 1.68 beta and stable with CARGO_REGISTRIES_CRATES_IO_PROTOCOL=sparse (2023) |
| **Measured** | 2022-07 |
| **Platforms** | All hosts; needs HTTPS access to index.crates.io |
| **Install** | Default for crates.io since Rust 1.70.0 (opt-in since 1.68.0); revert with [registries.crates-io] protocol = "git" or CARGO_REGISTRIES_CRATES_IO_PROTOCOL=git |
| **Links** | [documentation](https://blog.rust-lang.org/2023/06/01/Rust-1.70.0/) · [benchmark](https://internals.rust-lang.org/t/call-for-testing-cargo-sparse-registry/16862?page=2) |

## Verdict

Testers reported large wins whenever the git index was missing or out of date: cargo update in 0.245 s against 4.924 s, a 10-minute index update done in under 10 seconds, CI index fetches cut from 75 s to 21 s and Bazel version resolution from 2-4 minutes to under 10 seconds. Against an up-to-date git index the 2022 nightly was slower (cargo update 1.0 s against 0.3 s; Miri's install 1.340 s against 718.3 ms on a poor connection). It has been the default since Rust 1.70.0 (2023-06-01), so current Cargo already has it.

**Why tier B:** Reports from users testing the Rust project's change on its internals forum, independent of the implementers, plus index sizes from the RFC. They are single runs and anecdotes with no hardware or network stated; the Rust blog posts announcing the change give no numbers.

## Use it when

- Always on for crates.io since Rust 1.70; nothing to enable
- CI jobs and fresh machines with no cached ~/.cargo/registry, where the git index had to be cloned from scratch
- Alternative registries that serve a sparse index, addressed with a sparse+https:// URL

## Skip it when

- A firewall or proxy blocks index.crates.io: keep protocol = "git"
- Tools that read the git index directly (cargo-upgrade and cargo-deny did when sparse launched) need versions that understand the sparse cache

## How it is fast

The git index is one repository listing every version of every crate, so Cargo had to clone all of it (215 MiB of git transfer in 2019, more since) and then fetch and resolve deltas for crates the project never uses. The sparse protocol serves each crate's index file as a static file from a CDN; Cargo requests only the files in the project's dependency graph, many at once over HTTP/2, and revalidates cached files with conditional requests.

## What it costs

- Many small HTTP requests instead of one git fetch: on a high-latency connection a warm update can be slower
- CDN caching delays: a newly published crate may take an extra minute to appear in the index
- Switching protocols changes the cache path, so every dependency is downloaded again once

## Problems with the evidence

- Every number is a single run or an anecdote from a forum post, with no hardware, network or project size stated
- Most reports date from the 2022 nightly, before stabilization; Cargo's sparse client has changed since
- The two measurements where sparse lost both had an up-to-date git index; the gain is from avoiding clones and stale-index fetches
- The index sizes are from the 2019 RFC; the crates.io index has grown since, which widens the gap for cold clones
- The Rust 1.68 and 1.70 announcements promise significant or substantial improvement but publish no measurements

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-05</summary>

> cargo +nightly -Z sparse-registry update took 0.245s total cargo +nightly update took 4.924s total And my crates.io git index was pretty fresh - otherwise, the speed-up may even have been greater.
>
> — [internals.rust-lang.org/t/call-for-testing-cargo-sparse-registry/16…](https://internals.rust-lang.org/t/call-for-testing-cargo-sparse-registry/16862?page=2)

> What was previously taking 10+ minutes was done in less than 10 seconds.
>
> — [internals.rust-lang.org/t/call-for-testing-cargo-sparse-registry/16…](https://internals.rust-lang.org/t/call-for-testing-cargo-sparse-registry/16862?page=2)

> Before this PR: we need 75s (14:11:34 ~ 14:12:49) to update the index and download crates
>
> — [internals.rust-lang.org/t/call-for-testing-cargo-sparse-registry/16…](https://internals.rust-lang.org/t/call-for-testing-cargo-sparse-registry/16862?page=2)

> Within this PR: we need 21s (13:15:30 ~ 13:15:51) to update the index and download crates
>
> — [internals.rust-lang.org/t/call-for-testing-cargo-sparse-registry/16…](https://internals.rust-lang.org/t/call-for-testing-cargo-sparse-registry/16862?page=2)

> Time (mean ± σ): 718.3 ms ± 363.2 ms
>
> — [internals.rust-lang.org/t/call-for-testing-cargo-sparse-registry/16…](https://internals.rust-lang.org/t/call-for-testing-cargo-sparse-registry/16862?page=2)

> Time (mean ± σ): 1.340 s ± 0.666 s
>
> — [internals.rust-lang.org/t/call-for-testing-cargo-sparse-registry/16…](https://internals.rust-lang.org/t/call-for-testing-cargo-sparse-registry/16862?page=2)

> So on average the sparse index is a lot slower, probably because I am currently on a fairly poor internet connection and it makes a lot more queries.
>
> — [internals.rust-lang.org/t/call-for-testing-cargo-sparse-registry/16…](https://internals.rust-lang.org/t/call-for-testing-cargo-sparse-registry/16862?page=2)

> Running cargo update on a fully updated git index too 0.3s and the sparse registry took 1.0s. (of course if I didn't already have the git index it would be massively slower)
>
> — [internals.rust-lang.org/t/call-for-testing-cargo-sparse-registry/16862](https://internals.rust-lang.org/t/call-for-testing-cargo-sparse-registry/16862)

> We are seeing typical version resolution time drop from 2-4 minutes down to <10 seconds.
>
> — [internals.rust-lang.org/t/cargo-sparse-protocol-feedback-thread/18234](https://internals.rust-lang.org/t/cargo-sparse-protocol-feedback-thread/18234)

> Git clone reports downloading 215MiB.
>
> — [github.com/rust-lang/rfcs/blob/3413cff9191dbc3d0f3853d2dca633a48aa2…](https://github.com/rust-lang/rfcs/blob/3413cff9191dbc3d0f3853d2dca633a48aa26fc9/text/2789-sparse-index.md)

> Even in the worst case of downloading the entire index file by file, it should still use significantly less bandwidth than git clone (individually compressed files currently add up to about 39MiB).
>
> — [github.com/rust-lang/rfcs/blob/3413cff9191dbc3d0f3853d2dca633a48aa2…](https://github.com/rust-lang/rfcs/blob/3413cff9191dbc3d0f3853d2dca633a48aa26fc9/text/2789-sparse-index.md)

> Due to this caching, crate updates may take an extra minute to appear in the index.
>
> — [blog.rust-lang.org/2022/06/22/sparse-registry-testing/](https://blog.rust-lang.org/2022/06/22/sparse-registry-testing/)

> Cargo's "sparse" protocol is now enabled by default for reading the index from crates.io.
>
> — [blog.rust-lang.org/2023/06/01/Rust-1.70.0/](https://blog.rust-lang.org/2023/06/01/Rust-1.70.0/)

> One side-effect to note about changing the access method is that this also changes the path to the crate cache, so dependencies will be downloaded anew.
>
> — [blog.rust-lang.org/2023/06/01/Rust-1.70.0/](https://blog.rust-lang.org/2023/06/01/Rust-1.70.0/)

</details>
