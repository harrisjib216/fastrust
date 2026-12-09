# Blades (static site generator)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Static site generators and docs builders](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `GPL-3.0-or-later` · 🟡 stale

> Minimal Rust static site generator with Mustache templates; about 20x faster than Hugo and Zola in its author's 2022 harness, but only on a site of a few pages.

| | |
|---|---|
| **Beats** | Hugo and Zola, versions not stated (the harness dates from 2022) |
| **Claimed result** | README: possibly more than 20 times faster than other generators like Hugo. ssg-bench, mean of each tool's self-reported build time: Ryzen 9 5900X blades .91674 ms vs zola 19.79000 ms vs hugo 23.69000 ms; i5-2400S 2.49836 ms vs 58.75000 ms vs 54.91304 ms; i5-3230M 2.63907 ms vs 49.95000 ms vs 53.23000 ms; Rockchip 3399 10.11564 ms vs 242.10000 ms vs 223.52000 ms. That is 19x to 26x (derived from page data) |
| **Workload** | A small site with the same BOOTSTRA.386-based theme and content in each generator (Blades also generates image galleries, nine pages against five) |
| **Metric** | Build time as reported by each program ('Done in' / 'Total in'), mean of 100 iterations after dropping the worst 3 |
| **Hardware** | AMD Ryzen 9 5900X (NVMe); Intel Core i5-2400S (HDD); Intel Core i5-3230M (SSD); Rockchip 3399 (eMMC) |
| **Measured** | 2022-11 |
| **Last commit** | 2025-01-14 |
| **Platforms** | Any platform Rust targets (built from source) |
| **Install** | cargo install blades |
| **Links** | [repository](https://github.com/grego/blades) · [documentation](https://docs.rs/blades) · [benchmark](https://github.com/grego/ssg-bench/blob/d07e946a249517784a0f62ea6653689c40d4323e/README.md) |

## Verdict

The author's own harness does show Blades roughly 20x ahead: 0.92 ms against 19.79 ms for Zola and 23.69 ms for Hugo on a Ryzen 9 5900X, and similar ratios on three slower machines. But the site has five to nine pages, the times are each program's self-reported build timer rather than wall time, tool versions are not given, and nobody has measured Blades on a larger site or independently, so the 20x says little about sites where build time matters.

**Why tier C:** First-party: the benchmark repository belongs to the Blades author. The harness, site sources and hardware are public, but the Hugo and Zola versions are not stated and the results have not been re-run since 2022.

## Use it when

- You want a deliberately small generator with Mustache templates and a plugin system, and like that it does little you didn't ask for

## Skip it when

- You are choosing a generator for a large site on the strength of the 20x: there are no measurements beyond a few pages
- You need an actively maintained project: the last commit was in January 2025

## How it is fast

Blades deserializes content zero-copy with serde, borrowing strings from the source files instead of allocating them, and renders through Ramhorns, a Mustache engine that compiles templates and writes straight into the output buffer. It does little beyond that by design, so on a tiny site its whole build is under a millisecond while Hugo and Zola spend tens of milliseconds on setup their richer feature sets need.

## What it costs

- Far fewer features and themes than Hugo or Zola; Mustache templates have minimal logic
- GPL-3.0-or-later

## Problems with the evidence

- Each tool's own timer is parsed from its output, so process start-up and anything outside that timer are not counted, and the timers may not cover the same steps
- The site has five pages for Hugo and Zola and nine for Blades; per-build fixed costs dominate at that size
- Hugo and Zola versions are not stated; the harness's last commit is from November 2022
- The author's README says the comparison 'can hardly be made accurate' and asks readers to take it with a grain of salt

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-08</summary>

> it renders the whole site in milliseconds, possibly more than [20 times](https://github.com/grego/ssg-bench) faster than other generators like Hugo.
>
> — [github.com/grego/blades/blob/e5541822639f6ab43ce15e9ff198b4132fdd36…](https://github.com/grego/blades/blob/e5541822639f6ab43ce15e9ff198b4132fdd364c/README.md)

> AMD Ryzen 9 5900X @ 3.7GHz, 12 physical cores, NVMe ``` blades: .91674 ms (±.09523), median = 0.915 ms zola: 19.79000 ms (±.47528), median = 20 ms hugo: 23.69000 ms (±1.21404), median = 24 ms
>
> — [github.com/grego/ssg-bench/blob/d07e946a249517784a0f62ea6653689c40d…](https://github.com/grego/ssg-bench/blob/d07e946a249517784a0f62ea6653689c40d4323e/README.md)

> Intel Core i5-2400S @ 2.66GHz, 4 physical cores, HDD: ``` blades: 2.49836 ms (±.26011), median = 2.265 ms zola: 58.75000 ms (±5.31379), median = 54 ms hugo: 54.91304 ms (±19.44189), median = 48 ms
>
> — [github.com/grego/ssg-bench/blob/d07e946a249517784a0f62ea6653689c40d…](https://github.com/grego/ssg-bench/blob/d07e946a249517784a0f62ea6653689c40d4323e/README.md)

> Intel Core i5-3230M @ 2.60GHz, 2 physical cores, SSD: ``` blades: 2.63907 ms (±.21769), median = 2.645 ms zola: 49.95000 ms (±2.32540), median = 49 ms hugo: 53.23000 ms (±2.45297), median = 53 ms
>
> — [github.com/grego/ssg-bench/blob/d07e946a249517784a0f62ea6653689c40d…](https://github.com/grego/ssg-bench/blob/d07e946a249517784a0f62ea6653689c40d4323e/README.md)

> Rockchip 3399, 2+4 physical cores, eMMC: ``` blades: 10.11564 ms (±1.26302) zola: 242.10000 ms (±18.54804) hugo: 223.52000 ms (±27.17921)
>
> — [github.com/grego/ssg-bench/blob/d07e946a249517784a0f62ea6653689c40d…](https://github.com/grego/ssg-bench/blob/d07e946a249517784a0f62ea6653689c40d4323e/README.md)

> The internal measurement of time for each program is used and is parsed from the output.
>
> — [github.com/grego/ssg-bench/blob/d07e946a249517784a0f62ea6653689c40d…](https://github.com/grego/ssg-bench/blob/d07e946a249517784a0f62ea6653689c40d4323e/README.md)

> That means it needs to generate nearly twice as many (9 vs 5) regular pages than the others
>
> — [github.com/grego/ssg-bench/blob/d07e946a249517784a0f62ea6653689c40d…](https://github.com/grego/ssg-bench/blob/d07e946a249517784a0f62ea6653689c40d4323e/README.md)

</details>
