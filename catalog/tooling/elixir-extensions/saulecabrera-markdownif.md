# Markdownif (pulldown-cmark Markdown NIF for Elixir)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Elixir/Erlang packages (Rustler NIFs)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust NIF (pulldown-cmark via rustler) with an Elixir API` · `MIT` · 🔴 abandoned

> pulldown-cmark Markdown NIF for Elixir: ~170-200x Earmark in a 2019 run but slower than the hoedown C NIF; unmaintained since 2019.

| | |
|---|---|
| **Beats** | Earmark, the pure-Elixir Markdown converter ExDoc uses; also markdown (devinus/markdown, a hoedown C NIF) |
| **Claimed result** | 2049 bytes: Markdownif 33590.81 ips vs markdown 38275.79 vs Earmark 163.35. 120027 bytes: 868.94 vs 939.05 vs 5.24 |
| **Workload** | Convert a 120,027-byte Markdown file, and its first 2,049 bytes, to HTML with Markdownif.to_html/1, Markdown.to_html/1 and Earmark.as_html!/1 (Benchee, 2 s warmup, 10 s) |
| **Metric** | throughput (iterations per second) |
| **Hardware** | Intel Core i7-7700HQ @ 2.80GHz, 8 threads, 16 GB |
| **OS** | macOS |
| **Toolchain** | Elixir 1.9.1, Erlang 21.0; pulldown-cmark 0.5 via rustler 0.21; Earmark and markdown versions not stated |
| **Measured** | 2019 |
| **Last commit** | 2020-04-19 |
| **Platforms** | Erlang/OTP 21+ with a Rust toolchain to compile (no precompiled NIFs) |
| **Install** | {:markdownif, "~> 0.9.0"} in mix.exs |
| **Links** | [repository](https://github.com/saulecabrera/markdownif) · [documentation](https://hexdocs.pm/markdownif) · [benchmark](https://github.com/saulecabrera/markdownif/blob/1c41837a973be8f72b8a0a61e8971d560f90e78c/README.md) |

## Verdict

Its 'Fast' rests on a 2019 Benchee run that beats Earmark by about 206x on a 2 KB chunk (33590.81 vs 163.35 ips) and about 166x on a 120 KB document (868.94 vs 5.24 ips), but loses to the existing C NIF, markdown, on both inputs (1.14x and 1.08x slower) (ratios derived from page data). The Earmark and markdown cases are not in the committed bench script, no library versions are given, and the package has not been updated since 0.9.0 in 2019 (rustler 0.21, pulldown-cmark 0.5).

**Why tier C:** First-party README output with the CPU and Elixir/Erlang versions, but the committed bench script times only Markdownif, so the comparison code and the Earmark and markdown versions are unpublished; from 2019.

## Use it when

- Legacy code already depends on it and only needs CommonMark with tables, footnotes, task lists or strikethrough

## Skip it when

- You are starting fresh: MDEx (comrak) is the maintained Rust option with precompiled NIFs
- You need Earmark's or ExDoc's extensions and exact output

## How it is fast

pulldown-cmark parses with a pull parser over the input bytes and writes HTML directly, with no intermediate Elixir AST; inputs over 2 KB run on dirty schedulers. Earmark builds and walks Elixir data structures in the BEAM, which is where the two-orders-of-magnitude gap comes from; hoedown is equally native, so there is nothing left to win against it.

## What it costs

- Needs Rust at compile time
- Outputs HTML only; no AST access or post-processing hooks

## Problems with the evidence

- Run in 2019 on Erlang 21; Earmark has been rewritten since (earmark_parser), so the gap today is unknown
- The comparison benchmarks are not in the repository's bench script
- Rustler 0.21 and no precompiled binaries: building on current OTP releases is untested

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> Fast: check out the benchmarks
>
> — [elixirforum.com/t/markdownif-fast-and-secure-markdown-nifs-built-wi…](https://elixirforum.com/t/markdownif-fast-and-secure-markdown-nifs-built-with-rustler-and-pulldown-cmark/27146)

> The following benchmark results compares Markdownif to [markdown](https://github.com/devinus/markdown) and [earmark](https://github.com/pragdave/earmark)
>
> — [github.com/saulecabrera/markdownif/blob/1c41837a973be8f72b8a0a61e89…](https://github.com/saulecabrera/markdownif/blob/1c41837a973be8f72b8a0a61e8971d560f90e78c/README.md)

> CPU Information: Intel(R) Core(TM) i7-7700HQ CPU @ 2.80GHz Number of Available Cores: 8 Available memory: 16 GB Elixir 1.9.1 Erlang 21.0
>
> — [github.com/saulecabrera/markdownif/blob/1c41837a973be8f72b8a0a61e89…](https://github.com/saulecabrera/markdownif/blob/1c41837a973be8f72b8a0a61e8971d560f90e78c/README.md)

> Markdown.to_html/1 2049 bytes                 38275.79      0.0261 ms    ±40.58%      0.0240 ms      0.0640 ms Markdownif.to_html/1: 2049 bytes              33590.81      0.0298 ms    ±48.69%      0.0270 ms      0.0800 ms Markdown.to_html/1 120027 bytes bytes           939.05        1.06 ms    ±10.10%        1.02 ms        1.47 ms Markdownif.to_html/1: 120027 bytes bytes        868.94        1.15 …
>
> — [github.com/saulecabrera/markdownif/blob/1c41837a973be8f72b8a0a61e89…](https://github.com/saulecabrera/markdownif/blob/1c41837a973be8f72b8a0a61e8971d560f90e78c/README.md)

> "Markdownif.to_html/1: #{input_size}" => fn ->
>
> — [github.com/saulecabrera/markdownif/blob/1c41837a973be8f72b8a0a61e89…](https://github.com/saulecabrera/markdownif/blob/1c41837a973be8f72b8a0a61e8971d560f90e78c/bench/markdown_bench.exs)

> pulldown-cmark = { version = "0.5", default-features = false }
>
> — [github.com/saulecabrera/markdownif/blob/1c41837a973be8f72b8a0a61e89…](https://github.com/saulecabrera/markdownif/blob/1c41837a973be8f72b8a0a61e8971d560f90e78c/native/markdownif/Cargo.toml)

> Implemented entirely as a [NIF][2] binding to the [Hoedown][3] library.
>
> — [github.com/devinus/markdown/blob/d065dbcc4e242a85ca2516fdadd0082712…](https://github.com/devinus/markdown/blob/d065dbcc4e242a85ca2516fdadd0082712871fd8/README.md)

</details>
