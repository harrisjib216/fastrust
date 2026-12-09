# @lingui/native-tools (Rust + SWC Lingui macro transformer and extractor, against the Babel macro)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Lingui's native message extractor and macro transformer, built on SWC's Rust parser, 29x faster than the Babel macro on a 1000-file project.

| | |
|---|---|
| **Beats** | Lingui's Babel macro transform, with the SWC route also measured |
| **Claimed result** | Apple M3 Max, Node v24.13.1, 1000 files with 10.0k messages: macro transform 54ms (18.6k files/s) against Babel 1.57s (636 files/s) and SWC 143ms (6996 files/s), which the README reports as 29.3x faster than Babel and 2.7x faster than SWC |
| **Workload** | Lingui macro transform of a generated 'medium' project: 1000 files, 10,000 messages, 5 locales |
| **Metric** | wall time and files per second |
| **Hardware** | Apple M3 Max (16 cores) |
| **OS** | macOS (darwin arm64) |
| **Toolchain** | Node.js v24.13.1; @lingui/native-tools 0.2.x (napi-rs prebuilt) |
| **Measured** | 2026-09-17 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Prebuilt for macOS (x64, arm64), Linux (x64, arm64; glibc and musl), Windows (x64, arm64) and Android (arm64); Node.js 22.19 or later |
| **Install** | npm install --save-dev @lingui/native-tools |
| **Links** | [repository](https://github.com/lingui/swc-plugin) · [documentation](https://www.npmjs.com/package/@lingui/native-tools) · [benchmark](https://github.com/lingui/swc-plugin/blob/0567c8503edcc1ee531a7b74f7f43ff3a47a5831/packages/native-tools/README.md) |

## Verdict

On a 1000-file, 10,000-message project the native transformer took 54 ms against Babel's 1.57 s and 143 ms for SWC, the 29.3x and 2.7x the README states.

**Why tier C:** First-party output with hardware, Node.js version and corpus size stated, but no benchmark script in the repository and no statement of what the SWC row runs.

## Use it when

- You use Lingui macros and your build or extraction step is slowed by Babel
- You already compile with SWC and want message extraction to match it

## Skip it when

- You can't take a pre-1.0 dependency whose API may change between minor versions
- You run on a platform without a prebuilt binary

## How it is fast

The macro transform runs on SWC's Rust parser and AST in-process through a Node-API addon, instead of Babel's JavaScript AST; the extractor also parallelizes across files itself, which is why the README tells you to run the Lingui CLI with one worker. The gain over the SWC row is plausibly from avoiding SWC's Wasm plugin boundary, though the README doesn't say what that row runs.

## What it costs

- A native addon per platform
- Pre-1.0 API

## Problems with the evidence

- No benchmark script or corpus generator is committed in the repository, so the run can't be reproduced from the README
- Only the macro transform is benchmarked, not extraction
- One machine (Apple M3 Max) and one corpus size

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> Native (Rust + SWC) [Lingui](https://lingui.dev) tooling: message extractor and standalone macro transformer
>
> — [github.com/lingui/swc-plugin/blob/0567c8503edcc1ee531a7b74f7f43ff3a…](https://github.com/lingui/swc-plugin/blob/0567c8503edcc1ee531a7b74f7f43ff3a47a5831/packages/native-tools/README.md)

> `@lingui/native-tools` is pre-1.0. The API may change between minor versions until the 1.0 release.
>
> — [github.com/lingui/swc-plugin/blob/0567c8503edcc1ee531a7b74f7f43ff3a…](https://github.com/lingui/swc-plugin/blob/0567c8503edcc1ee531a7b74f7f43ff3a47a5831/packages/native-tools/README.md)

> For the best performance, disable multithreading on the Lingui CLI side with `lingui extract --workers 1`. The native extractor processes files in parallel itself.
>
> — [github.com/lingui/swc-plugin/blob/0567c8503edcc1ee531a7b74f7f43ff3a…](https://github.com/lingui/swc-plugin/blob/0567c8503edcc1ee531a7b74f7f43ff3a47a5831/packages/native-tools/README.md)

> Lingui Benchmark — Preset: medium   1000 files · 10.0k messages · 5 locales   Node v24.13.1 · darwin arm64   Apple M3 Max (16 cores)
>
> — [github.com/lingui/swc-plugin/blob/0567c8503edcc1ee531a7b74f7f43ff3a…](https://github.com/lingui/swc-plugin/blob/0567c8503edcc1ee531a7b74f7f43ff3a47a5831/packages/native-tools/README.md)

> Babel               █████████████████████████  1.57s  636 files/s ±10.9% SWC                 ██░░░░░░░░░░░░░░░░░░░░░░░  143ms  6996 files/s native transformer  █░░░░░░░░░░░░░░░░░░░░░░░░   54ms  18.6k files/s
>
> — [github.com/lingui/swc-plugin/blob/0567c8503edcc1ee531a7b74f7f43ff3a…](https://github.com/lingui/swc-plugin/blob/0567c8503edcc1ee531a7b74f7f43ff3a47a5831/packages/native-tools/README.md)

> native transformer is 29.3x faster than Babel native transformer is 2.7x faster than SWC
>
> — [github.com/lingui/swc-plugin/blob/0567c8503edcc1ee531a7b74f7f43ff3a…](https://github.com/lingui/swc-plugin/blob/0567c8503edcc1ee531a7b74f7f43ff3a47a5831/packages/native-tools/README.md)

</details>
