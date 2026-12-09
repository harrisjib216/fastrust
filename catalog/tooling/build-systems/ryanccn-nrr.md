# nrr (npm script runner)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Build systems and monorepo task runners](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `GPL-3.0-or-later` · 🟢 active

> Runs package.json scripts without starting Node: 1.6 ms per call vs 154.6 ms for npm run and 6.1 ms for node --run on an EC2 t4g.micro.

| | |
|---|---|
| **Beats** | npm run (npm 11.3.0), with yarn 4.9.1, pnpm 10.11.0, node --run (Node 24.0.2), bun 1.2.12, deno 2.2.12 and dum 0.1.20 |
| **Claimed result** | hyperfine, script running `true`, AWS EC2 t4g.micro, mean: nrr 1.6 ms; dum 2.0 ms (relative 1.24); bun 4.2 ms (2.70); node --run 6.1 ms (3.86); deno 9.6 ms (6.11); npm 154.6 ms (98.13); yarn 306.1 ms (194.24); pnpm 463.2 ms (293.90) |
| **Workload** | Running a package.json "dev" script that executes `true`, so the time is the runner's own startup, package.json parsing and shell spawn |
| **Metric** | time (mean wall clock per invocation) |
| **Hardware** | AWS EC2 t4g.micro (2 vCPU AWS Graviton2, burstable) |
| **OS** | Linux |
| **Toolchain** | nrr v0.10.2 release binary; hyperfine --shell=none --warmup=5 |
| **Measured** | 2025-05 |
| **Last commit** | 2026-12-02 |
| **Platforms** | Linux, macOS and Windows; prebuilt binaries, cargo install, Nix |
| **Install** | cargo install nrr (or the install script, release binaries or Nix) |
| **Links** | [repository](https://github.com/ryanccn/nrr) · [documentation](https://docs.rs/crate/nrr/latest) · [benchmark](https://github.com/ryanccn/nrr/blob/dd27922f07d8b777cb92369891ddbb7496150cbd/README.md) |

## Verdict

Running a package.json script that does nothing, nrr took 1.6 ms against 154.6 ms for npm run, 306.1 ms for yarn and 463.2 ms for pnpm, and stayed ahead of node --run (6.1 ms), bun (4.2 ms) and the other Rust runner dum (2.0 ms). The saving is fixed per invocation (about 150 ms against npm), so it matters for scripts called often, not for long builds.

**Why tier A:** First-party, but the exact hyperfine command (warmup 5, --shell=none), the machine (AWS EC2 t4g.micro) and every tool's version are stated, and the script is a trivial `true`; the nrr build flags are not.

## Use it when

- Scripts are invoked many times (watch loops, git hooks, editor tasks, CI steps that chain many short scripts)
- You want npx-like execution of package binaries (nrr exec / nrr x) without npm's startup

## Skip it when

- Your scripts take seconds or minutes: a fixed ~150 ms saving per run is lost in the noise
- You rely on package-manager-specific behaviour such as workspace filtering or yarn/pnpm plugins
- node --run (built into Node 22+) is enough: it is already 25x faster than npm run here

## How it is fast

nrr is a native binary that reads package.json with simd-json, resolves the script (and pre/post scripts), sets up the npm-style environment and PATH, and spawns /bin/sh (cmd.exe on Windows) directly. npm, yarn and pnpm first boot a Node.js runtime and load their own JavaScript before running anything, which is where the 150-460 ms goes.

## What it costs

- Another binary to install on every machine and CI image
- GPL-3.0-or-later, unlike the MIT-licensed package managers

## Problems with the evidence

- A trivial `true` script measures startup only; real scripts spend their time in the command they run
- Measured on a small burstable ARM instance (t4g.micro), where Node.js startup is relatively expensive
- First-party numbers for nrr v0.10.2 from May 2025; the current release is 0.11.0

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-08</summary>

> | **`nrr` v0.10.2**    |    1.6 ± 0.1 |      1.4 |      2.5 |           1.00 | | `dum` v0.1.20        |    2.0 ± 0.1 |      1.8 |      3.8 |    1.24 ± 0.13 | | `bun` v1.2.12        |    4.2 ± 0.5 |      3.9 |     12.3 |    2.70 ± 0.38 | | `node --run` v24.0.2 |    6.1 ± 0.4 |      5.4 |     11.2 |    3.86 ± 0.41 | | `deno` v2.2.12       |    9.6 ± 0.4 |      8.9 |     12.4 |    6.11 ± 0.53 | | `np…
>
> — [github.com/ryanccn/nrr/blob/dd27922f07d8b777cb92369891ddbb7496150cb…](https://github.com/ryanccn/nrr/blob/dd27922f07d8b777cb92369891ddbb7496150cbd/README.md)

> running a simple <code>true</code> script
>
> — [github.com/ryanccn/nrr/blob/dd27922f07d8b777cb92369891ddbb7496150cb…](https://github.com/ryanccn/nrr/blob/dd27922f07d8b777cb92369891ddbb7496150cbd/README.md)

> Benchmarks run on an AWS EC2 <code>t4g.micro</code> instance with the command <code>hyperfine --shell=none --warmup=5 --output=pipe --export-markdown=benchmark.md 'npm run dev' -n 'npm'
>
> — [github.com/ryanccn/nrr/blob/dd27922f07d8b777cb92369891ddbb7496150cb…](https://github.com/ryanccn/nrr/blob/dd27922f07d8b777cb92369891ddbb7496150cbd/README.md)

> nrr initializes and resolves scripts way faster than other package managers and script runners.
>
> — [github.com/ryanccn/nrr/blob/dd27922f07d8b777cb92369891ddbb7496150cb…](https://github.com/ryanccn/nrr/blob/dd27922f07d8b777cb92369891ddbb7496150cbd/README.md)

> simd_json::from_slice(&mut raw).map_err(ParseError)
>
> — [github.com/ryanccn/nrr/blob/dd27922f07d8b777cb92369891ddbb7496150cb…](https://github.com/ryanccn/nrr/blob/dd27922f07d8b777cb92369891ddbb7496150cbd/src/package_json.rs)

> let mut cmd = Command::new("/bin/sh");
>
> — [github.com/ryanccn/nrr/blob/dd27922f07d8b777cb92369891ddbb7496150cb…](https://github.com/ryanccn/nrr/blob/dd27922f07d8b777cb92369891ddbb7496150cbd/src/run/util.rs)

</details>
