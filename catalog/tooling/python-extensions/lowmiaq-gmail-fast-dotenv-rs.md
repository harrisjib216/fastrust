# fast-dotenv-rs (Rust drop-in for python-dotenv's parser)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (PyO3)` · `MIT AND BSD-3-Clause` · 🟢 active

> Rust reimplementation of python-dotenv's parser, 16-89x faster per parse on in-memory payloads; matters only if you parse .env data repeatedly.

| | |
|---|---|
| **Beats** | python-dotenv 1.2.2 |
| **Claimed result** | Median per dotenv_values() call: 20 lines 1,146.800 µs vs 71.868 µs (15.957×); 1,000 lines 69,633.380 vs 1,366.284 µs (50.966×); ~100 KB 591,698.924 vs 6,677.670 µs (88.609×) |
| **Workload** | dotenv_values() over in-memory .env payloads of 20 lines, 1,000 lines and ~100 KB |
| **Metric** | Median microseconds per call (7 samples) |
| **Hardware** | Unnamed Linux x86-64 machine |
| **OS** | Linux |
| **Toolchain** | CPython 3.12.13 |
| **Measured** | 2026-08-11 |
| **Last commit** | 2026-09-05 |
| **Platforms** | CPython wheels on PyPI |
| **Install** | pip install fast-dotenv-rs |
| **Links** | [repository](https://github.com/lowmiaq-gmail/fast-dotenv-rs) · [documentation](https://pypi.org/project/fast-dotenv-rs/) · [benchmark](https://github.com/lowmiaq-gmail/fast-dotenv-rs/blob/6d3438adf548ccc418edab043578289216367f7c/BENCHMARK.md) |

## Verdict

Parsing a .env payload from an in-memory StringIO with dotenv_values() takes 71.868 µs against python-dotenv's 1,146.800 µs for 20 lines (15.957x) and 6,677.670 vs 591,698.924 µs for ~100 KB (88.609x), with both run in separate processes and the returned OrderedDict, key order and values checked before timing; the package also runs python-dotenv's own test suite against itself. The README is clear that this excludes file I/O and process startup. In most applications a .env file is parsed once at startup, so the saving is about a millisecond.

**Why tier C:** First-party with the harness public and Python version stated; the machine is only 'Linux x86-64'.

## Use it when

- Services or test suites that parse many or large .env payloads repeatedly

## Skip it when

- You load one small .env file at startup: the saving is about a millisecond

## How it is fast

The .env grammar is parsed by a hand-written Rust scanner instead of python-dotenv's regex-driven Python parser, which costs tens of microseconds per line.

## What it costs

- Takes over the dotenv import namespace in place of python-dotenv

## Problems with the evidence

- Excludes file I/O and process startup
- One unnamed Linux machine

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> | 20 lines | 318 | 1,146.800 µs | 71.868 µs | 15.957× | | 1,000 lines | 17,794 | 69,633.380 µs | 1,366.284 µs | 50.966× | | ~100 KB | 97,790 | 591,698.924 µs | 6,677.670 µs | 88.609× |
>
> — [github.com/lowmiaq-gmail/fast-dotenv-rs/blob/6d3438adf548ccc418edab…](https://github.com/lowmiaq-gmail/fast-dotenv-rs/blob/6d3438adf548ccc418edab043578289216367f7c/BENCHMARK.md)

> CPython 3.12.13
>
> — [github.com/lowmiaq-gmail/fast-dotenv-rs/blob/6d3438adf548ccc418edab…](https://github.com/lowmiaq-gmail/fast-dotenv-rs/blob/6d3438adf548ccc418edab043578289216367f7c/BENCHMARK.md)

> Oracle：`python-dotenv==1.2.2` 固定源码
>
> — [github.com/lowmiaq-gmail/fast-dotenv-rs/blob/6d3438adf548ccc418edab…](https://github.com/lowmiaq-gmail/fast-dotenv-rs/blob/6d3438adf548ccc418edab043578289216367f7c/BENCHMARK.md)

> These numbers do not represent file I/O, process startup, macOS, Windows, or every application workload.
>
> — [github.com/lowmiaq-gmail/fast-dotenv-rs/blob/6d3438adf548ccc418edab…](https://github.com/lowmiaq-gmail/fast-dotenv-rs/blob/6d3438adf548ccc418edab043578289216367f7c/README.md)

> The harness checks the return type, item order, and values before timing.
>
> — [github.com/lowmiaq-gmail/fast-dotenv-rs/blob/6d3438adf548ccc418edab…](https://github.com/lowmiaq-gmail/fast-dotenv-rs/blob/6d3438adf548ccc418edab043578289216367f7c/README.md)

</details>
