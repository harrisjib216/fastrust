# rattler (rattler_solve, the resolvo-based conda solver)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (with Python bindings, py-rattler, and the conda-rattler-solver plugin for conda)` · `BSD-3-Clause` · 🟢 active

> Rust crates for conda packages whose solver is now conda's default; on par with libsolv in prefix.dev's 2023 micro-benchmarks and 2.5x faster than libmamba on a large update in conda's CI.

| | |
|---|---|
| **Beats** | libsolv, the C SAT solver behind mamba and conda's libmamba solver (conda's default from 23.10 until rattler's solver replaced it in 26.10) |
| **Claimed result** | prefix.dev (libsolv-c vs libsolv-rs, conda-forge repodata): python=3.9 7.3734 ms vs 4.5831 ms; xtensor, xsimd 5.7521 ms vs 2.7643 ms; tensorflow 654.38 ms vs 371.59 ms; quetz 1.2577 s vs 1.3807 s; tensorboard=2.1.1, grpc-cpp=1.39.1 474.76 ms vs 132.79 ms; 'at least on par'. conda-rattler-solver CI (2026-11-30, run 64, update --all on a large lockfile environment, mean in nanoseconds): libmamba 30122502116.199986 vs rattler 11989120611.200018. That is about 30.1 s vs 12.0 s, 2.5x faster, and the run that followed measured 39.5 s vs 14.2 s, 2.8x (derived from page data) |
| **Workload** | Solving conda environments: five specs against a snapshot of conda-forge repodata (criterion micro-benchmarks), and conda update --all on environments created from lockfiles, with conda's libmamba and rattler solvers selected in turn (pytest-benchmark) |
| **Metric** | solve time |
| **Hardware** | prefix.dev: not stated. conda-rattler-solver CI: GitHub-hosted Ubuntu 22.04 runner |
| **OS** | Ubuntu 22.04 (conda-rattler-solver CI) |
| **Toolchain** | rattler_libsolv_rs as of August 2023 against libsolv's C implementation; conda-rattler-solver on Python 3.13 with the Pixi lockfile (rattler_solve 14.0.0 is current) |
| **Measured** | 2026-11-30 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux, macOS and Windows |
| **Install** | cargo add rattler_solve (and the other rattler crates); in conda 26.10 or later it is the default solver, earlier: conda install conda-rattler-solver and conda config --set solver rattler |
| **Links** | [repository](https://github.com/conda/rattler) · [documentation](https://docs.rs/rattler_solve) · [benchmark](https://github.com/conda/conda-rattler-solver/blob/608c40b0c0f13eebfb921aa025a58b31c4a601db/CONTRIBUTING.md) |

## Verdict

prefix.dev's August 2023 post claimed only that its Rust port of libsolv was at least on par with the C original, and its five solves bear that out: 1.6x to 3.6x faster on four and 0.91x on one (derived from page data). In conda's own CI benchmark for the conda-rattler-solver plugin, an update --all solve of a large lockfile environment took 11.99 s with rattler against 30.12 s with libmamba on 2026-11-30 (2.5x, derived from page data), and conda made rattler's solver its default in 26.10.

**Why tier C:** prefix.dev's comparison is first-party criterion output (cargo bench in the rattler repository) with no machine stated. The conda plugin's pytest-benchmark suite is public and runs on GitHub's Ubuntu 22.04 runners with Python 3.13, but the CPU is not stated, results are published only through Bencher's API, and the plugin lives in the same conda organisation as rattler itself.

## Use it when

- Building conda tooling in Rust or Python (py-rattler) without depending on conda or libmamba
- Large or complex conda environments, where the conda plugin's benchmarks show the biggest gains over libmamba

## Skip it when

- Small solves dominated by repodata download or Python start-up: prefix.dev's micro-benchmarks were in milliseconds for both solvers
- You depend on libsolv-specific features such as RPM's recommends, suggests and obsoletes, which the port left out

## How it is fast

The solver (resolvo, which grew out of rattler_libsolv_rs) is a CDCL SAT solver with 2-literal watching, like libsolv, but written in safe Rust and generic over the package ecosystem. It fetches candidate metadata lazily through a dependency provider, so only the packages a solve touches are loaded, and rattler's repodata gateway reads sparse or sharded repodata instead of parsing whole channel indexes.

## What it costs

- Different but equally valid solutions from libsolv can appear when several package orders satisfy the specs
- A young API: rattler_solve is at major version 14

## Problems with the evidence

- prefix.dev's comparison is from August 2023, against the libsolv port that has since been generalised into resolvo, and states no machine
- conda's CI numbers come from Bencher's API rather than a published report, from shared GitHub runners, and vary between consecutive runs (libmamba 30.1 s and 39.5 s)
- conda's documentation and the plugin README say 'meaningfully faster' but publish no numbers
- The update --all workload includes conda's own Python code around the solver, so the ratio is for conda with each solver, not the solvers alone

## Evidence

<details>
<summary>18 quotes from the sources, checked 2026-12-08</summary>

> # Rattler: Rust crates for fast handling of conda packages
>
> — [github.com/conda/rattler/blob/9d57645f81d7c390e482fba740df093d5b4eb…](https://github.com/conda/rattler/blob/9d57645f81d7c390e482fba740df093d5b4ebc6e/README.md)

> Compared to the original libsolv C implementation, it sometimes wins and sometimes loses, putting it at least on par performance wise according to our benchmark set (using the conda-forge repository).
>
> — [prefix.dev/blog/the_new_rattler_resolver](https://prefix.dev/blog/the_new_rattler_resolver)

> libsolv-c libsolv-rs python=3.9 7.3734 ms 4.5831 ms xtensor, xsimd 5.7521 ms 2.7643 ms tensorflow 654.38 ms 371.59 ms quetz 1.2577 s 1.3807 s tensorboard=2.1.1, grpc-cpp=1.39.1 474.76 ms 132.79 ms
>
> — [prefix.dev/blog/the_new_rattler_resolver](https://prefix.dev/blog/the_new_rattler_resolver)

> Written on August 11, 2023
>
> — [prefix.dev/blog/the_new_rattler_resolver](https://prefix.dev/blog/the_new_rattler_resolver)

> there are some features specific to RPM that we skipped, such as recommends, suggests, and obsoletes
>
> — [prefix.dev/blog/the_new_rattler_resolver](https://prefix.dev/blog/the_new_rattler_resolver)

> Environments solve meaningfully faster than with the `classic` and `libmamba` solvers, especially large or complex ones, and your existing environments and workflows keep working. It is conda's default solver starting with conda 26.10.
>
> — [github.com/conda/conda-rattler-solver/blob/608c40b0c0f13eebfb921aa0…](https://github.com/conda/conda-rattler-solver/blob/608c40b0c0f13eebfb921aa025a58b31c4a601db/README.md)

> It uses Ubuntu 22.04, Python 3.13 and the Pixi lockfile.
>
> — [github.com/conda/conda-rattler-solver/blob/608c40b0c0f13eebfb921aa0…](https://github.com/conda/conda-rattler-solver/blob/608c40b0c0f13eebfb921aa025a58b31c4a601db/CONTRIBUTING.md)

> """Large workload: update --all on a silverback lockfile env (linux-64 only)."""
>
> — [github.com/conda/conda-rattler-solver/blob/608c40b0c0f13eebfb921aa0…](https://github.com/conda/conda-rattler-solver/blob/608c40b0c0f13eebfb921aa025a58b31c4a601db/tests/test_solve_comparison_benchmarks.py)

> "name":"tests/test_solve_comparison_benchmarks.py::test_solve_update_all_large_lockfile[libmamba]"
>
> — [api.bencher.dev/v0/projects/conda-rattler-solver/perf?branches=01a0…](https://api.bencher.dev/v0/projects/conda-rattler-solver/perf?branches=01a09ef8-b9f4-7362-9b48-d65d74e46b2f&testbeds=01a09ef9-02c0-7151-bc97-e61a9fb63c88&benchmarks=01a0a9f0-47b2-75a2-9c8a-8b9ee1cb2772,01a0a9f0-47b0-78a3-8964-10c986e9ec2b&measures=01a09ef9-7316-7dd3-b6f7-0fa24b63b122&start_time=1796035500000&end_time=1796036400000)

> "name":"tests/test_solve_comparison_benchmarks.py::test_solve_update_all_large_lockfile[rattler]"
>
> — [api.bencher.dev/v0/projects/conda-rattler-solver/perf?branches=01a0…](https://api.bencher.dev/v0/projects/conda-rattler-solver/perf?branches=01a09ef8-b9f4-7362-9b48-d65d74e46b2f&testbeds=01a09ef9-02c0-7151-bc97-e61a9fb63c88&benchmarks=01a0a9f0-47b2-75a2-9c8a-8b9ee1cb2772,01a0a9f0-47b0-78a3-8964-10c986e9ec2b&measures=01a09ef9-7316-7dd3-b6f7-0fa24b63b122&start_time=1796035500000&end_time=1796036400000)

> "units":"nanoseconds (ns)"
>
> — [api.bencher.dev/v0/projects/conda-rattler-solver/perf?branches=01a0…](https://api.bencher.dev/v0/projects/conda-rattler-solver/perf?branches=01a09ef8-b9f4-7362-9b48-d65d74e46b2f&testbeds=01a09ef9-02c0-7151-bc97-e61a9fb63c88&benchmarks=01a0a9f0-47b2-75a2-9c8a-8b9ee1cb2772,01a0a9f0-47b0-78a3-8964-10c986e9ec2b&measures=01a09ef9-7316-7dd3-b6f7-0fa24b63b122&start_time=1796035500000&end_time=1796036400000)

> "metric":{"uuid":"01a22c11-9023-77f0-a24c-3ef8b280902c","value":30122502116.199986
>
> — [api.bencher.dev/v0/projects/conda-rattler-solver/perf?branches=01a0…](https://api.bencher.dev/v0/projects/conda-rattler-solver/perf?branches=01a09ef8-b9f4-7362-9b48-d65d74e46b2f&testbeds=01a09ef9-02c0-7151-bc97-e61a9fb63c88&benchmarks=01a0a9f0-47b2-75a2-9c8a-8b9ee1cb2772,01a0a9f0-47b0-78a3-8964-10c986e9ec2b&measures=01a09ef9-7316-7dd3-b6f7-0fa24b63b122&start_time=1796035500000&end_time=1796036400000)

> "metric":{"uuid":"01a22c11-902b-7173-9d9b-b731735ff325","value":11989120611.200018
>
> — [api.bencher.dev/v0/projects/conda-rattler-solver/perf?branches=01a0…](https://api.bencher.dev/v0/projects/conda-rattler-solver/perf?branches=01a09ef8-b9f4-7362-9b48-d65d74e46b2f&testbeds=01a09ef9-02c0-7151-bc97-e61a9fb63c88&benchmarks=01a0a9f0-47b2-75a2-9c8a-8b9ee1cb2772,01a0a9f0-47b0-78a3-8964-10c986e9ec2b&measures=01a09ef9-7316-7dd3-b6f7-0fa24b63b122&start_time=1796035500000&end_time=1796036400000)

> "version":{"number":64,"hash":"4f64d8af87f3552a8e33dc9f29d5162fcd9521a9"}
>
> — [api.bencher.dev/v0/projects/conda-rattler-solver/perf?branches=01a0…](https://api.bencher.dev/v0/projects/conda-rattler-solver/perf?branches=01a09ef8-b9f4-7362-9b48-d65d74e46b2f&testbeds=01a09ef9-02c0-7151-bc97-e61a9fb63c88&benchmarks=01a0a9f0-47b2-75a2-9c8a-8b9ee1cb2772,01a0a9f0-47b0-78a3-8964-10c986e9ec2b&measures=01a09ef9-7316-7dd3-b6f7-0fa24b63b122&start_time=1796035500000&end_time=1796036400000)

> "start_time":"2026-11-30T10:47:57Z"
>
> — [api.bencher.dev/v0/projects/conda-rattler-solver/perf?branches=01a0…](https://api.bencher.dev/v0/projects/conda-rattler-solver/perf?branches=01a09ef8-b9f4-7362-9b48-d65d74e46b2f&testbeds=01a09ef9-02c0-7151-bc97-e61a9fb63c88&benchmarks=01a0a9f0-47b2-75a2-9c8a-8b9ee1cb2772,01a0a9f0-47b0-78a3-8964-10c986e9ec2b&measures=01a09ef9-7316-7dd3-b6f7-0fa24b63b122&start_time=1796035500000&end_time=1796036400000)

> "metric":{"uuid":"01a22c14-c7ff-729f-b7ae-2f2e95003c1f","value":39507240559.19998
>
> — [api.bencher.dev/v0/projects/conda-rattler-solver/perf?branches=01a0…](https://api.bencher.dev/v0/projects/conda-rattler-solver/perf?branches=01a09ef8-b9f4-7362-9b48-d65d74e46b2f&testbeds=01a09ef9-02c0-7151-bc97-e61a9fb63c88&benchmarks=01a0a9f0-47b2-75a2-9c8a-8b9ee1cb2772,01a0a9f0-47b0-78a3-8964-10c986e9ec2b&measures=01a09ef9-7316-7dd3-b6f7-0fa24b63b122&start_time=1796035500000&end_time=1796036400000)

> "metric":{"uuid":"01a22c14-c803-7032-9a78-324cd3172087","value":14241145835.000021
>
> — [api.bencher.dev/v0/projects/conda-rattler-solver/perf?branches=01a0…](https://api.bencher.dev/v0/projects/conda-rattler-solver/perf?branches=01a09ef8-b9f4-7362-9b48-d65d74e46b2f&testbeds=01a09ef9-02c0-7151-bc97-e61a9fb63c88&benchmarks=01a0a9f0-47b2-75a2-9c8a-8b9ee1cb2772,01a0a9f0-47b0-78a3-8964-10c986e9ec2b&measures=01a09ef9-7316-7dd3-b6f7-0fa24b63b122&start_time=1796035500000&end_time=1796036400000)

> Starting with conda 26.10 , conda-rattler-solver replaces conda-libmamba-solver as conda’s default solver , delivering faster dependency resolution, especially for medium and large environments.
>
> — [docs.conda.io/projects/conda/en/latest/new-features.html](https://docs.conda.io/projects/conda/en/latest/new-features.html)

</details>
