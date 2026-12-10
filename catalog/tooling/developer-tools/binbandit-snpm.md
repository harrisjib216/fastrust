# snpm (JavaScript package manager)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> A Rust package manager for Node.js with a pnpm-style store whose homepage claims cold installs in half pnpm's time, without versions or method.

| | |
|---|---|
| **Beats** | pnpm (version not stated), with npm and Yarn alongside, installing a React app on a cold cache |
| **Claimed result** | Cold-cache install, React app with 300+ dependencies: snpm 14.3s vs pnpm 28.4s vs Yarn 38.7s vs npm 45.2s ('50% faster than pnpm'); warm-cache install 1.2s (snpm only) |
| **Workload** | Installing a React application's 300+ dependencies with an empty package cache (and, for snpm only, with a warm cache) |
| **Metric** | install wall time |
| **Hardware** | MacBook Pro M1 |
| **OS** | macOS |
| **Toolchain** | Node 20.x; package-manager versions not stated |
| **Last commit** | 2026-09-02 |
| **Platforms** | macOS, Linux, Windows (via the npm package) |
| **Install** | npm install -g snpm |
| **Links** | [repository](https://github.com/binbandit/snpm) · [documentation](https://snpm.io) · [benchmark](https://snpm.io) |

## Verdict

snpm's homepage shows a cold-cache install of a React app with 300+ dependencies in 14.3s against 28.4s for pnpm, 38.7s for Yarn and 45.2s for npm ('50% faster than pnpm'), on a MacBook Pro M1 with Node 20.x. No package-manager versions, run counts, lockfile state or raw results are published, the repository's hyperfine harness keeps no results, and the page predates pnpm 12's Rust rewrite (August 2026). The page also describes 'No virtual store complexity' while the current README describes a node_modules/.snpm virtual store, so the marketing has not tracked the code.

**Why tier D:** First-party marketing figures with no versions, method or raw data; a benchmark script exists in the repository but its results are not published.

## Use it when

- You want to try a pnpm-like workflow with install scripts blocked by default and a minimum package age
- Your project can live with snpm's own lockfile after importing a pnpm, Bun, Yarn or npm one

## Skip it when

- You need exact pnpm behaviour: the README says it does not claim perfect drop-in parity
- You are choosing on speed: compare against pnpm 12 and Bun on your own project, since the published figures predate pnpm 12

## How it is fast

It is a native binary with a pnpm-style global content store, parallel registry fetches up to a concurrency limit and lockfile-derived integrity markers that let a repeat install exit early when nothing changed.

## What it costs

- Writes its own snpm-lock.yaml rather than keeping pnpm-lock.yaml
- Young project with calendar-versioned releases

## Problems with the evidence

- Homepage-only numbers with no versions, run counts or raw results
- Measured before pnpm 12 replaced pnpm's Node.js implementation with Rust
- The repository's bench.sh notes that a cold install must clear snpm's tarball cache or snpm extracts from disk while pnpm and Bun re-download; whether the homepage run did so is not stated

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> Install time 1.2s 50% faster than pnpm
>
> — [snpm.io](https://snpm.io)

> Benchmark: React app with 300+ dependencies
>
> — [snpm.io](https://snpm.io)

> Cold cache install 14.3s vs pnpm 50% faster Warm cache install 1.2s
>
> — [snpm.io](https://snpm.io)

> Install speed (cold cache) 14.3s 45.2s 38.7s 28.4s
>
> — [snpm.io](https://snpm.io)

> Feature snpm npm yarn pnpm
>
> — [snpm.io](https://snpm.io)

> Benchmarked on MacBook Pro M1, Node 20.x
>
> — [snpm.io](https://snpm.io)

> No virtual store complexity
>
> — [snpm.io](https://snpm.io)

> a `node_modules/.snpm` virtual store
>
> — [github.com/binbandit/snpm/blob/6ea7961de8ca2413b29ab710a3898f52ca07…](https://github.com/binbandit/snpm/blob/6ea7961de8ca2413b29ab710a3898f52ca07eb9f/README.md)

> It is compatibility-focused, but it is not claiming perfect drop-in parity yet.
>
> — [github.com/binbandit/snpm/blob/6ea7961de8ca2413b29ab710a3898f52ca07…](https://github.com/binbandit/snpm/blob/6ea7961de8ca2413b29ab710a3898f52ca07eb9f/README.md)

> # Downloaded tarball blobs. A cold install must re-fetch these, otherwise snpm # extracts from local disk while pnpm and bun re-download over the network.
>
> — [github.com/binbandit/snpm/blob/6ea7961de8ca2413b29ab710a3898f52ca07…](https://github.com/binbandit/snpm/blob/6ea7961de8ca2413b29ab710a3898f52ca07eb9f/benchmarks/bench.sh)

</details>
