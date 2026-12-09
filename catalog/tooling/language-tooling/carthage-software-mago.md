# Mago (PHP linter, formatter and static analyzer)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> PHP linter, formatter and analyzer in Rust; its own suite has it 25x-80x faster than cold PHPStan and Psalm and 100x-160x faster than PHP-CS-Fixer, but 2x-6x against a warm PHPStan.

| | |
|---|---|
| **Beats** | PHPStan 2.3.0 at level 9 (with and without its Turbo extension) and Psalm 7.28.0 for static analysis; PHP-CS-Fixer 3.95.27 (parallel) and PHP_CodeSniffer 4.0.4 for linting; Pretty PHP 0.4.95 for formatting; all on PHP 8.5 |
| **Claimed result** | Mean wall time, Mago 1.65.0 against PHPStan 2.3.0 / PHPStan + Turbo / Psalm 7.28.0, cold caches: psl 0.150 s vs 4.866 s / 2.752 s / 5.311 s (relative 32.3, 18.2, 35.2); WordPress 0.786 s vs 47.856 s / 19.719 s / 63.073 s (relative 60.8, 25.1, 80.2); Magento 1.607 s vs 75.969 s / 39.309 s / 215.551 s (relative 47.3, 24.5, 134.1). PHPStan with a warm result cache: 0.938 s on psl, 1.789 s (Turbo) on WordPress and 5.692 s (Turbo) on Magento, which Mago (no cache) beats by 6.2x, 2.3x and 3.5x (derived from page data). Linter, Mago Lint 1.65.0 vs PHP-CS-Fixer 3.95.27 / PHPCS 4.0.4: psl 0.056 s vs 2.941 s / 2.312 s; WordPress 0.312 s vs 38.603 s / 49.890 s (relative 123.4, 159.5); Magento 0.516 s vs 83.418 s / 77.215 s (relative 161.6, 149.6). Formatter check, Mago Fmt 1.65.0 vs Pretty PHP 0.4.95: WordPress 0.235 s vs 35.495 s (relative 150.8), Magento 0.552 s vs 58.927 s (relative 106.7). Independent WordPress replay at level 9 (PHPStan 2.3.1 vs Mago 1.54.0): cold without Turbo 31.2 s vs 1.1 s, cold with Turbo 13.3 s, average commit from the previous cache 1.8 s vs 1.1 s, nothing changed 1.7 s vs 1.1 s |
| **Workload** | Whole-project runs on azjezz/psl (a strictly typed library), wordpress-develop (src and tests) and magento2 with each tool at its strictest settings (PHPStan level 9): static analysis cold (caches cleared) and hot (caches warmed once; Mago has no cache), lint, and format check; mean of 10 runs by default with a 5-minute timeout. The independent run replays 60 consecutive WordPress commits, each starting from the previous run's PHPStan cache |
| **Metric** | wall time (mean); peak RSS of the process tree |
| **Hardware** | First-party: an Apple silicon Mac (the harness runs the aarch64-apple-darwin Mago binary; model not stated). Independent: Apple M4 Pro, 14 cores |
| **OS** | macOS |
| **Toolchain** | Mago 1.55.0, 1.56.0 and 1.65.0 release binaries; PHPStan 2.3.0, Psalm 7.28.0, Phan 6.0.7, PHP-CS-Fixer 3.95.27, PHPCS 4.0.4, Pretty PHP 0.4.95 on PHP 8.5. Independent run: PHPStan 2.1.49 to 2.3.1, Mago 1.54.0, PHP 8.5 |
| **Measured** | 2026-12-06 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Prebuilt binaries for Linux, macOS and Windows; distributed through Composer, Homebrew, Cargo and an install script |
| **Install** | composer require --dev carthage-software/mago (or brew install mago, or cargo install mago) |
| **Links** | [repository](https://github.com/carthage-software/mago) · [documentation](https://mago.carthage.software/latest/en/guide/getting-started/) · [benchmark](https://github.com/carthage-software/php-toolchain-benchmarks/blob/35fd36023dc96d8ada56b284c2c638c44e6b65ce/results/20261205-231149/report.json) |

## Verdict

In Mago's own December 2026 suite, Mago 1.65.0 analysed WordPress in 0.786 s against PHPStan's 47.856 s (60.8x) and Magento in 1.607 s against 75.969 s (47.3x), and its linter beat PHP-CS-Fixer and PHPCS by 41x to 162x. But every analyzer figure is a cold run: Mago keeps no cache, while PHPStan's result cache brings it to 1.789 s on WordPress and 5.692 s on Magento, so Mago's lead in day-to-day use is about 2.3x to 6.2x (derived from page data). An independent replay of 60 WordPress commits on an M4 Pro found 1.1 s for Mago 1.54.0 against 1.8 s for PHPStan 2.3.1 per commit, and the two analyzers do not check the same things.

**Why tier B:** The main numbers are first-party (the benchmark repository belongs to Mago's maintainers, and names no machine beyond the Apple silicon binaries it runs), but the harness, per-project configs and raw results are public and pin every tool version. The cold-against-cached picture is confirmed independently by a PHPStan contributor's measurements on a stated machine, who is not neutral either.

## Use it when

- CI jobs that analyse or lint a large PHP project without a persisted PHPStan or Psalm cache
- Replacing PHP-CS-Fixer or PHPCS for linting and style checks, where the gap is two orders of magnitude on large projects
- Formatting a whole repository in pre-commit or CI

## Skip it when

- Your PHPStan setup keeps its result cache between runs: an average commit then took 1.8 s against Mago's 1.1 s in the independent replay
- You rely on PHPStan or Psalm extensions (Larastan, Symfony, Doctrine), custom rules or a baseline that Mago does not read
- You need exactly the diagnostics PHPStan or Psalm produce: the analyzers check different things

## How it is fast

Mago is one native binary that parses every file once with its own Rust PHP parser, builds a codebase model in memory and runs analysis, lint rules or formatting across all cores. PHPStan, Psalm, PHP-CS-Fixer and PHPCS are PHP programs: they pay PHP's interpreter overhead for parsing and type inference, and parallelise with worker processes. PHPStan's answer is a result cache that re-analyses only changed files and their dependents, plus the Turbo native extension; Mago keeps no cache and redoes the whole project each run, which is why the gap collapses from 25x-60x cold to 2x-6x against a warm PHPStan.

## What it costs

- Mago's analyzer has no result cache, so every run is a full analysis
- Lint and format can use more memory than a single-threaded PHP tool (Mago's docs say so); for analysis it used less than PHPStan or Psalm in these runs
- Smaller extension ecosystem than PHPStan and Psalm

## Problems with the evidence

- First-party suite run by Mago's author; the machine is identifiable only as Apple silicon from the binary path
- The analyzer comparison that the docs and dashboard lead with is cold only; Mago has no cache and is absent from the hot table, where PHPStan takes 0.938 s to 5.692 s
- Tools are configured at their strictest settings but do not implement the same checks, so equal wall time would not mean equal work
- Phan timed out on Magento in this run
- The independent measurement is by a PHPStan contributor and covers WordPress only

## Evidence

<details>
<summary>45 quotes from the sources, checked 2026-12-08</summary>

> **An extremely fast PHP linter, formatter, and static analyzer, written in Rust.**
>
> — [github.com/carthage-software/mago/blob/04a6edc8fbab473395178c43482a…](https://github.com/carthage-software/mago/blob/04a6edc8fbab473395178c43482a942c6acb8b14/README.md)

> - Analyzer: time to perform a full static analysis from a cold cache.
>
> — [github.com/carthage-software/mago/blob/04a6edc8fbab473395178c43482a…](https://github.com/carthage-software/mago/blob/04a6edc8fbab473395178c43482a942c6acb8b14/docs/content/en/benchmarks.md)

> | **Cold**      | Analyzers, Architecture Guards | Cold start, caches cleared before each run               |
>
> — [github.com/carthage-software/php-toolchain-benchmarks/blob/35fd3602…](https://github.com/carthage-software/php-toolchain-benchmarks/blob/35fd36023dc96d8ada56b284c2c638c44e6b65ce/README.md)

> | **Hot**       | Analyzers, Architecture Guards | Caches warmed once, then measured without cache clearing |
>
> — [github.com/carthage-software/php-toolchain-benchmarks/blob/35fd3602…](https://github.com/carthage-software/php-toolchain-benchmarks/blob/35fd36023dc96d8ada56b284c2c638c44e6b65ce/README.md)

> - PHP 8.5+, a release build with only the extensions the tools need
>
> — [github.com/carthage-software/php-toolchain-benchmarks/blob/35fd3602…](https://github.com/carthage-software/php-toolchain-benchmarks/blob/35fd36023dc96d8ada56b284c2c638c44e6b65ce/README.md)

> '%s/vendor/carthage-software/mago/composer/bin/%s/mago-%s-aarch64-apple-darwin/mago',
>
> — [github.com/carthage-software/php-toolchain-benchmarks/blob/35fd3602…](https://github.com/carthage-software/php-toolchain-benchmarks/blob/35fd36023dc96d8ada56b284c2c638c44e6b65ce/src/Configuration/ToolPaths.php)

> "generated": "2026-12-06 05:20:25",
>
> — [github.com/carthage-software/php-toolchain-benchmarks/blob/35fd3602…](https://github.com/carthage-software/php-toolchain-benchmarks/blob/35fd36023dc96d8ada56b284c2c638c44e6b65ce/results/20261205-231149/report.json)

> "tool": "Mago 1.65.0", "mean": 0.150829733,
>
> — [github.com/carthage-software/php-toolchain-benchmarks/blob/35fd3602…](https://github.com/carthage-software/php-toolchain-benchmarks/blob/35fd36023dc96d8ada56b284c2c638c44e6b65ce/results/20261205-231149/report.json)

> "tool": "PHPStan + Turbo 2.3.0", "mean": 2.752276995, "stddev": 0.011806543, "min": 2.73513225, "max": 2.771609334, "memory_mb": 1693.9, "relative": 18.2
>
> — [github.com/carthage-software/php-toolchain-benchmarks/blob/35fd3602…](https://github.com/carthage-software/php-toolchain-benchmarks/blob/35fd36023dc96d8ada56b284c2c638c44e6b65ce/results/20261205-231149/report.json)

> "tool": "PHPStan 2.3.0", "mean": 4.866734254, "stddev": 0.043707557, "min": 4.814675291, "max": 4.944041167, "memory_mb": 1985.4, "relative": 32.3
>
> — [github.com/carthage-software/php-toolchain-benchmarks/blob/35fd3602…](https://github.com/carthage-software/php-toolchain-benchmarks/blob/35fd36023dc96d8ada56b284c2c638c44e6b65ce/results/20261205-231149/report.json)

> "tool": "Psalm 7.28.0", "mean": 5.31107385, "stddev": 0.086499471, "min": 5.252541459, "max": 5.554745125, "memory_mb": 2299.5, "relative": 35.2
>
> — [github.com/carthage-software/php-toolchain-benchmarks/blob/35fd3602…](https://github.com/carthage-software/php-toolchain-benchmarks/blob/35fd36023dc96d8ada56b284c2c638c44e6b65ce/results/20261205-231149/report.json)

> "Hot": [ { "tool": "PHPStan 2.3.0", "mean": 0.938684825,
>
> — [github.com/carthage-software/php-toolchain-benchmarks/blob/35fd3602…](https://github.com/carthage-software/php-toolchain-benchmarks/blob/35fd36023dc96d8ada56b284c2c638c44e6b65ce/results/20261205-231149/report.json)

> "tool": "Mago 1.65.0", "mean": 0.78684787,
>
> — [github.com/carthage-software/php-toolchain-benchmarks/blob/35fd3602…](https://github.com/carthage-software/php-toolchain-benchmarks/blob/35fd36023dc96d8ada56b284c2c638c44e6b65ce/results/20261205-231149/report.json)

> "tool": "PHPStan + Turbo 2.3.0", "mean": 19.719093087, "stddev": 0.150708059, "min": 19.55292875, "max": 20.03796075, "memory_mb": 5604.8, "relative": 25.1
>
> — [github.com/carthage-software/php-toolchain-benchmarks/blob/35fd3602…](https://github.com/carthage-software/php-toolchain-benchmarks/blob/35fd36023dc96d8ada56b284c2c638c44e6b65ce/results/20261205-231149/report.json)

> "tool": "PHPStan 2.3.0", "mean": 47.856495, "stddev": 0.139075257, "min": 47.629817292, "max": 48.086046292, "memory_mb": 5716.4, "relative": 60.8
>
> — [github.com/carthage-software/php-toolchain-benchmarks/blob/35fd3602…](https://github.com/carthage-software/php-toolchain-benchmarks/blob/35fd36023dc96d8ada56b284c2c638c44e6b65ce/results/20261205-231149/report.json)

> "tool": "Psalm 7.28.0", "mean": 63.073344946, "stddev": 0.198834361, "min": 62.84124325, "max": 63.567938875, "memory_mb": 12069.6, "relative": 80.2
>
> — [github.com/carthage-software/php-toolchain-benchmarks/blob/35fd3602…](https://github.com/carthage-software/php-toolchain-benchmarks/blob/35fd36023dc96d8ada56b284c2c638c44e6b65ce/results/20261205-231149/report.json)

> "Hot": [ { "tool": "PHPStan + Turbo 2.3.0", "mean": 1.789863529,
>
> — [github.com/carthage-software/php-toolchain-benchmarks/blob/35fd3602…](https://github.com/carthage-software/php-toolchain-benchmarks/blob/35fd36023dc96d8ada56b284c2c638c44e6b65ce/results/20261205-231149/report.json)

> "tool": "Mago 1.65.0", "mean": 1.6075925450000002,
>
> — [github.com/carthage-software/php-toolchain-benchmarks/blob/35fd3602…](https://github.com/carthage-software/php-toolchain-benchmarks/blob/35fd36023dc96d8ada56b284c2c638c44e6b65ce/results/20261205-231149/report.json)

> "tool": "PHPStan + Turbo 2.3.0", "mean": 39.309327087, "stddev": 0.215488986, "min": 39.030588667, "max": 39.777270834, "memory_mb": 7992.0, "relative": 24.5
>
> — [github.com/carthage-software/php-toolchain-benchmarks/blob/35fd3602…](https://github.com/carthage-software/php-toolchain-benchmarks/blob/35fd36023dc96d8ada56b284c2c638c44e6b65ce/results/20261205-231149/report.json)

> "tool": "PHPStan 2.3.0", "mean": 75.969429925, "stddev": 0.261891234, "min": 75.567303042, "max": 76.44485675, "memory_mb": 6723.8, "relative": 47.3
>
> — [github.com/carthage-software/php-toolchain-benchmarks/blob/35fd3602…](https://github.com/carthage-software/php-toolchain-benchmarks/blob/35fd36023dc96d8ada56b284c2c638c44e6b65ce/results/20261205-231149/report.json)

> "tool": "Psalm 7.28.0", "mean": 215.551320366, "stddev": 2.01382124, "min": 213.2512085, "max": 218.782949166, "memory_mb": 30023.7, "relative": 134.1
>
> — [github.com/carthage-software/php-toolchain-benchmarks/blob/35fd3602…](https://github.com/carthage-software/php-toolchain-benchmarks/blob/35fd36023dc96d8ada56b284c2c638c44e6b65ce/results/20261205-231149/report.json)

> "Hot": [ { "tool": "PHPStan + Turbo 2.3.0", "mean": 5.692289479,
>
> — [github.com/carthage-software/php-toolchain-benchmarks/blob/35fd3602…](https://github.com/carthage-software/php-toolchain-benchmarks/blob/35fd36023dc96d8ada56b284c2c638c44e6b65ce/results/20261205-231149/report.json)

> "tool": "Mago Lint 1.65.0", "mean": 0.056357146,
>
> — [github.com/carthage-software/php-toolchain-benchmarks/blob/35fd3602…](https://github.com/carthage-software/php-toolchain-benchmarks/blob/35fd36023dc96d8ada56b284c2c638c44e6b65ce/results/20261205-231149/report.json)

> "tool": "PHPCS 4.0.4", "mean": 2.312375133,
>
> — [github.com/carthage-software/php-toolchain-benchmarks/blob/35fd3602…](https://github.com/carthage-software/php-toolchain-benchmarks/blob/35fd36023dc96d8ada56b284c2c638c44e6b65ce/results/20261205-231149/report.json)

> "tool": "PHP-CS-Fixer 3.95.27", "mean": 2.94164082,
>
> — [github.com/carthage-software/php-toolchain-benchmarks/blob/35fd3602…](https://github.com/carthage-software/php-toolchain-benchmarks/blob/35fd36023dc96d8ada56b284c2c638c44e6b65ce/results/20261205-231149/report.json)

> "tool": "Mago Lint 1.65.0", "mean": 0.31273602,
>
> — [github.com/carthage-software/php-toolchain-benchmarks/blob/35fd3602…](https://github.com/carthage-software/php-toolchain-benchmarks/blob/35fd36023dc96d8ada56b284c2c638c44e6b65ce/results/20261205-231149/report.json)

> "tool": "PHP-CS-Fixer 3.95.27", "mean": 38.603663491, "stddev": 0.367548665, "min": 37.532875667, "max": 38.924002125, "memory_mb": 742.2, "relative": 123.4
>
> — [github.com/carthage-software/php-toolchain-benchmarks/blob/35fd3602…](https://github.com/carthage-software/php-toolchain-benchmarks/blob/35fd36023dc96d8ada56b284c2c638c44e6b65ce/results/20261205-231149/report.json)

> "tool": "PHPCS 4.0.4", "mean": 49.890261358, "stddev": 0.265880256, "min": 49.528425125, "max": 50.533794, "memory_mb": 1888.6, "relative": 159.5
>
> — [github.com/carthage-software/php-toolchain-benchmarks/blob/35fd3602…](https://github.com/carthage-software/php-toolchain-benchmarks/blob/35fd36023dc96d8ada56b284c2c638c44e6b65ce/results/20261205-231149/report.json)

> "tool": "Mago Lint 1.65.0", "mean": 0.516297674,
>
> — [github.com/carthage-software/php-toolchain-benchmarks/blob/35fd3602…](https://github.com/carthage-software/php-toolchain-benchmarks/blob/35fd36023dc96d8ada56b284c2c638c44e6b65ce/results/20261205-231149/report.json)

> "tool": "PHPCS 4.0.4", "mean": 77.21534597, "stddev": 0.377381842, "min": 77.017833333, "max": 78.3333955, "memory_mb": 449.1, "relative": 149.6
>
> — [github.com/carthage-software/php-toolchain-benchmarks/blob/35fd3602…](https://github.com/carthage-software/php-toolchain-benchmarks/blob/35fd36023dc96d8ada56b284c2c638c44e6b65ce/results/20261205-231149/report.json)

> "tool": "PHP-CS-Fixer 3.95.27", "mean": 83.41842765, "stddev": 0.367934297, "min": 82.357002084, "max": 83.67167775, "memory_mb": 769.9, "relative": 161.6
>
> — [github.com/carthage-software/php-toolchain-benchmarks/blob/35fd3602…](https://github.com/carthage-software/php-toolchain-benchmarks/blob/35fd36023dc96d8ada56b284c2c638c44e6b65ce/results/20261205-231149/report.json)

> "tool": "Mago Fmt 1.65.0", "mean": 0.23545792,
>
> — [github.com/carthage-software/php-toolchain-benchmarks/blob/35fd3602…](https://github.com/carthage-software/php-toolchain-benchmarks/blob/35fd36023dc96d8ada56b284c2c638c44e6b65ce/results/20261205-231149/report.json)

> "tool": "Pretty PHP 0.4.95", "mean": 35.495516016, "stddev": 1.376954419, "min": 34.449278083, "max": 38.167668333, "memory_mb": 164.9, "relative": 150.8
>
> — [github.com/carthage-software/php-toolchain-benchmarks/blob/35fd3602…](https://github.com/carthage-software/php-toolchain-benchmarks/blob/35fd36023dc96d8ada56b284c2c638c44e6b65ce/results/20261205-231149/report.json)

> "tool": "Mago Fmt 1.65.0", "mean": 0.552139129,
>
> — [github.com/carthage-software/php-toolchain-benchmarks/blob/35fd3602…](https://github.com/carthage-software/php-toolchain-benchmarks/blob/35fd36023dc96d8ada56b284c2c638c44e6b65ce/results/20261205-231149/report.json)

> "tool": "Pretty PHP 0.4.95", "mean": 58.927731104, "stddev": 0.24604387, "min": 58.712569209, "max": 59.530524625, "memory_mb": 118.6, "relative": 106.7
>
> — [github.com/carthage-software/php-toolchain-benchmarks/blob/35fd3602…](https://github.com/carthage-software/php-toolchain-benchmarks/blob/35fd36023dc96d8ada56b284c2c638c44e6b65ce/results/20261205-231149/report.json)

> "tool": "Phan 6.0.7", "mean": 0.0, "stddev": 0.0, "min": 0.0, "max": 0.0, "memory_mb": null, "relative": 1.0, "timed_out": true
>
> — [github.com/carthage-software/php-toolchain-benchmarks/blob/35fd3602…](https://github.com/carthage-software/php-toolchain-benchmarks/blob/35fd36023dc96d8ada56b284c2c638c44e6b65ce/results/20261205-231149/report.json)

> I benchmarked wordpress-develop at level 9 and replayed 60 real WordPress commits in order, each run starting from the cache the previous one left behind.
>
> — [dev.to/sandermuller/nobody-runs-phpstan-cold-9ed](https://dev.to/sandermuller/nobody-runs-phpstan-cold-9ed)

> Cold, no Turbo 48.6 s 31.2 s 1.1 s
>
> — [dev.to/sandermuller/nobody-runs-phpstan-cold-9ed](https://dev.to/sandermuller/nobody-runs-phpstan-cold-9ed)

> Cold, with Turbo 13.3 s
>
> — [dev.to/sandermuller/nobody-runs-phpstan-cold-9ed](https://dev.to/sandermuller/nobody-runs-phpstan-cold-9ed)

> Average commit 6.0 s 1.8 s 1.1 s
>
> — [dev.to/sandermuller/nobody-runs-phpstan-cold-9ed](https://dev.to/sandermuller/nobody-runs-phpstan-cold-9ed)

> Hot, nothing changed 2.5 s 1.7 s 1.1 s
>
> — [dev.to/sandermuller/nobody-runs-phpstan-cold-9ed](https://dev.to/sandermuller/nobody-runs-phpstan-cold-9ed)

> Mago keeps no cache, so every Mago run is a full run.
>
> — [dev.to/sandermuller/nobody-runs-phpstan-cold-9ed](https://dev.to/sandermuller/nobody-runs-phpstan-cold-9ed)

> Measured on an Apple M4 Pro with 14 cores and PHP 8.5.
>
> — [dev.to/sandermuller/nobody-runs-phpstan-cold-9ed](https://dev.to/sandermuller/nobody-runs-phpstan-cold-9ed)

> Mago and PHPStan check different things, so the Mago line is a reference, not a like-for-like comparison.
>
> — [dev.to/sandermuller/nobody-runs-phpstan-cold-9ed](https://dev.to/sandermuller/nobody-runs-phpstan-cold-9ed)

> For lint and format, Mago can use more memory than a single-threaded PHP tool.
>
> — [github.com/carthage-software/mago/blob/04a6edc8fbab473395178c43482a…](https://github.com/carthage-software/mago/blob/04a6edc8fbab473395178c43482a942c6acb8b14/docs/content/en/benchmarks.md)

</details>
