# nr (package.json and multi-manifest task runner)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Native task runner that execs package.json (and Makefile, justfile, Python launcher) scripts directly, cutting about 100 ms of npm start-up per run; its 66x headline is measured against pnpm.

| | |
|---|---|
| **Beats** | npm run (npm, the default Node.js runner); the headline ratio is against pnpm run, with yarn, node --run and bun alongside; poetry run, pdm run and pipenv run for Python projects |
| **Claimed result** | Median of 10 hyperfine runs of `echo test` on macOS 26.5.1 (Apple Silicon), speedup column relative to pnpm: nr 3.7ms (66.4x), bun 7.3ms (34.0x), node --run 24ms (10.2x), npm 109ms (2.3x), yarn 127ms (1.9x), pnpm 247ms (1.0x). Against npm about 29x and against node --run about 6.5x (derived from page data). Python launchers: pdm run 570ms vs 5.1ms (~110x), poetry run 561ms vs 26ms (~22x), pipenv run 253ms vs 5.3ms (~47x). |
| **Workload** | Running a package.json script whose body is `echo test`, so the time is the runner's own start-up and dispatch; for Python, running a project script through each launcher versus nr exec'ing it in the project virtualenv. |
| **Metric** | wall time per invocation (ms, median) |
| **Hardware** | Apple Silicon Mac (model not stated) |
| **OS** | macOS 26.5.1 |
| **Measured** | 2026 |
| **Last commit** | 2026-07-05 |
| **Platforms** | macOS, Linux, and Windows through Git Bash or WSL |
| **Install** | curl -fsSL https://raw.githubusercontent.com/dawsbot/nr/main/install.sh \| sh, or cargo build --release from a clone |
| **Links** | [repository](https://github.com/dawsbot/nr) · [benchmark](https://github.com/dawsbot/nr/blob/40568b193cec96c8a2d651c77dd86918a6e81839/README.md) |

## Verdict

The measured overhead is real: launching a trivial script took 3.7 ms with nr against 109 ms with npm. But the '66x faster' headline is against pnpm, the slowest runner in the table; against npm it is about 29x, against Node's built-in node --run about 6.5x and against bun 2x. nr also skips pre/post lifecycle scripts and workspaces, which npm runs, and the gap is a fixed ~100 ms per invocation, not a speedup of the task itself.

**Why tier C:** First-party README with a hyperfine method and the OS version, and benchmark scripts in the repository, but no CPU model or rustc version and a trivial `echo test` workload.

## Use it when

- You run short scripts many times (pre-commit steps, agent loops, watch tasks) where ~100 ms of launcher start-up per call adds up
- You want one command across npm, Make, just, Cargo and Python launcher projects

## Skip it when

- Your scripts rely on pre/post lifecycle hooks or npm workspaces, which nr doesn't run
- Your tasks take seconds or more: the saving is a constant per invocation
- You already use node --run (Node 22+) or bun, which close most of the gap

## How it is fast

npm, yarn and pnpm boot Node.js and load their own code before running a script. nr is a small native binary that reads only the scripts field, puts node_modules/.bin on PATH and replaces itself with the command through exec(), skipping /bin/sh when the script has no shell metacharacters. For poetry, pdm and pipenv projects it finds the virtualenv and execs the script without starting a Python launcher.

## What it costs

- Not a full npm run: no lifecycle scripts, no workspaces, no npm config or environment variables beyond PATH
- Installed by a curl-to-shell script or from source rather than a package registry

## Problems with the evidence

- The speedup column is normalized to pnpm, the slowest runner measured, not to npm
- The workload is `echo test`, so it measures launcher overhead only
- Described by its author as experimental ('Works on my machine'); the repository has no LICENSE file, only a README statement

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-08</summary>

> | nr | 3.7ms | **66.4x** | 393KB |
>
> — [github.com/dawsbot/nr/blob/40568b193cec96c8a2d651c77dd86918a6e81839…](https://github.com/dawsbot/nr/blob/40568b193cec96c8a2d651c77dd86918a6e81839/README.md)

> | bun | 7.3ms | 34.0x | 60MB |
>
> — [github.com/dawsbot/nr/blob/40568b193cec96c8a2d651c77dd86918a6e81839…](https://github.com/dawsbot/nr/blob/40568b193cec96c8a2d651c77dd86918a6e81839/README.md)

> | node --run | 24ms | 10.2x | N/A |
>
> — [github.com/dawsbot/nr/blob/40568b193cec96c8a2d651c77dd86918a6e81839…](https://github.com/dawsbot/nr/blob/40568b193cec96c8a2d651c77dd86918a6e81839/README.md)

> | npm | 109ms | 2.3x | 18MB |
>
> — [github.com/dawsbot/nr/blob/40568b193cec96c8a2d651c77dd86918a6e81839…](https://github.com/dawsbot/nr/blob/40568b193cec96c8a2d651c77dd86918a6e81839/README.md)

> | yarn | 127ms | 1.9x | 5MB |
>
> — [github.com/dawsbot/nr/blob/40568b193cec96c8a2d651c77dd86918a6e81839…](https://github.com/dawsbot/nr/blob/40568b193cec96c8a2d651c77dd86918a6e81839/README.md)

> | pnpm | 247ms | 1.0x | 19MB |
>
> — [github.com/dawsbot/nr/blob/40568b193cec96c8a2d651c77dd86918a6e81839…](https://github.com/dawsbot/nr/blob/40568b193cec96c8a2d651c77dd86918a6e81839/README.md)

> *Median of 10 runs measured with [hyperfine](https://github.com/sharkdp/hyperfine) (`--shell=none`) running `echo test` on macOS 26.5.1 (Apple Silicon). Your mileage may vary.*
>
> — [github.com/dawsbot/nr/blob/40568b193cec96c8a2d651c77dd86918a6e81839…](https://github.com/dawsbot/nr/blob/40568b193cec96c8a2d651c77dd86918a6e81839/README.md)

> | `pdm run` | 570ms | 5.1ms | **~110x** |
>
> — [github.com/dawsbot/nr/blob/40568b193cec96c8a2d651c77dd86918a6e81839…](https://github.com/dawsbot/nr/blob/40568b193cec96c8a2d651c77dd86918a6e81839/README.md)

> | `poetry run` | 561ms | 26ms | **~22x** |
>
> — [github.com/dawsbot/nr/blob/40568b193cec96c8a2d651c77dd86918a6e81839…](https://github.com/dawsbot/nr/blob/40568b193cec96c8a2d651c77dd86918a6e81839/README.md)

> | `pipenv run` | 253ms | 5.3ms | **~47x** |
>
> — [github.com/dawsbot/nr/blob/40568b193cec96c8a2d651c77dd86918a6e81839…](https://github.com/dawsbot/nr/blob/40568b193cec96c8a2d651c77dd86918a6e81839/README.md)

> - No `pre`/`post` lifecycle scripts (use `nr pretest && nr test` if needed)
>
> — [github.com/dawsbot/nr/blob/40568b193cec96c8a2d651c77dd86918a6e81839…](https://github.com/dawsbot/nr/blob/40568b193cec96c8a2d651c77dd86918a6e81839/README.md)

> - No workspaces support
>
> — [github.com/dawsbot/nr/blob/40568b193cec96c8a2d651c77dd86918a6e81839…](https://github.com/dawsbot/nr/blob/40568b193cec96c8a2d651c77dd86918a6e81839/README.md)

> Experimental. Works on my machine.
>
> — [github.com/dawsbot/nr/blob/40568b193cec96c8a2d651c77dd86918a6e81839…](https://github.com/dawsbot/nr/blob/40568b193cec96c8a2d651c77dd86918a6e81839/README.md)

> ## License MIT
>
> — [github.com/dawsbot/nr/blob/40568b193cec96c8a2d651c77dd86918a6e81839…](https://github.com/dawsbot/nr/blob/40568b193cec96c8a2d651c77dd86918a6e81839/README.md)

</details>
