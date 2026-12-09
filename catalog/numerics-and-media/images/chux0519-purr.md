# purr / purrmitive (primitive image approximation)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Images](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `BSD-3-Clause` · 🔴 abandoned

> Rust port of Fogleman's primitive; the author's hyperfine run is 1.2x to 3.9x faster than the Go original at the same search budget.

| | |
|---|---|
| **Beats** | primitive, Michael Fogleman's Go tool that approximates an image with geometric shapes |
| **Claimed result** | 100 shapes: combo 10.256 s vs 15.068 s; rect 6.224 s vs 7.505 s; beziers 3.050 s vs 11.951 s; rotatedellipse 12.282 s vs 27.795 s (purr vs primitive). That is 1.2x to 3.9x faster (derived from page data) |
| **Workload** | Approximate one input PNG with 100 shapes (-n 100) in each of the nine shape modes |
| **Metric** | Wall-clock time per run (hyperfine mean) |
| **Toolchain** | cargo build --release; primitive installed with go get (versions not stated) |
| **Last commit** | 2021-11-18 |
| **Platforms** | Any Rust target (CLI, Rust library and a work-in-progress C library) |
| **Install** | cargo install purrmitive (binary: purr) |
| **Links** | [repository](https://github.com/chux0519/purr) · [documentation](https://docs.rs/purrmitive) · [benchmark](https://github.com/chux0519/purr/blob/bd12fbb3025bae8cdeba44b559eb969736649d4f/purrmitive/README.md) |

## Verdict

With 100 shapes per mode, the author's hyperfine table has purr faster than the Go original in all nine modes, from 7.505 s to 6.224 s for rectangles up to 11.951 s to 3.050 s for Bezier curves. The search budget is the same on both sides: purr's hill-climbing model is built with n=1000, m=16, age=100, the values primitive hard-codes, and both default to one worker per CPU with the same 256-pixel working size. The README credits part of the gain to skipping primitive's next-step buffer copy. Both projects are dormant, so this is a historical result.

**Why tier C:** First-party hyperfine table with the exact commands; no hardware, OS or compiler versions.

## Use it when

- Generating primitive-style shape art in a Rust program or from the CLI
- Bezier, rotated-ellipse or polygon modes, where the measured gap is largest

## Skip it when

- You need primitive's other output formats or features exactly as the Go tool has them

## How it is fast

The same random-sample-then-hill-climb search as primitive, parallelised across worker threads, with the energy (difference) function computed without materialising primitive's separate next-step buffer.

## What it costs

- A smaller, less-used port of the original tool

## Problems with the evidence

- First-party, one machine, hardware not stated
- Results are randomised, so the two tools do not produce identical images
- Both projects are dormant: purr since 2021 and primitive's last release is older

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-09</summary>

> Purr is faster than the original implementation.
>
> — [github.com/chux0519/purr/blob/bd12fbb3025bae8cdeba44b559eb969736649…](https://github.com/chux0519/purr/blob/bd12fbb3025bae8cdeba44b559eb969736649d4f/purrmitive/README.md)

> > hyperfine --parameter-scan m 0 8 -D 1 './target/release/purr -i ./assets/input.png -o assets/purr.{m}.png -n 100 -m {m}' '~/go/bin/primitive -i ./assets/input.png -o assets/primitive.{m}.png -n 100 -m {m}' --export-json benchmark.json
>
> — [github.com/chux0519/purr/blob/bd12fbb3025bae8cdeba44b559eb969736649…](https://github.com/chux0519/purr/blob/bd12fbb3025bae8cdeba44b559eb969736649d4f/purrmitive/README.md)

> |purr|combo| 10.256 ± 0.385|9.202|10.467|
>
> — [github.com/chux0519/purr/blob/bd12fbb3025bae8cdeba44b559eb969736649…](https://github.com/chux0519/purr/blob/bd12fbb3025bae8cdeba44b559eb969736649d4f/purrmitive/README.md)

> |primitive|combo| 15.068 ± 0.213|14.785|15.405|
>
> — [github.com/chux0519/purr/blob/bd12fbb3025bae8cdeba44b559eb969736649…](https://github.com/chux0519/purr/blob/bd12fbb3025bae8cdeba44b559eb969736649d4f/purrmitive/README.md)

> |purr|rect| 6.224 ± 0.087|6.132|6.380|
>
> — [github.com/chux0519/purr/blob/bd12fbb3025bae8cdeba44b559eb969736649…](https://github.com/chux0519/purr/blob/bd12fbb3025bae8cdeba44b559eb969736649d4f/purrmitive/README.md)

> |primitive|rect| 7.505 ± 0.105|7.388|7.765|
>
> — [github.com/chux0519/purr/blob/bd12fbb3025bae8cdeba44b559eb969736649…](https://github.com/chux0519/purr/blob/bd12fbb3025bae8cdeba44b559eb969736649d4f/purrmitive/README.md)

> |purr|beziers| 3.050 ± 0.127|2.815|3.223|
>
> — [github.com/chux0519/purr/blob/bd12fbb3025bae8cdeba44b559eb969736649…](https://github.com/chux0519/purr/blob/bd12fbb3025bae8cdeba44b559eb969736649d4f/purrmitive/README.md)

> |primitive|beziers| 11.951 ± 0.173|11.563|12.114|
>
> — [github.com/chux0519/purr/blob/bd12fbb3025bae8cdeba44b559eb969736649…](https://github.com/chux0519/purr/blob/bd12fbb3025bae8cdeba44b559eb969736649d4f/purrmitive/README.md)

> |purr|rotatedellipse| 12.282 ± 0.166|11.942|12.496|
>
> — [github.com/chux0519/purr/blob/bd12fbb3025bae8cdeba44b559eb969736649…](https://github.com/chux0519/purr/blob/bd12fbb3025bae8cdeba44b559eb969736649d4f/purrmitive/README.md)

> |primitive|rotatedellipse| 27.795 ± 0.401|27.273|28.694|
>
> — [github.com/chux0519/purr/blob/bd12fbb3025bae8cdeba44b559eb969736649…](https://github.com/chux0519/purr/blob/bd12fbb3025bae8cdeba44b559eb969736649d4f/purrmitive/README.md)

> let mut model = PurrHillClimbModel::new(ctx, 1000, 16, 100);
>
> — [github.com/chux0519/purr/blob/bd12fbb3025bae8cdeba44b559eb969736649…](https://github.com/chux0519/purr/blob/bd12fbb3025bae8cdeba44b559eb969736649d4f/purrmitive/src/bin/purr.rs)

> state := model.runWorkers(shapeType, alpha, 1000, 100, 16)
>
> — [github.com/fogleman/primitive/blob/0373c216458be1c4b40655b796a3aefe…](https://github.com/fogleman/primitive/blob/0373c216458be1c4b40655b796a3aefedf8b7d23/primitive/model.go)

</details>
