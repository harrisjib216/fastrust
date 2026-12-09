# ttfx (TerminalTextEffects ported to Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Single-binary Rust port of TerminalTextEffects whose README measures it rendering animations 174x-1,387x faster than the Python original with pacing off, and starting in 0.8 ms instead of 66 ms.

| | |
|---|---|
| **Beats** | TerminalTextEffects 0.15.0 (tte, the Python package it ports) on CPython 3.14.7, run with the same effect, canvas and seed |
| **Claimed result** | 423× geometric mean over the 35 effects that run to completion (median 439×, range 174×–1,387×), whole-animation render at 200×50 with pacing disabled: beams 7,193 ms vs 8.2 ms (876×), print 8,020 ms vs 5.8 ms (1,387×), spray 3,364 ms vs 19.4 ms (174×). Startup to draw a single character 0.8 ms vs 66 ms. |
| **Workload** | Each of TTE's effects rendered over 46 lines of 190 characters on a 200x50 canvas with --frame-rate 0, seed 1, output to /dev/null; matrix and thunderstorm run for a fixed wall-clock time and get no ratio. |
| **Metric** | wall time per complete animation (ms) |
| **Hardware** | AMD Ryzen 9 9955HX, both processes pinned with taskset |
| **OS** | Linux |
| **Toolchain** | Release profile with lto = true, codegen-units = 1, panic = abort (rustc version not stated); CPython 3.14.7 |
| **Measured** | 2026 |
| **Last commit** | 2026-10-25 |
| **Platforms** | Linux and macOS (CI on both); a static musl build is about 3.3 MB |
| **Install** | git clone https://github.com/omacom-io/ttfx && cargo build --release (not on crates.io) |
| **Links** | [repository](https://github.com/omacom-io/ttfx) · [benchmark](https://github.com/omacom-io/ttfx/blob/14ed2742596f0056b13e25d14a83ea851adc2294/README.md) |

## Verdict

The README's per-effect table puts ttfx 174x to 1,387x ahead of Python TTE on whole-animation render time, with versions, CPU and a reproduction script given. The measurement disables frame pacing, so it is throughput; at a normal frame rate both play the animation in about the same wall time, and what a user sees day to day is the startup gap (0.8 ms against 66 ms) and far less CPU.

**Why tier C:** First-party README with the CPU, tool and interpreter versions and a public script (tools/fx/speed.py), but no rustc version, a single machine, and Python timed best of two runs.

## Use it when

- You pipe text through tte in a shell prompt, motd or login script and the interpreter start-up and install step are the cost
- You render effects off-line (frame rate 0) or on slow or battery-powered machines where tte's CPU use shows

## Skip it when

- You use TTE as a Python library inside your own program; ttfx is a command-line tool only
- You expect a paced animation to finish sooner: at a normal frame rate the effect takes as long as its frames dictate in either implementation

## How it is fast

The Python package spends about 65 ms importing before the first frame and then computes every character's path, easing and gradient per frame through Python objects. ttfx compiles the same effects, engine and option set into one native binary with no interpreter, so per-frame work is plain arithmetic over arrays; frames are byte-identical to the Python output for the same input and seed.

## What it costs

- A port maintained outside upstream: new TTE effects or options arrive only when ported
- No Python API; not published on crates.io or PyPI, so it is built from source

## Problems with the evidence

- Throughput is measured with pacing disabled (--frame-rate 0), which is not how the tool is normally run
- The README says both tools were pinned to two cores, while the docstring of tools/fx/speed.py says one core
- Python was timed best of two runs and ttfx best of five, on one machine; no rustc version is given
- matrix and thunderstorm read the wall clock and have no comparable number

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-08</summary>

> | beams | 754 | 7,193 ms | 8.2 ms | **876×** |
>
> — [github.com/omacom-io/ttfx/blob/14ed2742596f0056b13e25d14a83ea851adc…](https://github.com/omacom-io/ttfx/blob/14ed2742596f0056b13e25d14a83ea851adc2294/README.md)

> | print | 10,065 | 8,020 ms | 5.8 ms | **1,387×** |
>
> — [github.com/omacom-io/ttfx/blob/14ed2742596f0056b13e25d14a83ea851adc…](https://github.com/omacom-io/ttfx/blob/14ed2742596f0056b13e25d14a83ea851adc2294/README.md)

> | spray | 718 | 3,364 ms | 19.4 ms | **174×** |
>
> — [github.com/omacom-io/ttfx/blob/14ed2742596f0056b13e25d14a83ea851adc…](https://github.com/omacom-io/ttfx/blob/14ed2742596f0056b13e25d14a83ea851adc2294/README.md)

> **ttfx is 423× faster than Python TTE** (geometric mean over the 35 effects that run to completion; median 439×, range 174×–1,387×). Starting up to draw a single character takes 0.8 ms against 66 ms.
>
> — [github.com/omacom-io/ttfx/blob/14ed2742596f0056b13e25d14a83ea851adc…](https://github.com/omacom-io/ttfx/blob/14ed2742596f0056b13e25d14a83ea851adc2294/README.md)

> 200×50 cells (46 lines of 190 characters), pacing disabled so this measures throughput rather than `sleep()`
>
> — [github.com/omacom-io/ttfx/blob/14ed2742596f0056b13e25d14a83ea851adc…](https://github.com/omacom-io/ttfx/blob/14ed2742596f0056b13e25d14a83ea851adc2294/README.md)

> Measured on an AMD Ryzen 9 9955HX with ttfx 0.5.0 against TerminalTextEffects 0.15.0 on CPython 3.14.7, both pinned to two cores, output to `/dev/null`: ttfx best of five runs, Python best of two.
>
> — [github.com/omacom-io/ttfx/blob/14ed2742596f0056b13e25d14a83ea851adc…](https://github.com/omacom-io/ttfx/blob/14ed2742596f0056b13e25d14a83ea851adc2294/README.md)

> an interpreter, an install step, and ~65 ms of import before the first frame
>
> — [github.com/omacom-io/ttfx/blob/14ed2742596f0056b13e25d14a83ea851adc…](https://github.com/omacom-io/ttfx/blob/14ed2742596f0056b13e25d14a83ea851adc2294/README.md)

> output to /dev/null, pinned to one core, best of N runs.
>
> — [github.com/omacom-io/ttfx/blob/14ed2742596f0056b13e25d14a83ea851adc…](https://github.com/omacom-io/ttfx/blob/14ed2742596f0056b13e25d14a83ea851adc2294/tools/fx/speed.py)

> lto = true
>
> — [github.com/omacom-io/ttfx/blob/14ed2742596f0056b13e25d14a83ea851adc…](https://github.com/omacom-io/ttfx/blob/14ed2742596f0056b13e25d14a83ea851adc2294/Cargo.toml)

</details>
