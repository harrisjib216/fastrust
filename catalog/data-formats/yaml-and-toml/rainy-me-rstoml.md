# rstoml (toml-rs exposed to Node.js via napi-rs, against @iarna/toml and other JS TOML parsers)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [YAML and TOML](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

> A 2021 napi-rs wrapper of toml-rs that averaged 2.6x @iarna/toml's throughput but trailed the pure-JS @ltd/j-toml.

| | |
|---|---|
| **Beats** | @iarna/toml 2 (the TOML 0.5 parser most Node.js tools used), plus toml, toml-j0.4, bombadil, @ltd/j-toml and fast-toml |
| **Claimed result** | Average throughput: rstoml 81MB/s vs @iarna/toml 31MB/s, toml-j0.4 9.5MB/s, toml 0.7MB/s, @ltd/j-toml 99MB/s; per case e.g. Basic String 1079 char 198MB/s vs @iarna/toml 21MB/s, Types: Table 6.3MB/s vs 7.6MB/s, Scaling: Array, Inline, 1000 elements 28MB/s vs 54MB/s. That is 2.6x @iarna/toml on average and 0.82x of @ltd/j-toml (derived from page data) |
| **Workload** | @iarna/toml's benchmark suite: small documents, TOML spec examples, single-type documents and scaling cases (40 kB strings, 1000-element and 1000-deep arrays and tables) |
| **Metric** | parse throughput (MB/s), averaged over cases |
| **Toolchain** | Node.js v16.10.0; toml-rs from git via napi-rs 2.0 beta, LTO; rstoml ^0.0.2 |
| **Measured** | 2021-11-30 |
| **Last commit** | 2021-12-07 |
| **Platforms** | Node.js addon (napi-rs) |
| **Install** | npm install rstoml |
| **Links** | [repository](https://github.com/rainy-me/rstoml) · [documentation](https://www.npmjs.com/package/rstoml) · [benchmark](https://github.com/lab-yue/iarna-toml/blob/6b4e83294a2a3b7bde921a270056ab6c7e11d89c/BENCHMARK.md) |

## Verdict

On the author's run of @iarna/toml's benchmark suite (Node 16.10, November 2021), rstoml averaged 81MB/s against @iarna/toml's 31MB/s (2.6x) but trailed the pure-JavaScript @ltd/j-toml at 99MB/s. Per case it lost to @iarna/toml on Types: Array (7.1 vs 7.5MB/s), Table (6.3 vs 7.6) and 1000-element inline arrays (28 vs 54), and has no result for the spec example and datetime cases. fast-toml's 4kMB/s average reflects lazy string handling rather than full parsing.

**Why tier C:** First-party run of the @iarna/toml benchmark harness in the author's fork; Node.js version stated but no hardware.

## Use it when

- You parse TOML with large string values from Node.js and can ship a native addon

## Skip it when

- You want the fastest parser regardless: pure-JS @ltd/j-toml averaged higher
- Your documents use datetimes or are table-heavy

## How it is fast

toml-rs parses the document natively and the result is converted to JavaScript objects through napi-rs's serde-json bridge. Long strings gain most because Rust scans them quickly; documents made of many small arrays and tables pay for creating each JavaScript value across Node-API, which is where @iarna/toml keeps up or wins.

## What it costs

- A native addon per platform; API differs slightly from the JavaScript parsers

## Problems with the evidence

- No hardware stated; Node 16 and toml-rs from 2021 (toml-rs has since become toml_edit-based)
- Missing results for the spec example and datetime cases
- First-party fork of another project's harness

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> you can find a benchmark at this moment [here](https://github.com/lab-yue/iarna-toml/blob/latest/BENCHMARK.md)
>
> — [github.com/rainy-me/rstoml/blob/760bd51eb35aab6c40b830b8d8141b7be74…](https://github.com/rainy-me/rstoml/blob/760bd51eb35aab6c40b830b8d8141b7be7427562/README.md)

> ### v16.10.0
>
> — [github.com/lab-yue/iarna-toml/blob/6b4e83294a2a3b7bde921a270056ab6c…](https://github.com/lab-yue/iarna-toml/blob/6b4e83294a2a3b7bde921a270056ab6c7e11d89c/BENCHMARK.md)

> | **Average** | 31MB/s | 9.5MB/s | 0.7MB/s | 9.7MB/s | 99MB/s 🥈| 4kMB/s 🥇| 81MB/s 🥉|
>
> — [github.com/lab-yue/iarna-toml/blob/6b4e83294a2a3b7bde921a270056ab6c…](https://github.com/lab-yue/iarna-toml/blob/6b4e83294a2a3b7bde921a270056ab6c7e11d89c/BENCHMARK.md)

> | **Types: Basic String, 1079 char** | 21MB/s <br><small>0.35%</small> | 8.4MB/s <br><small>0.54%</small> | 0.1MB/s <br><small>1.58%</small> | 51MB/s <br><small>1.20%</small> | 82MB/s 🥉<br><small>0.09%</small> | 720MB/s 🥇<br><small>0.31%</small> | 198MB/s 🥈<br><small>0.27%</small> |
>
> — [github.com/lab-yue/iarna-toml/blob/6b4e83294a2a3b7bde921a270056ab6c…](https://github.com/lab-yue/iarna-toml/blob/6b4e83294a2a3b7bde921a270056ab6c7e11d89c/BENCHMARK.md)

> | **Types: Table** | 7.6MB/s 🥈<br><small>0.25%</small> | 7.1MB/s 🥉<br><small>0.15%</small> | 0.2MB/s <br><small>1.79%</small> | 1.6MB/s <br><small>1.55%</small> | 3.6MB/s <br><small>0.54%</small> | 23MB/s 🥇<br><small>0.30%</small> | 6.3MB/s <br><small>0.39%</small> |
>
> — [github.com/lab-yue/iarna-toml/blob/6b4e83294a2a3b7bde921a270056ab6c…](https://github.com/lab-yue/iarna-toml/blob/6b4e83294a2a3b7bde921a270056ab6c7e11d89c/BENCHMARK.md)

> | **Scaling: Array, Inline, 1000 elements** | 54MB/s 🥇<br><small>0.08%</small> | 3.2MB/s <br><small>0.17%</small> | 0.2MB/s <br><small>2.43%</small> | 1.9MB/s <br><small>1.45%</small> | 6.8MB/s <br><small>0.15%</small> | 41MB/s 🥈<br><small>0.07%</small> | 28MB/s 🥉<br><small>0.16%</small> |
>
> — [github.com/lab-yue/iarna-toml/blob/6b4e83294a2a3b7bde921a270056ab6c…](https://github.com/lab-yue/iarna-toml/blob/6b4e83294a2a3b7bde921a270056ab6c7e11d89c/BENCHMARK.md)

> | **Types: Array** | 7.5MB/s 🥉<br><small>0.10%</small> | 8.8MB/s 🥈<br><small>0.14%</small> | 0.3MB/s <br><small>2.47%</small> | 1.4MB/s <br><small>2.24%</small> | 3.4MB/s <br><small>0.40%</small> | 36MB/s 🥇<br><small>0.26%</small> | 7.1MB/s <br><small>0.14%</small> |
>
> — [github.com/lab-yue/iarna-toml/blob/6b4e83294a2a3b7bde921a270056ab6c…](https://github.com/lab-yue/iarna-toml/blob/6b4e83294a2a3b7bde921a270056ab6c7e11d89c/BENCHMARK.md)

> | **Types: Datetime** | 21MB/s 🥇<br><small>0.09%</small> | 14MB/s 🥉<br><small>0.27%</small> | 0.3MB/s <br><small>1.32%</small> | 1.8MB/s <br><small>1.28%</small> | 15MB/s 🥈<br><small>0.43%</small> | 7.2MB/s <br><small>0.34%</small> | - |
>
> — [github.com/lab-yue/iarna-toml/blob/6b4e83294a2a3b7bde921a270056ab6c…](https://github.com/lab-yue/iarna-toml/blob/6b4e83294a2a3b7bde921a270056ab6c7e11d89c/BENCHMARK.md)

</details>
