# Rustwright (Playwright-compatible browser automation on a Rust CDP engine)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust core with Python bindings (also Node, Ruby, C#, Java, Go and PHP bindings in alpha)` · `MIT` · 🟢 active

> Alpha Rust rewrite of Playwright's client that talks CDP in-process; its 2.55x speed and 70% memory claims are self-described diagnostics, and the memory saving excludes Chromium.

| | |
|---|---|
| **Beats** | playwright-python (the official Python Playwright, driving Chromium through its bundled Node.js driver), version not stated |
| **Claimed result** | Equivalent suite, 17 cases, warm browser, 5 iterations on 2026-07-03: Rustwright 5256.44 ms vs Python Playwright 13418.39 ms total mean (2.55×, 60.83% lower), winning 16/17 case means; click_button 89.61 ms vs 662.44 ms. Client memory, form-fill (PSS peak): 133.5 MiB vs 40.6 MiB (−69.6%). |
| **Workload** | A 17-case suite of equivalent browser actions (navigation, clicks, form fills and so on) run with trusted CDP input against a warm Chromium, 5 iterations; a separate form-fill script measured the automation client's memory. |
| **Metric** | total mean time across cases (ms); client PSS (MiB) |
| **Hardware** | Local development host (not described), with other load |
| **Toolchain** | Release build (rustc not stated) |
| **Measured** | 2026-07-03 |
| **Last commit** | 2026-12-07 |
| **Platforms** | Chromium only; Python and Node packages |
| **Install** | pip install rustwright, then python -m rustwright install chromium |
| **Links** | [repository](https://github.com/skyvern-ai/rustwright) · [benchmark](https://github.com/skyvern-ai/rustwright/blob/369c5b808c1182ea3e79dc5b1d20e6502d331d80/BENCHMARK.md) |

## Verdict

The README's '2.55x faster' is one local run of 17 cases (5,256 ms vs 13,418 ms total mean) that the authors label a diagnostic, taken on a host with unrelated browser and agent load, after an earlier fast path was withdrawn as untrustworthy. The '70% less memory' covers the client stack only (no Node driver); Chromium's memory, most of the total, is about equal.

**Why tier C:** First-party; the method and artifact names are published, but the speed number is a single loaded-host diagnostic with no hardware, Playwright or Chromium version, and the memory figures are single recordings.

## Use it when

- You run many concurrent Chromium automation clients from Python and the per-client Node driver's memory matters
- You only target Chromium and your scripts use the covered part of the sync API

## Skip it when

- You need Firefox or WebKit, or Playwright's mature cross-origin iframe handling
- You need proven behavioural parity: the project is alpha and covers 515 of 536 sync API methods

## How it is fast

playwright-python sends every command to a bundled Node.js driver process, which then talks to the browser. Rustwright implements the Playwright API over the Chrome DevTools Protocol in an in-process Rust engine, removing the extra process hop and the ~100 MiB Node driver.

## What it costs

- Chromium only, alpha status, and async Python support built on threads (recommended up to about 25 concurrent workflows per process)
- Diverges from Playwright's own driver, so new Playwright features arrive only when reimplemented

## Problems with the evidence

- The authors call the speed number a local diagnostic, not launch evidence; the host had unrelated browser and agent load
- An earlier synthetic DOM fast path was withdrawn and its claims marked as tainted
- The memory reduction is the client library only; Chromium-dominated whole-process memory is roughly equal

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-08</summary>

> | Local dev host (warm browser, 5 iterations) | 17 | 5,256 ms | 13,418 ms | **2.55×** |
>
> — [github.com/skyvern-ai/rustwright/blob/369c5b808c1182ea3e79dc5b1d20e…](https://github.com/skyvern-ai/rustwright/blob/369c5b808c1182ea3e79dc5b1d20e6502d331d80/README.md)

> Treat it as a diagnostic, not a launch claim — it is not capped-Docker/CI evidence.
>
> — [github.com/skyvern-ai/rustwright/blob/369c5b808c1182ea3e79dc5b1d20e…](https://github.com/skyvern-ai/rustwright/blob/369c5b808c1182ea3e79dc5b1d20e6502d331d80/README.md)

> | Rustwright default trusted input | 5256.44 ms | 17 |
>
> — [github.com/skyvern-ai/rustwright/blob/369c5b808c1182ea3e79dc5b1d20e…](https://github.com/skyvern-ai/rustwright/blob/369c5b808c1182ea3e79dc5b1d20e6502d331d80/BENCHMARK.md)

> | Python Playwright reference | 13418.39 ms | 17 |
>
> — [github.com/skyvern-ai/rustwright/blob/369c5b808c1182ea3e79dc5b1d20e…](https://github.com/skyvern-ai/rustwright/blob/369c5b808c1182ea3e79dc5b1d20e6502d331d80/BENCHMARK.md)

> On 2026-07-03, after disabling untrusted DOM action fast paths by default, a local non-Docker warm-browser `equivalent` suite diagnostic ran 5 iterations
>
> — [github.com/skyvern-ai/rustwright/blob/369c5b808c1182ea3e79dc5b1d20e…](https://github.com/skyvern-ai/rustwright/blob/369c5b808c1182ea3e79dc5b1d20e6502d331d80/BENCHMARK.md)

> This is not launch evidence; the host had unrelated browser and agent load.
>
> — [github.com/skyvern-ai/rustwright/blob/369c5b808c1182ea3e79dc5b1d20e…](https://github.com/skyvern-ai/rustwright/blob/369c5b808c1182ea3e79dc5b1d20e6502d331d80/BENCHMARK.md)

> Local diagnostic delta: Rustwright was 60.83% lower total mean and won 16/17 case means. The `click_button` case measured 89.61 ms for Rustwright versus 662.44 ms for Python Playwright after the fix.
>
> — [github.com/skyvern-ai/rustwright/blob/369c5b808c1182ea3e79dc5b1d20e…](https://github.com/skyvern-ai/rustwright/blob/369c5b808c1182ea3e79dc5b1d20e6502d331d80/BENCHMARK.md)

> Treat earlier synthetic DOM fast-path claims as tainted.
>
> — [github.com/skyvern-ai/rustwright/blob/369c5b808c1182ea3e79dc5b1d20e…](https://github.com/skyvern-ai/rustwright/blob/369c5b808c1182ea3e79dc5b1d20e6502d331d80/BENCHMARK.md)

> | Remote CDP, client-only (PSS peak) | 133.5 MiB | 40.6 MiB | **−69.6%** |
>
> — [github.com/skyvern-ai/rustwright/blob/369c5b808c1182ea3e79dc5b1d20e…](https://github.com/skyvern-ai/rustwright/blob/369c5b808c1182ea3e79dc5b1d20e6502d331d80/BENCHMARK.md)

> Chromium runs as a separate, shared process, so whole-process memory is roughly equal between the two backends.
>
> — [github.com/skyvern-ai/rustwright/blob/369c5b808c1182ea3e79dc5b1d20e…](https://github.com/skyvern-ai/rustwright/blob/369c5b808c1182ea3e79dc5b1d20e6502d331d80/BENCHMARK.md)

> - **Chromium only** — Firefox and WebKit error explicitly.
>
> — [github.com/skyvern-ai/rustwright/blob/369c5b808c1182ea3e79dc5b1d20e…](https://github.com/skyvern-ai/rustwright/blob/369c5b808c1182ea3e79dc5b1d20e6502d331d80/README.md)

> ~96% of Playwright's Python sync API (**515 of 536** methods
>
> — [github.com/skyvern-ai/rustwright/blob/369c5b808c1182ea3e79dc5b1d20e…](https://github.com/skyvern-ai/rustwright/blob/369c5b808c1182ea3e79dc5b1d20e6502d331d80/README.md)

</details>
