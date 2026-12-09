# dprint-node (Node.js API for the dprint TypeScript/JavaScript formatter, against Prettier)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

> Devon Govett's Node binding of dprint's TypeScript formatter; its 27x over Prettier comes from a 50-iteration run on one JSX snippet.

| | |
|---|---|
| **Beats** | Prettier 2.7 (prettier.format with the babel parser), the default JavaScript code formatter |
| **Claimed result** | 12,173 vs 450 operations per second formatting one JSX component (27x) (ratio derived from page data); Prettier's mean 2.222 ms with stddev 4.229 ms over 50 samples |
| **Workload** | Formatting a 20-line React JSX function component with dprint-plugin-typescript through Node-API versus prettier.format(input, {parser: 'babel'}), 50 iterations each |
| **Metric** | operations per second (tiny-benchy) |
| **Toolchain** | dprint-plugin-typescript 0.87.1 via napi-rs 2, LTO and opt-level 3; prettier ^2.7.1; Node.js version not stated |
| **Measured** | 2022-08-15 |
| **Last commit** | 2023-09-14 |
| **Platforms** | Node.js addon (napi-rs) with prebuilt binaries for common desktop and server targets |
| **Install** | npm install dprint-node |
| **Links** | [repository](https://github.com/devongovett/dprint-node) · [documentation](https://www.npmjs.com/package/dprint-node) · [benchmark](https://github.com/devongovett/dprint-node/blob/f21bd38ae8e3239ffe07c941c938349eebdb2c5e/README.md) |

## Verdict

The README's 12,173 against 450 operations per second (27x) comes from tiny-benchy run for only 50 iterations on one 20-line JSX component, and Prettier's line carries a +/-53% margin with a standard deviation (4.229 ms) twice its mean (2.222 ms): the sample is dominated by Prettier's un-warmed first calls. dprint's formatter is genuinely much faster than Prettier, but the 27x figure is not a steady-state measurement, and it predates Prettier 3, whose format() is asynchronous.

**Why tier C:** First-party run with the script in the repository; no hardware, OS or Node.js version, 50 iterations, and the numbers are from 2022.

## Use it when

- You format many files from Node.js (bundler or codegen pipelines) and can accept dprint's formatting style instead of Prettier's

## Skip it when

- Your project's style must match Prettier output byte for byte
- You want a maintained binding: the dprint project itself ships Wasm plugins and a CLI

## How it is fast

dprint-plugin-typescript parses with swc and prints in compiled Rust, called synchronously through Node-API, so formatting a file avoids running Prettier's JavaScript parser and Wadler-style document printer in V8. Each call still copies the source and result across the Node-API boundary.

## What it costs

- Formatting output follows dprint's rules, which differ from Prettier's
- A native addon per platform

## Problems with the evidence

- 50 iterations with no warm-up; Prettier's +/-53% margin and stddev above its mean show the run is dominated by cold calls
- One small JSX input; no hardware, OS or Node.js version
- Prettier 2.7; Prettier 3 made format() asynchronous and has changed performance since
- Pinned to dprint-plugin-typescript 0.87.1 and not updated since 2023

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> A node API for the [dprint](https://dprint.dev) TypeScript and JavaScript code formatter. It's written in Rust for blazing fast speed.
>
> — [github.com/devongovett/dprint-node/blob/f21bd38ae8e3239ffe07c941c93…](https://github.com/devongovett/dprint-node/blob/f21bd38ae8e3239ffe07c941c938349eebdb2c5e/README.md)

> #1 dprint: 12,173 opts/sec, ±17% (mean: 0.082ms, stddev: 0.051ms, 50 samples) #2 prettier: 450 opts/sec, ±53% (mean: 2.222ms, stddev: 4.229ms, 50 samples)
>
> — [github.com/devongovett/dprint-node/blob/f21bd38ae8e3239ffe07c941c93…](https://github.com/devongovett/dprint-node/blob/f21bd38ae8e3239ffe07c941c938349eebdb2c5e/README.md)

> let suite = new Benchmark({iterations: 50});
>
> — [github.com/devongovett/dprint-node/blob/f21bd38ae8e3239ffe07c941c93…](https://github.com/devongovett/dprint-node/blob/f21bd38ae8e3239ffe07c941c938349eebdb2c5e/bench.js)

> prettier.format(input, {parser: 'babel'});
>
> — [github.com/devongovett/dprint-node/blob/f21bd38ae8e3239ffe07c941c93…](https://github.com/devongovett/dprint-node/blob/f21bd38ae8e3239ffe07c941c938349eebdb2c5e/bench.js)

> dprint-plugin-typescript = "0.87.1"
>
> — [github.com/devongovett/dprint-node/blob/f21bd38ae8e3239ffe07c941c93…](https://github.com/devongovett/dprint-node/blob/f21bd38ae8e3239ffe07c941c938349eebdb2c5e/Cargo.toml)

> "prettier": "^2.7.1",
>
> — [github.com/devongovett/dprint-node/blob/f21bd38ae8e3239ffe07c941c93…](https://github.com/devongovett/dprint-node/blob/f21bd38ae8e3239ffe07c941c938349eebdb2c5e/package.json)

</details>
