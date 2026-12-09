# aube (Node.js package manager)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Rust Node.js package manager; its 4x over pnpm uses a global store pnpm leaves off, like-for-like it is 1.5x, and it ties Bun cold. 32x faster than npm warm.

| | |
|---|---|
| **Beats** | npm 11 as the default Node.js package manager; aube's own claims are against pnpm 12 (itself now written in Rust) and Bun |
| **Claimed result** | README: Warm installs are about 4x faster than pnpm and ~1.2x faster than Bun; repeat test commands run up to 5x faster than pnpm and up to 1.9x faster than Bun. Results (medians, ms; aube, aube without global virtual store, bun, deno, pnpm, npm, yarn): fresh install, warm cache 180, 484, 222, 537, 749, 5757, 5376; fresh install, cold cache 1726, 1678, 1715, 1778, 17843, 8386, 9682; dependency update after git pull 160, 232, 146, 260, 470, 2321, 3164; npm install && npm run test 26, 14, 49, 81, 130, 1177, 2452. Warm: aube 4.2x pnpm, 32x npm; without the global virtual store 1.5x pnpm; cold 4.9x npm (derived from page data) |
| **Workload** | Installing a ~1,400-package fixture from a frozen lockfile with node_modules removed, with each tool's store and cache warm or wiped; updating after a commit that bumps ten pinned direct dependencies and adds two; and running install-then-test with everything already installed (the test script is a no-op). Registry is a local hermetic mirror shaped to 500 Mbit/s and 50 ms; samples interleaved in shuffled order, three warm-ups, median reported, timed with tak |
| **Metric** | wall time (median, ms, lower is better) |
| **Hardware** | Intel Core Ultra 5 325, 8 CPUs, 16 GB RAM |
| **OS** | Ubuntu 24.04.4 LTS, Linux 6.8.0-151-generic, x86-64 |
| **Toolchain** | aube 2.11.3, bun 1.4.5, deno 2.9.8, pnpm 12.26.0, npm 11.9.0, yarn 4.19.0, Node.js 24.14.0 |
| **Measured** | 2026-12-04 |
| **Last commit** | 2026-12-07 |
| **Platforms** | Linux, macOS and Windows |
| **Install** | mise use -g aube, Homebrew, npm, cargo, or Linux packages |
| **Links** | [repository](https://github.com/aubepkg/aube) · [documentation](https://aube.sh/) · [benchmark](https://github.com/aubepkg/aube/blob/e924579a9793b8c1332ae22b94508dac9037fe42/benchmarks/results.json) |

## Verdict

aube's README says warm installs are about 4x faster than pnpm and about 1.2x faster than Bun, from its own benchmark on a ~1,400-package fixture (180 ms against 749 ms and 222 ms; npm took 5.76 s). The figures match the published results, but the 4x compares aube with its global virtual store on, its default, against pnpm with its equivalent feature left off; with aube's store off (aube's own CI default) the warm install takes 484 ms, 1.5x faster than pnpm and 2.2x slower than Bun. Cold installs tie with Bun and Deno (about 1.7 s), and Bun is faster after a git pull. Against npm the margins are large in every scenario: 32x warm, 4.9x cold.

**Why tier A:** First-party, but the harness, fixture and raw results are in the repository, with the CPU, OS, kernel, every tool version and the shaped network recorded; there is no independent measurement yet.

## Use it when

- You run install-then-script loops locally (aube test, aubr build) and want the install check to cost tens of milliseconds
- You are on npm and want a pnpm-style store with large warm-install gains, keeping your existing lockfile format

## Skip it when

- You already use pnpm 12 or Bun: like-for-like the warm gap to pnpm is 1.5x, Bun is level cold and faster after a pull
- Cold CI installs are your bottleneck: there aube, Bun and Deno all landed at about 1.7 s

## How it is fast

aube keeps a content-addressable store like pnpm's and, by default, a global virtual store: fully materialized package directories shared across projects, so a warm install links whole directories instead of rebuilding each project's .aube tree. It records an install-state file so aube run and aube test can skip the install check entirely when nothing changed, and as a native binary it avoids Node.js start-up.

## What it costs

- The global virtual store shares package directories across projects, so a change to one shared copy (patching in place) affects every project using it
- Young project with frequent releases

## Problems with the evidence

- First-party benchmark on one machine, a single fixture, and the tool's own author's harness; no independent run yet
- The headline aube row uses its global virtual store while pnpm runs with its equivalent off; pnpm's own benchmark shows its global store alone taking a warm-cache, lockfile reinstall from 386 ms to 163 ms
- pnpm 12's cold install (17.8 s) is twice npm's here, while pnpm's own benchmark has it about 3x faster than npm with a lockfile; the cold-cache pnpm figure may reflect the harness or network shaping more than pnpm
- The install-and-test scenario runs a no-op test script, so it measures command overhead only
- pnpm in this comparison is pnpm 12, itself a Rust rewrite

## Evidence

<details>
<summary>16 quotes from the sources, checked 2026-12-08</summary>

> A Node.js package manager written in Rust.
>
> — [github.com/aubepkg/aube/blob/e924579a9793b8c1332ae22b94508dac9037fe…](https://github.com/aubepkg/aube/blob/e924579a9793b8c1332ae22b94508dac9037fe42/README.md)

> Warm installs are about 4x faster than pnpm and ~1.2x faster than Bun in the current benchmarks. Repeat test commands run up to 5x faster than pnpm and up to 1.9x faster than Bun.
>
> — [github.com/aubepkg/aube/blob/e924579a9793b8c1332ae22b94508dac9037fe…](https://github.com/aubepkg/aube/blob/e924579a9793b8c1332ae22b94508dac9037fe42/README.md)

> "versions": { "aube": "2.11.3", "aube-nogvs": "2.11.3", "bun": "1.4.5", "deno": "2.9.8", "npm": "11.9.0", "pnpm": "12.26.0", "yarn": "4.19.0", "node": "24.14.0" }, "machine": { "os": "linux", "os_version": "Ubuntu 24.04.4 LTS", "kernel": "6.8.0-151-generic", "arch": "x86_64", "cpu": "Intel(R) Core(TM) Ultra 5 325", "cpus": 8, "memory_bytes": 16286969856 }
>
> — [github.com/aubepkg/aube/blob/e924579a9793b8c1332ae22b94508dac9037fe…](https://github.com/aubepkg/aube/blob/e924579a9793b8c1332ae22b94508dac9037fe42/benchmarks/results.json)

> "label": "Fresh install (warm cache)", "values": { "aube": 180, "aube-nogvs": 484, "bun": 222, "deno": 537, "pnpm": 749, "npm": 5757, "yarn": 5376 }
>
> — [github.com/aubepkg/aube/blob/e924579a9793b8c1332ae22b94508dac9037fe…](https://github.com/aubepkg/aube/blob/e924579a9793b8c1332ae22b94508dac9037fe42/benchmarks/results.json)

> "label": "Fresh install (cold cache)", "values": { "aube": 1726, "aube-nogvs": 1678, "bun": 1715, "deno": 1778, "pnpm": 17843, "npm": 8386, "yarn": 9682 }
>
> — [github.com/aubepkg/aube/blob/e924579a9793b8c1332ae22b94508dac9037fe…](https://github.com/aubepkg/aube/blob/e924579a9793b8c1332ae22b94508dac9037fe42/benchmarks/results.json)

> "label": "Dependency update after git pull", "values": { "aube": 160, "aube-nogvs": 232, "bun": 146, "deno": 260, "pnpm": 470, "npm": 2321, "yarn": 3164 }
>
> — [github.com/aubepkg/aube/blob/e924579a9793b8c1332ae22b94508dac9037fe…](https://github.com/aubepkg/aube/blob/e924579a9793b8c1332ae22b94508dac9037fe42/benchmarks/results.json)

> "label": "npm install && npm run test", "values": { "aube": 26, "aube-nogvs": 14, "bun": 49, "deno": 81, "pnpm": 130, "npm": 1177, "yarn": 2452 }
>
> — [github.com/aubepkg/aube/blob/e924579a9793b8c1332ae22b94508dac9037fe…](https://github.com/aubepkg/aube/blob/e924579a9793b8c1332ae22b94508dac9037fe42/benchmarks/results.json)

> "updated": "2026-12-04T08:13:52.720Z"
>
> — [github.com/aubepkg/aube/blob/e924579a9793b8c1332ae22b94508dac9037fe…](https://github.com/aubepkg/aube/blob/e924579a9793b8c1332ae22b94508dac9037fe42/benchmarks/results.json)

> and pnpm's comparable feature is left at pnpm's default of off.
>
> — [github.com/aubepkg/aube/blob/e924579a9793b8c1332ae22b94508dac9037fe…](https://github.com/aubepkg/aube/blob/e924579a9793b8c1332ae22b94508dac9037fe42/docs/benchmarks.md)

> aube turns the global virtual store off under CI, so this row is the closer match for CI installs.
>
> — [github.com/aubepkg/aube/blob/e924579a9793b8c1332ae22b94508dac9037fe…](https://github.com/aubepkg/aube/blob/e924579a9793b8c1332ae22b94508dac9037fe42/docs/benchmarks.md)

> fixed 500 Mbit/s bandwidth and 50 ms latency.
>
> — [github.com/aubepkg/aube/blob/e924579a9793b8c1332ae22b94508dac9037fe…](https://github.com/aubepkg/aube/blob/e924579a9793b8c1332ae22b94508dac9037fe42/docs/benchmarks.md)

> The fixture's `test` script is a no-op `node -e`, so this scenario mostly measures install short-circuiting and script dispatch.
>
> — [github.com/aubepkg/aube/blob/e924579a9793b8c1332ae22b94508dac9037fe…](https://github.com/aubepkg/aube/blob/e924579a9793b8c1332ae22b94508dac9037fe42/docs/benchmarks.md)

> "pnpm12_global_virtual_store": { "version": "12.28.0", "results": { "firstInstall": 4071, "withWarmModules": 3115, "withLockfile": 3162, "withWarmCacheAndModules": 47, "withWarmCache": 460, "withWarmCacheAndLockfile": 163,
>
> — [github.com/pnpm/benchmarks/blob/7b094908b542988094876f59ef2b27a9a02…](https://github.com/pnpm/benchmarks/blob/7b094908b542988094876f59ef2b27a9a020a25f/benchmarks.json)

> "withWarmCacheAndLockfile": 386, "withWarmModulesAndLockfile": 17, "repeatInstall": 15,
>
> — [github.com/pnpm/benchmarks/blob/7b094908b542988094876f59ef2b27a9a02…](https://github.com/pnpm/benchmarks/blob/7b094908b542988094876f59ef2b27a9a020a25f/benchmarks.json)

> "npm": { "version": "12.2.3", "results": { "firstInstall": 43131, "withWarmModules": 895, "withLockfile": 10178,
>
> — [github.com/pnpm/benchmarks/blob/7b094908b542988094876f59ef2b27a9a02…](https://github.com/pnpm/benchmarks/blob/7b094908b542988094876f59ef2b27a9a020a25f/benchmarks.json)

> "pnpm12": { "version": "12.28.0", "results": { "firstInstall": 4129, "withWarmModules": 51, "withLockfile": 3094,
>
> — [github.com/pnpm/benchmarks/blob/7b094908b542988094876f59ef2b27a9a02…](https://github.com/pnpm/benchmarks/blob/7b094908b542988094876f59ef2b27a9a020a25f/benchmarks.json)

</details>
