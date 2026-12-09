# Meeseeks (HTML/XML selection for Elixir on html5ever)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Elixir/Erlang packages (Rustler NIFs)](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Elixir with a Rust NIF (html5ever and xml5ever via meeseeks_html5ever)` · `MIT` · 🟢 active

> Elixir HTML/XML selection with CSS and XPath over Rust html5ever; 1.1-1.7x Floki-on-html5ever with far less memory, which its author calls 'similar'.

| | |
|---|---|
| **Beats** | Floki, the de facto Elixir HTML query library (mochiweb_html parser by default; configured with the html5ever NIF in this benchmark) |
| **Claimed result** | Wiki Links (99Kb, ~2,700 nodes): Meeseeks CSS 85.04 ips vs Floki CSS 77.36, memory 0.77 MB vs 3.11 MB. Trending JS (349Kb, ~6,900 nodes): 23.22 vs 14.01 ips, memory 3.66 MB vs 22.23 MB |
| **Workload** | Parse a saved HTML page and select data with CSS selectors: every intra-wiki link from a Wikipedia article, and name and star counts for each repository on GitHub's trending JavaScript page (Benchee, 3 s warmup, 9 s timing) |
| **Metric** | throughput (iterations per second) and memory per iteration |
| **Hardware** | Intel Core i7-5557U @ 3.10GHz, 4 threads, 8 GB |
| **OS** | macOS |
| **Toolchain** | Elixir 1.10.1, Erlang 22.3.3; meeseeks 0.15.0 (meeseeks_html5ever 0.12.1), floki 0.26.0 with html5ever 0.8.0, both on rustler 0.21 |
| **Measured** | 2020-04 |
| **Last commit** | 2025-06-01 |
| **Platforms** | Erlang/OTP on platforms with a meeseeks_html5ever NIF build |
| **Install** | {:meeseeks, "~> 0.18"} in mix.exs |
| **Links** | [repository](https://github.com/mischov/meeseeks) · [documentation](https://hexdocs.pm/meeseeks) · [benchmark](https://github.com/mischov/meeseeks_floki_bench/blob/fb715f063efab54254c232228f3c191c2aeb08dd/README.md) |

## Verdict

The author's own benchmark finds little speed difference: 85.04 against 77.36 ips on a 99 KB Wikipedia page (about 1.10x) and 23.22 against 14.01 ips on a 349 KB GitHub page (about 1.66x), with 4-6x less memory (0.77 vs 3.11 MB, 3.66 vs 22.23 MB) (ratios derived from page data). Floki was set to the same Rust html5ever parser, so this compares selection engines and tree representations, not Rust against Elixir parsing; Floki's default mochiweb_html parser was not measured. The author concludes performance is 'similar enough' not to choose on, and the numbers are from 2020 (Elixir 1.10, Floki 0.26).

**Why tier A:** First-party, but a public benchmark project pins the library versions, states the CPU, Elixir and Erlang versions and Benchee settings, and includes the inputs and code.

## Use it when

- You need an HTML5-compliant parser plus XPath or XML support and want lower memory use when extracting from large pages

## Skip it when

- You picked it for speed alone: the measured gap is 1.1-1.7x and its author says not to choose on performance
- You need to modify documents, which Meeseeks does not support

## How it is fast

meeseeks_html5ever parses in Rust and returns a flat, id-indexed document that selectors walk without rebuilding nested Elixir tuples, so it allocates far less than Floki's tree; the parse itself is the same html5ever in both.

## What it costs

- Depends on the meeseeks_html5ever Rust NIF; Floki with mochiweb_html is pure Erlang
- Read-only: no document editing

## Problems with the evidence

- 2020 versions (Elixir 1.10, Floki 0.26); both libraries have changed since
- Floki ran with html5ever, not its default mochiweb_html parser
- Two scenarios on one laptop

## Evidence

<details>
<summary>16 quotes from the sources, checked 2026-12-09</summary>

> Performance is similar enough between the two that it’s probably not worth choosing one over the other for that reason.
>
> — [elixirforum.com/t/meeseeks-a-library-for-extracting-data-from-html-…](https://elixirforum.com/t/meeseeks-a-library-for-extracting-data-from-html-and-xml-with-css-or-xpath-selectors/4315)

> Floki used (and still uses by default) the :mochiweb_html parser which is nowhere near HTML5 spec compliant
>
> — [elixirforum.com/t/meeseeks-a-library-for-extracting-data-from-html-…](https://elixirforum.com/t/meeseeks-a-library-for-extracting-data-from-html-and-xml-with-css-or-xpath-selectors/4315)

> Floki is benchmarked using the `html5ever` parser.
>
> — [github.com/mischov/meeseeks_floki_bench/blob/fb715f063efab54254c232…](https://github.com/mischov/meeseeks_floki_bench/blob/fb715f063efab54254c232228f3c191c2aeb08dd/README.md)

> The test data used is 99Kb and parses to ~2,700 nodes.
>
> — [github.com/mischov/meeseeks_floki_bench/blob/fb715f063efab54254c232…](https://github.com/mischov/meeseeks_floki_bench/blob/fb715f063efab54254c232228f3c191c2aeb08dd/README.md)

> CPU Information: Intel(R) Core(TM) i7-5557U CPU @ 3.10GHz Number of Available Cores: 4 Available memory: 8 GB Elixir 1.10.1 Erlang 22.3.3
>
> — [github.com/mischov/meeseeks_floki_bench/blob/fb715f063efab54254c232…](https://github.com/mischov/meeseeks_floki_bench/blob/fb715f063efab54254c232228f3c191c2aeb08dd/README.md)

> Meeseeks CSS                     85.04       11.76 ms     ±8.55%       11.46 ms       16.75 ms
>
> — [github.com/mischov/meeseeks_floki_bench/blob/fb715f063efab54254c232…](https://github.com/mischov/meeseeks_floki_bench/blob/fb715f063efab54254c232228f3c191c2aeb08dd/README.md)

> Floki CSS                        77.36       12.93 ms     ±8.32%       12.70 ms       16.45 ms
>
> — [github.com/mischov/meeseeks_floki_bench/blob/fb715f063efab54254c232…](https://github.com/mischov/meeseeks_floki_bench/blob/fb715f063efab54254c232228f3c191c2aeb08dd/README.md)

> Meeseeks CSS                     0.77 MB
>
> — [github.com/mischov/meeseeks_floki_bench/blob/fb715f063efab54254c232…](https://github.com/mischov/meeseeks_floki_bench/blob/fb715f063efab54254c232228f3c191c2aeb08dd/README.md)

> Floki CSS                        3.11 MB - 4.05x memory usage +2.35 MB
>
> — [github.com/mischov/meeseeks_floki_bench/blob/fb715f063efab54254c232…](https://github.com/mischov/meeseeks_floki_bench/blob/fb715f063efab54254c232228f3c191c2aeb08dd/README.md)

> The test data used is 349Kb and parses to ~6,900 nodes.
>
> — [github.com/mischov/meeseeks_floki_bench/blob/fb715f063efab54254c232…](https://github.com/mischov/meeseeks_floki_bench/blob/fb715f063efab54254c232228f3c191c2aeb08dd/README.md)

> Meeseeks CSS           23.22       43.07 ms     ±2.73%       42.79 ms       47.22 ms
>
> — [github.com/mischov/meeseeks_floki_bench/blob/fb715f063efab54254c232…](https://github.com/mischov/meeseeks_floki_bench/blob/fb715f063efab54254c232228f3c191c2aeb08dd/README.md)

> Floki CSS              14.01       71.39 ms     ±3.85%       71.31 ms       83.36 ms
>
> — [github.com/mischov/meeseeks_floki_bench/blob/fb715f063efab54254c232…](https://github.com/mischov/meeseeks_floki_bench/blob/fb715f063efab54254c232228f3c191c2aeb08dd/README.md)

> Meeseeks CSS           3.66 MB
>
> — [github.com/mischov/meeseeks_floki_bench/blob/fb715f063efab54254c232…](https://github.com/mischov/meeseeks_floki_bench/blob/fb715f063efab54254c232228f3c191c2aeb08dd/README.md)

> Floki CSS             22.23 MB - 6.08x memory usage +18.57 MB
>
> — [github.com/mischov/meeseeks_floki_bench/blob/fb715f063efab54254c232…](https://github.com/mischov/meeseeks_floki_bench/blob/fb715f063efab54254c232228f3c191c2aeb08dd/README.md)

> {:floki, "~> 0.26.0"},       {:html5ever, "~> 0.8.0"},       {:meeseeks, "~> 0.15.0"}
>
> — [github.com/mischov/meeseeks_floki_bench/blob/fb715f063efab54254c232…](https://github.com/mischov/meeseeks_floki_bench/blob/fb715f063efab54254c232228f3c191c2aeb08dd/mix.exs)

> By default Floki uses a patched version of `mochiweb_html` for parsing fragments
>
> — [github.com/philss/floki/blob/6552c8ded6d9bb01cc774f50a503bc2f00064d…](https://github.com/philss/floki/blob/6552c8ded6d9bb01cc774f50a503bc2f00064d6e/README.md)

</details>
