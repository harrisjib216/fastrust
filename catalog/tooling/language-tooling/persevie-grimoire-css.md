# Grimoire CSS (utility CSS generator, against Tailwind CSS v4)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Rust CSS engine whose '5x faster than Tailwind v4' runs itself once with 10 jobs against ten serial npx Tailwind launches; 3.76x in its latest result.

| | |
|---|---|
| **Beats** | Tailwind CSS v4 (@tailwindcss/cli 4.0.9+) invoked through npx with minification |
| **Claimed result** | README: Build Time 2.10s vs 10.58s (5.0x faster), Class Processing Speed 190,684 cls/s vs 37,824 cls/s; latest committed result file: Build Time 2.49 s vs 9.34 s (3.76x) |
| **Workload** | Building CSS for 10 generated projects totalling 100,000 HTML files and 400,006 unique utility classes |
| **Metric** | total build wall time, CPU time and memory (psutil sampling) |
| **Hardware** | Apple Silicon, 12 cores, 32 GB |
| **OS** | macOS (Darwin 25.2.0) |
| **Toolchain** | Tailwind @tailwindcss/cli ^4.0.9 via npx |
| **Measured** | 2025-12-27 |
| **Last commit** | 2026-09-17 |
| **Platforms** | Linux, macOS, Windows; npm package and Rust crate |
| **Install** | cargo install grimoire_css |
| **Links** | [repository](https://github.com/persevie/grimoire-css) · [documentation](https://docs.rs/grimoire_css) · [benchmark](https://github.com/persevie/grimoire-css/blob/5d5137985266467458f225249115bf069de7379d/README.md) |

## Verdict

The README's '5.0x faster' (2.10s vs 10.58s for 400,000+ classes in 100,000 HTML files) comes from a Python harness that runs Grimoire once over all ten generated projects with 10 parallel jobs, but launches Tailwind ten times in a row as `npx @tailwindcss/cli ... -m`, one process per project, summing their times; each Tailwind run pays npx resolution and Node start-up, and the projects are never built in parallel. The newest result file committed with the harness shows 2.49 s vs 9.34 s, 3.76x, rather than the README's 5.0x. The two tools also generate CSS from different class syntaxes, so outputs differ (5.05 MB vs 5.66 MB).

**Why tier C:** First-party; the generator, harness and result files are public and the machine (12-core Apple Silicon, 32 GB) is recorded, but the invocation of the baseline is structurally unfavourable.

## Use it when

- You've adopted Grimoire's spell syntax and want a single native binary build

## Skip it when

- Comparing with Tailwind in a single-process, single-project build, which the benchmark did not measure

## How it is fast

A native binary scans all sources in one process with parallel jobs and compiles its spell syntax straight to CSS without a PostCSS or Node pipeline.

## What it costs

- Not Tailwind-compatible class names; migration needed

## Problems with the evidence

- Tailwind launched once per project through npx, serially
- README figure differs from the latest committed result
- Different input syntaxes and outputs

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> | **Build Time**             | 2.10s         | 10.58s       | **5.0x faster**         |
>
> — [github.com/persevie/grimoire-css/blob/5d5137985266467458f225249115b…](https://github.com/persevie/grimoire-css/blob/5d5137985266467458f225249115bf069de7379d/README.md)

> | **Class Processing Speed** | 190,684 cls/s | 37,824 cls/s | **5.0x faster**         |
>
> — [github.com/persevie/grimoire-css/blob/5d5137985266467458f225249115b…](https://github.com/persevie/grimoire-css/blob/5d5137985266467458f225249115bf069de7379d/README.md)

> When compared to the latest version of Tailwind CSS (v4.x) processing the same workload of 400,000+ classes across 100,000 files
>
> — [github.com/persevie/grimoire-css/blob/5d5137985266467458f225249115b…](https://github.com/persevie/grimoire-css/blob/5d5137985266467458f225249115bf069de7379d/README.md)

> cmd = ["npx", "@tailwindcss/cli",                        "-c", "tailwind.config.js",                        "-i", "./input.css",                        "-o", f"../../{output_file}",                        "-m"]
>
> — [github.com/persevie/grimoire-css/blob/5d5137985266467458f225249115b…](https://github.com/persevie/grimoire-css/blob/5d5137985266467458f225249115bf069de7379d/benchmark/core/metrics_collector.py)

> for project_dir in project_dirs:
>
> — [github.com/persevie/grimoire-css/blob/5d5137985266467458f225249115b…](https://github.com/persevie/grimoire-css/blob/5d5137985266467458f225249115bf069de7379d/benchmark/core/metrics_collector.py)

> cmd = [self.executable, "build"]
>
> — [github.com/persevie/grimoire-css/blob/5d5137985266467458f225249115b…](https://github.com/persevie/grimoire-css/blob/5d5137985266467458f225249115bf069de7379d/benchmark/core/metrics_collector.py)

> GRIMOIRE_CSS_JOBS: 10
>
> — [github.com/persevie/grimoire-css/blob/5d5137985266467458f225249115b…](https://github.com/persevie/grimoire-css/blob/5d5137985266467458f225249115bf069de7379d/benchmark/results/result_20251227_012514.txt)

> Build Time        | 2.49 s             | 9.34 s             | 6.85 s            | 3.76x
>
> — [github.com/persevie/grimoire-css/blob/5d5137985266467458f225249115b…](https://github.com/persevie/grimoire-css/blob/5d5137985266467458f225249115bf069de7379d/benchmark/results/result_20251227_012514.txt)

> Output Size: 5.66 MB
>
> — [github.com/persevie/grimoire-css/blob/5d5137985266467458f225249115b…](https://github.com/persevie/grimoire-css/blob/5d5137985266467458f225249115bf069de7379d/benchmark/results/result_20251227_012514.txt)

</details>
