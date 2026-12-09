# Nx (monorepo task runner with a Rust core)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Build systems and monorepo task runners](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust core (hashing, file watching, task and cache bookkeeping) through napi-rs, with TypeScript plugins on Node.js` · `MIT` · 🟢 active

> JavaScript monorepo task runner whose hashing and file watching are in Rust; replays fully cached builds 5x-7x faster than Turborepo and Lage in two runs of the same benchmark.

| | |
|---|---|
| **Beats** | Turborepo 2.x and Lage (Microsoft's JavaScript task runner) replaying fully cached builds; Lerna 8, which runs tasks through Nx, in the third-party run; for the Rust hasher, Nx's earlier git-based hasher |
| **Claimed result** | large-monorepo (Nx's benchmark, M2 Max MacBook Pro, macOS 14): average lage time 1258.6, turbo 1432.4, nx 191.7 (ms); nx is 6.57x faster than lage and 7.47x faster than turbo. ImBIOS/monorepo-benchmarks (third party, GitHub Actions): lage 11830.6, turbo 9992.2, lerna (powered by nx) 3407.0, nx 1849.4; nx is 6.4x faster than lage, 5.4x faster than turbo, 1.8x faster than lerna. Nx 15.8 Rust hasher vs git hasher: 17ms vs 24ms on a small repo, 50ms vs 69ms on the Nx repo, 72ms vs 330ms on Windows. Hasher 1.4x faster on Linux and macOS, 4.6x on Windows (derived from page data) |
| **Workload** | A generated monorepo of 5 Next.js apps, each built from 20 app-specific libraries, plus 5 shared libraries, every library holding 250 small components (about 26k components). The cache is warmed first, then build is run for every project 10 times and the wall time averaged: the measurement is how quickly each tool works out what to restore from its local cache and restores it. Nx runs with its daemon. The hasher figures are average file-hashing times on a small repo and on the Nx repository. |
| **Metric** | wall time per fully cached run (ms, mean of 10 runs, lower is better) |
| **Hardware** | M2 Max MacBook Pro (Nx's run); GitHub Actions ubuntu-latest runner (ImBIOS) |
| **OS** | macOS 14 Sonoma (Nx's run); Ubuntu (ImBIOS) |
| **Toolchain** | nx 20.5.0-beta.2, turbo 2.4.1, lage 2.12.19, concurrency 10 (Nx's run, 2025-02-12); the ImBIOS run's versions are not recorded (its package.json at the pinned commit has nx 21.3.0, turbo 2.5.5, lerna 8.2.3, lage 2.14.6); Nx 15.8 for the hasher figures |
| **Measured** | 2025-02-12 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux, macOS and Windows on x86-64 and ARM64 (prebuilt native bindings) |
| **Install** | npx nx@latest init, or npm add -D nx |
| **Links** | [repository](https://github.com/nrwl/nx) · [documentation](https://nx.dev/) · [benchmark](https://github.com/vsavkin/large-monorepo/blob/264da142a8696e3647216eb0525c15bd61ab9da8/README.md) |

## Verdict

On a generated 26k-component Next.js monorepo where every task is already cached, Nx's own benchmark has Nx replaying the build in 191.7 ms against 1432.4 ms for Turborepo and 1258.6 ms for Lage (7.47x and 6.57x), and a third party's automated fork of that benchmark on GitHub Actions found the same order: 1849.4 ms against 9992.2 ms for Turborepo (5.4x), 11830.6 ms for Lage (6.4x) and 3407.0 ms for Lerna (1.8x). The lead holds, but only for the overhead of deciding what to restore and restoring it; it says nothing about running uncached tasks, which is where most build time goes.

**Why tier B:** The repeat is by a third party (ImBIOS/monorepo-benchmarks) with public scripts, fixed GitHub Actions runners and per-run raw results, but it reuses the design of Nx's own benchmark, and the tool versions of the published run are not recorded. Nx's original run names the machine and versions; the hasher figures are first-party with no method.

## Use it when

- Large JavaScript or TypeScript monorepos where many tasks are cache hits and the runner's own overhead shows
- Windows development, where the Rust hasher's lead over the git hasher was largest

## Skip it when

- Your build time is in the tasks themselves (compiling, bundling, testing uncached): cache-replay speed does not change that
- Small repositories: the gap is a second or so per fully cached run, which the benchmark's own README calls likely fast enough for a lot of small and mid-size repos

## How it is fast

Nx keeps a daemon that holds the project graph and file hashes in memory and updates them incrementally from a Rust file watcher, so a run starts with most of the work already done. File hashing moved from git to a Rust hasher in Nx 15.8, and more of the task bookkeeping (cache, task hashing, terminal handling) now runs in native code loaded into Node.js.

## What it costs

- A background daemon and a local database for cache metadata
- Platform-specific native binaries in the npm package
- More configuration surface (plugins, inferred targets) than a plain script runner

## Problems with the evidence

- The benchmark was written by Nx's co-founder; the third-party repeat is a fork of the same design, so the scenario (fully cached, Next.js apps, daemon on) is Nx's choice
- Only full cache hits are measured: no uncached, partially cached or incremental runs, and no remote cache
- The ImBIOS README dates its results January 17, 2025 while its results file is dated 2025-06-24 with the same numbers, and the run's tool versions are not recorded
- Turborepo cut its task-graph time by 81-91% in March 2026, after both runs, so the gap to current Turborepo may be smaller
- The hasher figures are first-party with no method, and the 15.8 post notes the Rust hasher was slightly slower on large repositories with no changes

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-08</summary>

> Built with Rust for performance, extensible via TypeScript.
>
> — [github.com/nrwl/nx/blob/e638f7c306e12abef2789f288c9e1d10e092cb79/RE…](https://github.com/nrwl/nx/blob/e638f7c306e12abef2789f288c9e1d10e092cb79/README.md)

> `npm run benchmark` runs the benchmark. The following numbers produced by an M2Max MBP on macOS 14 (Sonoma).
>
> — [github.com/vsavkin/large-monorepo/blob/264da142a8696e3647216eb0525c…](https://github.com/vsavkin/large-monorepo/blob/264da142a8696e3647216eb0525c15bd61ab9da8/README.md)

> - **average lage time is: 1258.6** - **average turbo time is: 1432.4** - **average nx time is: 191.7** - **nx is 6.57x faster than lage** - **nx is 7.47x faster than turbo**
>
> — [github.com/vsavkin/large-monorepo/blob/264da142a8696e3647216eb0525c…](https://github.com/vsavkin/large-monorepo/blob/264da142a8696e3647216eb0525c15bd61ab9da8/README.md)

> The cache restoration Turborepo provides is likely to be fast enough for a lot of small and mid-size repos.
>
> — [github.com/vsavkin/large-monorepo/blob/264da142a8696e3647216eb0525c…](https://github.com/vsavkin/large-monorepo/blob/264da142a8696e3647216eb0525c15bd61ab9da8/README.md)

> console.log(`The command ran in ${a.getTime() - b.getTime()}ms`);
>
> — [github.com/vsavkin/large-monorepo/blob/264da142a8696e3647216eb0525c…](https://github.com/vsavkin/large-monorepo/blob/264da142a8696e3647216eb0525c15bd61ab9da8/benchmark.js)

> "nx": "20.5.0-beta.2",     "lage": "2.12.19",     "turbo": "2.4.1",
>
> — [github.com/vsavkin/large-monorepo/blob/264da142a8696e3647216eb0525c…](https://github.com/vsavkin/large-monorepo/blob/264da142a8696e3647216eb0525c15bd61ab9da8/package.json)

> We benchmark how quickly Turbo/Nx/Lerna/Lage/Moon can figure out what needs to be restored from the cache and restores it.
>
> — [github.com/ImBIOS/monorepo-benchmarks/blob/c84308f9e8672c9ab637b8aa…](https://github.com/ImBIOS/monorepo-benchmarks/blob/c84308f9e8672c9ab637b8aa4386b21b7ca124af/README.md)

> These are the numbers using GitHub Actions runner:  - average lage time is: 11830.6 - average turbo time is: 9992.2 - average lerna (powered by nx) time is: 3407.0 - average moon time is: TBD (pending benchmark) - average nx time is: 1849.4 - nx is 6.4x faster than lage - nx is 5.4x faster than turbo - nx is 1.8x faster than lerna (powered by nx)
>
> — [github.com/ImBIOS/monorepo-benchmarks/blob/c84308f9e8672c9ab637b8aa…](https://github.com/ImBIOS/monorepo-benchmarks/blob/c84308f9e8672c9ab637b8aa4386b21b7ca124af/README.md)

> ## Benchmark & Results (January 17, 2025)
>
> — [github.com/ImBIOS/monorepo-benchmarks/blob/c84308f9e8672c9ab637b8aa…](https://github.com/ImBIOS/monorepo-benchmarks/blob/c84308f9e8672c9ab637b8aa4386b21b7ca124af/README.md)

> "timestamp": "2025-06-24T06:55:42.662Z"
>
> — [github.com/ImBIOS/monorepo-benchmarks/blob/c84308f9e8672c9ab637b8aa…](https://github.com/ImBIOS/monorepo-benchmarks/blob/c84308f9e8672c9ab637b8aa4386b21b7ca124af/previous-benchmark-results.json)

> avg. time for rust hasher: 17ms avg. time for git hasher: 24ms we also tried it on the nx repository itself: rust hasher: 50ms git hasher: 69ms when running these tests on windows (not wsl), the nx repo hashing timings turned out to be rust hasher: 72ms git hasher: 330ms
>
> — [nx.dev/blog/nx-15-8-rust-hasher-nx-console-for-intellij-deno-node-a…](https://nx.dev/blog/nx-15-8-rust-hasher-nx-console-for-intellij-deno-node-and-storybook)

> nx 15.8 - rust hasher, nx console for intellij, deno, node and storybook
>
> — [nx.dev/blog/nx-15-8-rust-hasher-nx-console-for-intellij-deno-node-a…](https://nx.dev/blog/nx-15-8-rust-hasher-nx-console-for-intellij-deno-node-and-storybook)

> right now, we only observed the rust hasher to be slightly slower on large repositories when you don't have any changes.
>
> — [nx.dev/blog/nx-15-8-rust-hasher-nx-console-for-intellij-deno-node-a…](https://nx.dev/blog/nx-15-8-rust-hasher-nx-console-for-intellij-deno-node-and-storybook)

> turborepo is now 81-91% faster to compute its task graph in our repositories, scaling with repo size.
>
> — [vercel.com/blog/making-turborepo-ninety-six-percent-faster-with-age…](https://vercel.com/blog/making-turborepo-ninety-six-percent-faster-with-agents-sandboxes-and-humans)

</details>
