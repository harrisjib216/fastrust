# Zed (code editor)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Terminals, editors and shells](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `GPL-3.0-or-later (editor); Apache-2.0 (GPUI and some library crates)` · 🟢 active

> Native Rust editor claiming sub-second startup and sub-10 ms typing latency vs VS Code, with no published method; an independent Typometer run found it no faster than Sublime Text.

| | |
|---|---|
| **Beats** | VS Code (Zed's comparison page), with Sublime Text 4 as the native-editor reference in the only independent measurement |
| **Claimed result** | Zed comparison page (updated May 1, 2026): <1s startup, <10ms typing latency, ~600MB RAM; Zed typically starts in under 1 second versus VS Code's 3-5+ seconds with extensions; typing latency stays under 10ms, while VS Code can exceed 50ms under load; memory usage often 3-4x lower. Independent Typometer run, Sublime Text 4169 vs Zed 0.125.1 on macOS 14.2.1: Zed is not faster (numbers in screenshots only). |
| **Workload** | First-party: editor startup, keystroke-to-screen latency and memory, conditions not stated. Independent: Typometer keystroke latency in an empty file and in the input.rs file Zed's website used, on a 2021 14-inch MacBook Pro, March 2024 |
| **Metric** | startup time and typing latency (ms, lower is better) |
| **Hardware** | Independent run: MacBook Pro 14-inch (2021); first-party figures: not stated |
| **OS** | macOS 14.2.1 (independent run) |
| **Toolchain** | Zed 0.125.1 and Sublime Text 4169 release builds (independent run) |
| **Measured** | 2024-03-03 |
| **Last commit** | 2026-12-08 |
| **Platforms** | macOS, Linux (X11 and Wayland), Windows |
| **Install** | Download from zed.dev, or your package manager (brew install --cask zed, flatpak, winget) |
| **Links** | [repository](https://github.com/zed-industries/zed) · [documentation](https://zed.dev/docs/) · [benchmark](https://forum.sublimetext.com/t/zed-is-faster-than-sublime-text4/67482?page=2) |

## Verdict

Zed's comparison page says it starts in under a second against VS Code's 3-5+ seconds and keeps typing latency under 10 ms where VS Code can exceed 50 ms, but it publishes no method, machine or versions for those figures. The one independent measurement found, a Typometer run by Nikita Prokopov on Zed 0.125.1, found Zed no faster than Sublime Text 4169, and its numbers are only in screenshots. Zed being lighter than an Electron editor is plausible; the specific figures are unverified.

**Why tier D:** First-party figures are bounds in marketing copy with no method, hardware or versions; the independent Typometer comparison is against Sublime Text rather than VS Code and its results are only in images.

## Use it when

- You want a native editor that stays responsive on large files and with many panes open, and VS Code's startup or memory use bothers you
- You value built-in collaboration and AI features without an extension stack

## Skip it when

- You depend on VS Code extensions: Zed cannot run them
- You picked it for latency over another native editor: the only independent run found Sublime Text at least as fast

## How it is fast

Zed is a native binary with its own GPU UI framework (GPUI), which draws the whole window through Metal, Vulkan or DirectX each frame instead of laying out a DOM in Chromium as Electron editors do. Text lives in a rope (SumTree) with incremental tree-sitter parsing, and language servers and extensions (WebAssembly) run outside the UI thread.

## What it costs

- A much smaller extension ecosystem than VS Code, with no compatibility layer
- GPU rendering requires a working Metal, Vulkan or DirectX driver

## Problems with the evidence

- Zed's figures are upper and lower bounds in marketing copy with no method, hardware or versions; the 2023 website charts reposted on the Sublime forum came with no stated method either
- The independent Typometer run is one person on one Mac, on Zed 0.125.1 from March 2024, with the results only in screenshots
- A Sublime forum user reported Zed taking 3 s or more to show its window on Windows 11 in December 2025, against under a second for Sublime Text; that is an anecdote without measurements
- No independent measurement against VS Code with a stated method was found

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-08</summary>

> Welcome to Zed, a high-performance, multiplayer code editor from the creators of [Atom](https://github.com/atom/atom) and [Tree-sitter](https://github.com/tree-sitter/tree-sitter).
>
> — [github.com/zed-industries/zed/blob/9c4be0217f90527a842a388200f8ef0b…](https://github.com/zed-industries/zed/blob/9c4be0217f90527a842a388200f8ef0bd88dacdd/README.md)

> Editor Comparison · Updated May 1, 2026
>
> — [zed.dev/compare/vscode](https://zed.dev/compare/vscode)

> Native Rust app with <1s startup, <10ms typing latency, ~600MB RAM.
>
> — [zed.dev/compare/vscode](https://zed.dev/compare/vscode)

> Zed typically starts in under 1 second versus VS Code's 3-5+ seconds with extensions. Typing latency in Zed stays under 10ms, while VS Code can exceed 50ms under load. Memory usage is often 3-4x lower in Zed.
>
> — [zed.dev/compare/vscode](https://zed.dev/compare/vscode)

> I was suspicious at 75ms insertion latency, so I run tests myself. Sublime Text 4169 vs Zed 0.125.1, macOS 14.2.1,
>
> — [forum.sublimetext.com/t/zed-is-faster-than-sublime-text4/67482?page=2](https://forum.sublimetext.com/t/zed-is-faster-than-sublime-text4/67482?page=2)

> Guess what? Zed is not faster (at least for me):
>
> — [forum.sublimetext.com/t/zed-is-faster-than-sublime-text4/67482?page=2](https://forum.sublimetext.com/t/zed-is-faster-than-sublime-text4/67482?page=2)

> Input.rs, as they suggest on the website
>
> — [forum.sublimetext.com/t/zed-is-faster-than-sublime-text4/67482?page=2](https://forum.sublimetext.com/t/zed-is-faster-than-sublime-text4/67482?page=2)

> On Windows 11, a fresh Zed instance currently takes even about 6-10s to show, when starting it the first time and at least 3s afterwards
>
> — [forum.sublimetext.com/t/zed-is-faster-than-sublime-text4/67482?page=2](https://forum.sublimetext.com/t/zed-is-faster-than-sublime-text4/67482?page=2)

> Zed is a high-performance, multiplayer code editor from the creators of Atom and Tree-sitter. StartupTime
>
> — [forum.sublimetext.com/t/zed-is-faster-than-sublime-text4/67482](https://forum.sublimetext.com/t/zed-is-faster-than-sublime-text4/67482)

</details>
