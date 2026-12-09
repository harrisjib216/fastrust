# Nub (script runner and bin runner: nub run, nubx)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Build systems and monorepo task runners](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Rust front end for Node.js projects whose script and bin runners dispatch in about 15 ms, 20-30x faster than npm run/npx and pnpm, but only about 2x faster than Node's built-in node --run.

| | |
|---|---|
| **Beats** | npm run / pnpm run for package.json scripts and npx / pnpm exec for local binaries; Node's built-in node --run (Node 22+) and bun as faster alternatives |
| **Claimed result** | Script dispatch (warm, 50 runs, macOS): nub run 14.7 ms, npm run 329.9 ms (22x), pnpm run 442.7 ms (30x); docs add node --run 32.2 ms (2.2x). Local bin: nubx esbuild --version 11 ms vs pnpm exec 191 ms (17x) and npx 226 ms (19x); committed hyperfine JSON for the node --run comparison, converted to ms (derived from page data): nub run 15.8, node --run 30.9, npm run 327, pnpm run 366, so nub run is 1.96x faster than node --run; committed bin-runner JSON converted to ms (derived from page data): nub exec 11.6, bun x 10.6, pnpm exec 175, npm exec 201. |
| **Workload** | Dispatching a no-op package.json script (body: true) in a temporary no-dependency project, and running a pure-shell local node_modules/.bin binary that exits 0, so only the runner's lookup and startup are timed |
| **Metric** | wall time per invocation (hyperfine mean) |
| **Hardware** | a Mac (model not stated) |
| **OS** | macOS |
| **Toolchain** | cargo build --release -p nub-cli (MSRV 1.95; rustc version of the run not stated) |
| **Measured** | 2026-06-17 |
| **Last commit** | 2026-12-08 |
| **Platforms** | macOS, Linux and Windows |
| **Install** | brew install nub (or curl -fsSL https://nubjs.com/install.sh \| bash) |
| **Links** | [repository](https://github.com/nubjs/nub) · [documentation](https://nubjs.com/docs) · [benchmark](https://github.com/nubjs/nub/blob/29c3358be9f7382037bff1f14aee2cebffee0778/README.md) |

## Verdict

Against npm and pnpm the dispatch numbers hold in the authors' committed hyperfine runs (nub run 15.8 ms vs npm run 327 ms and pnpm run 366 ms), but that gap is the Node.js bootstrap the JavaScript runners pay. Node's own node --run, the built-in default since Node 22, measured 30.9 ms in the same run, so nub is about 2x faster than it, not 22x to 30x; the docs say nub 'matches its speed'. bun run (12 ms) and bun x (10.6 ms) were slightly faster than nub in the same harness. The README headline '24x faster pnpm run' also disagrees with its own table (30x vs pnpm, 22x vs npm).

**Why tier C:** First-party; the hyperfine harnesses and raw JSON results are in the repository, but the hardware is given only as macOS and the rustc and Node versions of the runs are not recorded in the README.

## Use it when

- You run many short package.json scripts or local bins (hooks, task loops, agent tool calls) where 300+ ms of npm/pnpm startup per call adds up
- You need pre/post hooks, workspace filters or npm_* environment variables that node --run does not provide

## Skip it when

- Your scripts are long-running builds or tests, where a few hundred milliseconds of dispatch is noise
- node --run already covers your scripts (no lifecycle hooks or workspaces): it is within about 15 ms of nub
- You already use bun, whose run and x commands were as fast or faster in the same harness

## How it is fast

nub run and nubx are a native binary that reads package.json, sets up PATH and the npm_* environment and execs the script or binary directly, without first booting a Node.js process to run the npm or pnpm CLI (npx and pnpm effectively start Node twice).

## What it costs

- Another tool in the chain that reimplements npm/pnpm script semantics, so edge cases can differ from the runner a project was written for
- The install command, runtime augmentation and Node version management come bundled with the runner

## Problems with the evidence

- Only runner overhead is measured, with no-op scripts and a shell-script bin; real script time is unchanged
- The README's 24x headline for pnpm run does not match its own table (30x)
- Run-to-run variation is large: another committed run measured npm run at 130 ms and pnpm run at 174 ms, under half the README's figures
- Machine and Node, npm and pnpm versions are not stated alongside the README tables

## Evidence

<details>
<summary>16 quotes from the sources, checked 2026-12-09</summary>

> nub run dev              # 24× faster pnpm run
>
> — [github.com/nubjs/nub/blob/29c3358be9f7382037bff1f14aee2cebffee0778/…](https://github.com/nubjs/nub/blob/29c3358be9f7382037bff1f14aee2cebffee0778/README.md)

> | `nub run` | 14.7 ms | — | | `npm run` | 329.9 ms | 22× | | `pnpm run` | 442.7 ms | 30× |
>
> — [github.com/nubjs/nub/blob/29c3358be9f7382037bff1f14aee2cebffee0778/…](https://github.com/nubjs/nub/blob/29c3358be9f7382037bff1f14aee2cebffee0778/README.md)

> > script dispatch · warm · 50 runs · macOS
>
> — [github.com/nubjs/nub/blob/29c3358be9f7382037bff1f14aee2cebffee0778/…](https://github.com/nubjs/nub/blob/29c3358be9f7382037bff1f14aee2cebffee0778/README.md)

> | `nubx esbuild --version` | 11 ms | — | | `pnpm exec esbuild --version` | 191 ms | 17× | | `npx esbuild --version` | 226 ms | 19× |
>
> — [github.com/nubjs/nub/blob/29c3358be9f7382037bff1f14aee2cebffee0778/…](https://github.com/nubjs/nub/blob/29c3358be9f7382037bff1f14aee2cebffee0778/README.md)

> { cmd: 'node --run', ms: 32.2, ratio: 2.2 },
>
> — [github.com/nubjs/nub/blob/29c3358be9f7382037bff1f14aee2cebffee0778/…](https://github.com/nubjs/nub/blob/29c3358be9f7382037bff1f14aee2cebffee0778/docs/content/docs/run.mdx)

> The `nub run` command matches its speed in the
>
> — [github.com/nubjs/nub/blob/29c3358be9f7382037bff1f14aee2cebffee0778/…](https://github.com/nubjs/nub/blob/29c3358be9f7382037bff1f14aee2cebffee0778/docs/content/docs/faq.mdx)

> "command": "nub run",       "mean": 0.015790446886666667,
>
> — [github.com/nubjs/nub/blob/29c3358be9f7382037bff1f14aee2cebffee0778/…](https://github.com/nubjs/nub/blob/29c3358be9f7382037bff1f14aee2cebffee0778/tests/bench/script-runner/results/script-runner-vs-node-true-20260617-161804.json)

> "command": "node --run",       "mean": 0.03093150395333333,
>
> — [github.com/nubjs/nub/blob/29c3358be9f7382037bff1f14aee2cebffee0778/…](https://github.com/nubjs/nub/blob/29c3358be9f7382037bff1f14aee2cebffee0778/tests/bench/script-runner/results/script-runner-vs-node-true-20260617-161804.json)

> "command": "npm run",       "mean": 0.3272164830866666,
>
> — [github.com/nubjs/nub/blob/29c3358be9f7382037bff1f14aee2cebffee0778/…](https://github.com/nubjs/nub/blob/29c3358be9f7382037bff1f14aee2cebffee0778/tests/bench/script-runner/results/script-runner-vs-node-true-20260617-161804.json)

> "command": "pnpm run",       "mean": 0.3664549247533334,
>
> — [github.com/nubjs/nub/blob/29c3358be9f7382037bff1f14aee2cebffee0778/…](https://github.com/nubjs/nub/blob/29c3358be9f7382037bff1f14aee2cebffee0778/tests/bench/script-runner/results/script-runner-vs-node-true-20260617-161804.json)

> "command": "nub exec",       "mean": 0.011560362420000003,
>
> — [github.com/nubjs/nub/blob/29c3358be9f7382037bff1f14aee2cebffee0778/…](https://github.com/nubjs/nub/blob/29c3358be9f7382037bff1f14aee2cebffee0778/tests/bench/bin-runner/results/bin-runner-pure-20260617-102251.json)

> "command": "bun x",       "mean": 0.010605354100000002,
>
> — [github.com/nubjs/nub/blob/29c3358be9f7382037bff1f14aee2cebffee0778/…](https://github.com/nubjs/nub/blob/29c3358be9f7382037bff1f14aee2cebffee0778/tests/bench/bin-runner/results/bin-runner-pure-20260617-102251.json)

> "command": "pnpm exec",       "mean": 0.17545535236000007,
>
> — [github.com/nubjs/nub/blob/29c3358be9f7382037bff1f14aee2cebffee0778/…](https://github.com/nubjs/nub/blob/29c3358be9f7382037bff1f14aee2cebffee0778/tests/bench/bin-runner/results/bin-runner-pure-20260617-102251.json)

> "command": "npm exec",       "mean": 0.20118434158000006,
>
> — [github.com/nubjs/nub/blob/29c3358be9f7382037bff1f14aee2cebffee0778/…](https://github.com/nubjs/nub/blob/29c3358be9f7382037bff1f14aee2cebffee0778/tests/bench/bin-runner/results/bin-runner-pure-20260617-102251.json)

> "command": "npm run",       "mean": 0.13014513085999999,
>
> — [github.com/nubjs/nub/blob/29c3358be9f7382037bff1f14aee2cebffee0778/…](https://github.com/nubjs/nub/blob/29c3358be9f7382037bff1f14aee2cebffee0778/tests/bench/script-runner/results/script-runner-pure-20260617-102224.json)

> "command": "pnpm run",       "mean": 0.17408368342,
>
> — [github.com/nubjs/nub/blob/29c3358be9f7382037bff1f14aee2cebffee0778/…](https://github.com/nubjs/nub/blob/29c3358be9f7382037bff1f14aee2cebffee0778/tests/bench/script-runner/results/script-runner-pure-20260617-102224.json)

</details>
