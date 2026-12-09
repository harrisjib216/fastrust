# MRML (MJML email renderer in Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [HTML templates](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> A Rust reimplementation of the MJML email markup renderer; its README times the CLI at 3.48 ms against 606.59 ms for Node's mjml, a gap mostly due to Node startup.

| | |
|---|---|
| **Beats** | mjml, the reference Node.js MJML renderer, run through its command-line tool (installed with npm install -g mjml; version not stated) |
| **Claimed result** | Rendering the amario template from the command line on the same Linux amd64 machine: Node 606.59ms vs Rust 3.48ms, about 174x (derived from page data). Server claim, without published data: a Node.js server takes around 20 MB of RAM at startup and 130 MB under stress test vs less than 1.7 MB and a bit less than 3 MB for Rust, and the Rust version can handle twice as many requests per second |
| **Workload** | hyperfine runs `mrml resources/template/amario.mjml render` (the release mrml-cli binary) against `mjml resources/template/amario.mjml` (the npm mjml CLI), 1000 runs each in the 2021 GitLab CI job; the current benchmarks/benchmark.sh does the same in a node:alpine Docker image with 50 warm-up runs. amario.mjml is a 185-line marketing email template from the repository. Each run includes process start, so the Node figure includes starting Node and loading the mjml package. |
| **Metric** | time (wall clock per command-line invocation) |
| **Hardware** | "the same Linux amd64 machine" (CPU not stated; in 2021 the job ran on GitLab CI) |
| **OS** | Linux |
| **Toolchain** | cargo build --package mrml-cli --release; rustc version not stated (rust:latest-based CI image in 2021, rust:alpine in the current Dockerfile) |
| **Measured** | 2021-05-17 |
| **Last commit** | 2026-11-26 |
| **Platforms** | Any Rust target, including wasm32 (the mrml-wasm package runs in the browser); Python bindings (pip install mrml) |
| **Install** | cargo add mrml (library) or cargo install mrml-cli (command-line tool); pip install mrml for Python |
| **Links** | [repository](https://github.com/jdrouet/mrml) · [documentation](https://docs.rs/mrml) · [benchmark](https://github.com/jdrouet/mrml/blob/22a0237ea3ecf21959d465a522bf0973c4f4bb2f/packages/mrml-core/readme.md) |

## Verdict

The README's 606.59 ms for Node against 3.48 ms for Rust (about 174x, derived from page data) is hyperfine timing two command-line processes, so it mostly measures Node starting up and loading mjml on every call, not rendering. The figures are from May 2021 and haven't been rerun. The server claims that matter more for a service (about 20 MB vs 1.7 MB of RAM at startup, twice the requests per second) come with no published numbers, and the script the README points to no longer exists.

**Why tier C:** First-party. The 2021 CI job and the current Docker/hyperfine script are public, but the machine is described only as 'Linux amd64', and the mjml and rustc versions and the run's raw output are not given.

## Use it when

- Rendering MJML emails from a Rust, Python or wasm service without running Node alongside it
- Shell scripts or build steps that call an MJML renderer once per template, where Node's startup per call dominates
- Rendering MJML in the browser, which the Node package can't do

## Skip it when

- You need output identical to the reference mjml renderer: MRML is a separate implementation and its README lists components it doesn't fully implement
- Your Node service already keeps mjml loaded in a long-running process: the published number does not measure that case, and the server-throughput claim has no data behind it

## How it is fast

MJML is parsed into typed Rust structures and rendered straight to HTML in a native binary (or a wasm module), so there is no JavaScript runtime to start and no npm dependency tree to load for each render. The published comparison runs each tool as a fresh process, which is where most of the difference comes from.

## What it costs

- A reimplementation that has to track the upstream mjml project for new components and rendering changes
- mj-include is disabled by default and needs an explicitly configured loader

## Problems with the evidence

- The 606.59 ms vs 3.48 ms comparison times whole command-line invocations, so it is dominated by Node's startup and module loading; per-render cost inside a running process isn't measured
- The numbers were last updated in May 2021 (mrml was then a much earlier version) and are unchanged in the 2026 README
- The README's server claim (RAM at startup and under stress, twice the requests per second) says to run `bash script/run-bench.sh`, which is no longer in the repository; no requests-per-second figures are published
- The README's 'Missing implementations' section still says mj-include is not implemented, while the same README documents mj-include loaders, so parts of it are out of date
- Machine, mjml version and rustc version are not stated

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-08</summary>

> With the same Linux amd64 machine, to render the amario template  - Node: 606.59ms - Rust: 3.48ms
>
> — [github.com/jdrouet/mrml/blob/22a0237ea3ecf21959d465a522bf0973c4f4bb…](https://github.com/jdrouet/mrml/blob/22a0237ea3ecf21959d465a522bf0973c4f4bb2f/packages/mrml-core/readme.md)

> A Node.js server rendering an MJML template takes around **20 MB** of RAM at startup and **130 MB** under stress test. In Rust, it takes less than **1.7 MB** at startup and a bit less that **3 MB** under stress test. The Rust version can also handle twice as many requests per second. You can perform the benchmarks by running `bash script/run-bench.sh`.
>
> — [github.com/jdrouet/mrml/blob/22a0237ea3ecf21959d465a522bf0973c4f4bb…](https://github.com/jdrouet/mrml/blob/22a0237ea3ecf21959d465a522bf0973c4f4bb2f/packages/mrml-core/readme.md)

> `mj-include`: not yet implemented.
>
> — [github.com/jdrouet/mrml/blob/22a0237ea3ecf21959d465a522bf0973c4f4bb…](https://github.com/jdrouet/mrml/blob/22a0237ea3ecf21959d465a522bf0973c4f4bb2f/packages/mrml-core/readme.md)

> `mj-include` is disabled by default: the default loader refuses every path.
>
> — [github.com/jdrouet/mrml/blob/22a0237ea3ecf21959d465a522bf0973c4f4bb…](https://github.com/jdrouet/mrml/blob/22a0237ea3ecf21959d465a522bf0973c4f4bb2f/packages/mrml-core/readme.md)

> /usr/bin/hyperfine \   --warmup 50 \   "mjml $1" \   "/usr/bin/mrml $1 render"
>
> — [github.com/jdrouet/mrml/blob/22a0237ea3ecf21959d465a522bf0973c4f4bb…](https://github.com/jdrouet/mrml/blob/22a0237ea3ecf21959d465a522bf0973c4f4bb2f/benchmarks/benchmark.sh)

> RUN npm install -g mjml
>
> — [github.com/jdrouet/mrml/blob/22a0237ea3ecf21959d465a522bf0973c4f4bb…](https://github.com/jdrouet/mrml/blob/22a0237ea3ecf21959d465a522bf0973c4f4bb2f/benchmarks/Dockerfile)

> hyperfine --export-json hyperfine.json --runs 1000 "target/release/mrml resources/template/amario.mjml render" "mjml resources/template/amario.mjml"
>
> — [github.com/jdrouet/mrml/blob/7be1e0689ed398f56cfef79638235cf07754f4…](https://github.com/jdrouet/mrml/blob/7be1e0689ed398f56cfef79638235cf07754f46f/.gitlab-ci.yml)

> - Node: 606.59ms - Rust: 3.48ms
>
> — [github.com/jdrouet/mrml/blob/7be1e0689ed398f56cfef79638235cf07754f4…](https://github.com/jdrouet/mrml/blob/7be1e0689ed398f56cfef79638235cf07754f46f/readme.md)

</details>
