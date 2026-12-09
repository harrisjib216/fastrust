# Turborepo (JavaScript monorepo task runner, ported from Go to Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Build systems and monorepo task runners](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust (the port from Go finished in February 2024)` · `MIT` · 🟢 active

> Vercel's monorepo task runner, ported from Go to Rust; its caching skips work, but the port has no published speed-up and on cache replay it trailed Nx 5x-7x in 2025.

| | |
|---|---|
| **Beats** | Turborepo's own Go implementation (1.x) for the port, its earlier Rust releases for the 2026 speed-ups, and Nx, Lerna 8 and Lage on cached builds in third-party benchmarks |
| **Claimed result** | Vercel (turbo 2.8 canaries): task-graph computation 81-91% faster in Vercel's repositories and up to 96% on others; time to first task 11x faster; before, task-graph cost on the 1,000-package monorepo was around 10 seconds on an M4 Pro Max. Go-to-Rust port: no numbers published. Cache replay of a generated Next.js monorepo, average of 10 runs: Nx's benchmark (turbo 2.4.1, M2 Max) turbo 1432.4 ms, lage 1258.6, nx 191.7; ImBIOS (GitHub Actions) turbo 9992.2, lage 11830.6, lerna (powered by nx) 3407.0, nx 1849.4. Turbo slower than Nx by 7.5x and 5.4x, than Lerna by 2.9x, and within 0.85x-1.18x of Lage (derived from page data) |
| **Workload** | Vercel: turbo run build --dry and time to first task on Vercel's own monorepos (one with over 1,000 packages), on a laptop and then in Vercel Sandboxes with hyperfine (2 warm-ups, 15 runs), comparing builds of main against branches. Cross-tool: the generated Next.js monorepo of Nx's large-monorepo benchmark (5 apps, 105 libraries, about 26k components) with every build task already cached, timing how quickly each tool restores the whole build. |
| **Metric** | wall time (lower is better) |
| **Hardware** | M4 Pro Max laptop (Vercel); M2 Max MacBook Pro (Nx's run); GitHub Actions ubuntu-latest runner (ImBIOS) |
| **OS** | macOS (Vercel, Nx's run); Ubuntu (ImBIOS) |
| **Toolchain** | turbo 2.8.x canaries (Vercel, March 2026); turbo 2.4.1, nx 20.5.0-beta.2, lage 2.12.19 (Nx's run, February 2025); ImBIOS run versions not recorded (package.json at the pinned commit: turbo 2.5.5, nx 21.3.0, lerna 8.2.3, lage 2.14.6) |
| **Measured** | 2026-03-30 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux, macOS and Windows on x86-64 and ARM64 |
| **Install** | npm i turbo (or pnpm add -D turbo), then turbo run <task> |
| **Links** | [repository](https://github.com/vercel/turborepo) · [documentation](https://turborepo.dev/docs) · [benchmark](https://vercel.com/blog/making-turborepo-ninety-six-percent-faster-with-agents-sandboxes-and-humans) |

## Verdict

Turborepo's speed comes from caching and parallel task scheduling, and Vercel published no numbers for what the Go-to-Rust port (finished in February 2024) bought; a conference summary says only a slight improvement. Its 2026 figures (task graph 81-91% faster, time to first task 11x) compare turbo with its own earlier Rust releases. In the two cache-replay benchmarks that include it, turbo 2.4 and 2.5 were 7.5x and 5.4x slower than Nx, 2.9x slower than Nx-powered Lerna, and level with the JavaScript-based Lage, so being written in Rust did not make it the fastest runner on this workload.

**Why tier B:** The cross-tool figures are a third party's automated run on GitHub Actions with public scripts (plus Nx's own run of the same design); Vercel's figures are first-party, measured on one laptop and in sandboxes with hyperfine against unpublished repositories.

## Use it when

- JavaScript or TypeScript monorepos run with plain workspace scripts, where caching and a remote cache let CI skip unchanged packages
- You want a small configuration surface (one turbo.json) rather than a plugin system

## Skip it when

- Cache-replay overhead on a large repo is your bottleneck: Nx replayed the same cached build 5x-7x faster in 2025 runs
- You need distributed task execution across machines: Turborepo caches remotely but does not distribute tasks

## How it is fast

Turborepo hashes each task's inputs and replays stored outputs and logs from a local or remote cache instead of running the task, and schedules uncached tasks in parallel along the package graph. The 2026 work parallelised building the git index, glob walking and lockfile parsing, hashed by reference instead of cloning maps, and swapped twox-hash for xxhash-rust. Being in Rust is not what makes it skip work; the port was done for maintainability and sharing code with Turbopack.

## What it costs

- Every task must be declared in turbo.json, with outputs listed for files to be cached
- The remote cache is Vercel's service by default; self-hosting needs a compatible server

## Problems with the evidence

- No published benchmark of the Rust port against the Go version; a GitNation summary of the team's talk says the full Rust version was only slightly faster, limited by syscalls and the caching strategy
- Vercel's 81-91%, 11x and 96% figures compare turbo with its own earlier releases, on Vercel's and customers' repositories that are not public
- The cross-tool numbers predate the March 2026 work and measure only fully cached runs of a benchmark written by Nx's co-founder; the ImBIOS run is a third-party fork of it
- Lerna 8 runs tasks through Nx, so its lead over turbo in the ImBIOS run is Nx's

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-08</summary>

> developers, ci, and agents never do the same work twice.
>
> — [turborepo.dev/](https://turborepo.dev/)

> we've finished porting turborepo, the high performance javascript and typescript build system , from go to rust. this lays the groundwork for better performance, improved stability, and powerful new features.
>
> — [vercel.com/blog/finishing-turborepos-migration-from-go-to-rust](https://vercel.com/blog/finishing-turborepos-migration-from-go-to-rust)

> while the rust-go sandwich and shim resulted in some performance impact, the full rust implementation showed a slight performance improvement, although not significantly higher due to turbo repo's syscall overhead and caching strategy.
>
> — [gitnation.com/contents/porting-turborepo-to-rust](https://gitnation.com/contents/porting-turborepo-to-rust)

> turborepo is now 81-91% faster to compute its task graph in our repositories, scaling with repo size. on our 1,000+ package monorepo, turbo run now feels instant. time to first task is now 11x faster.
>
> — [vercel.com/blog/making-turborepo-ninety-six-percent-faster-with-age…](https://vercel.com/blog/making-turborepo-ninety-six-percent-faster-with-agents-sandboxes-and-humans)

> i found the performance improvement could get as high as 96% depending on the size and complexity of the repository.
>
> — [vercel.com/blog/making-turborepo-ninety-six-percent-faster-with-age…](https://vercel.com/blog/making-turborepo-ninety-six-percent-faster-with-agents-sandboxes-and-humans)

> on our 1,000-package monorepo, that cost was around 10 seconds on an m4 pro max.
>
> — [vercel.com/blog/making-turborepo-ninety-six-percent-faster-with-age…](https://vercel.com/blog/making-turborepo-ninety-six-percent-faster-with-agents-sandboxes-and-humans)

> "name" : "turbo 2.8.21-canary.9"
>
> — [vercel.com/blog/making-turborepo-ninety-six-percent-faster-with-age…](https://vercel.com/blog/making-turborepo-ninety-six-percent-faster-with-agents-sandboxes-and-humans)

> pr #11874 replaced twox-hash , one of our rust dependency crates, with xxhash-rust .
>
> — [vercel.com/blog/making-turborepo-ninety-six-percent-faster-with-age…](https://vercel.com/blog/making-turborepo-ninety-six-percent-faster-with-agents-sandboxes-and-humans)

> parallelization was the largest. building the git index, walking the filesystem for glob matches, pars
>
> — [vercel.com/blog/making-turborepo-ninety-six-percent-faster-with-age…](https://vercel.com/blog/making-turborepo-ninety-six-percent-faster-with-agents-sandboxes-and-humans)

> - **average lage time is: 1258.6** - **average turbo time is: 1432.4** - **average nx time is: 191.7** - **nx is 6.57x faster than lage** - **nx is 7.47x faster than turbo**
>
> — [github.com/vsavkin/large-monorepo/blob/264da142a8696e3647216eb0525c…](https://github.com/vsavkin/large-monorepo/blob/264da142a8696e3647216eb0525c15bd61ab9da8/README.md)

> `npm run benchmark` runs the benchmark. The following numbers produced by an M2Max MBP on macOS 14 (Sonoma).
>
> — [github.com/vsavkin/large-monorepo/blob/264da142a8696e3647216eb0525c…](https://github.com/vsavkin/large-monorepo/blob/264da142a8696e3647216eb0525c15bd61ab9da8/README.md)

> "nx": "20.5.0-beta.2",     "lage": "2.12.19",     "turbo": "2.4.1",
>
> — [github.com/vsavkin/large-monorepo/blob/264da142a8696e3647216eb0525c…](https://github.com/vsavkin/large-monorepo/blob/264da142a8696e3647216eb0525c15bd61ab9da8/package.json)

> console.log(`The command ran in ${a.getTime() - b.getTime()}ms`);
>
> — [github.com/vsavkin/large-monorepo/blob/264da142a8696e3647216eb0525c…](https://github.com/vsavkin/large-monorepo/blob/264da142a8696e3647216eb0525c15bd61ab9da8/benchmark.js)

> These are the numbers using GitHub Actions runner:  - average lage time is: 11830.6 - average turbo time is: 9992.2 - average lerna (powered by nx) time is: 3407.0 - average moon time is: TBD (pending benchmark) - average nx time is: 1849.4 - nx is 6.4x faster than lage - nx is 5.4x faster than turbo - nx is 1.8x faster than lerna (powered by nx)
>
> — [github.com/ImBIOS/monorepo-benchmarks/blob/c84308f9e8672c9ab637b8aa…](https://github.com/ImBIOS/monorepo-benchmarks/blob/c84308f9e8672c9ab637b8aa4386b21b7ca124af/README.md)

> - **Next.js applications** (favorable for Turborepo) - **Cache restoration scenarios** (core strength of all tools)
>
> — [github.com/ImBIOS/monorepo-benchmarks/blob/c84308f9e8672c9ab637b8aa…](https://github.com/ImBIOS/monorepo-benchmarks/blob/c84308f9e8672c9ab637b8aa4386b21b7ca124af/README.md)

</details>
