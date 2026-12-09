# blink.cmp (Neovim completion with a Rust fuzzy matcher)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered editor plugins (Neovim, Vim, Emacs)](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Neovim completion engine with a SIMD Rust fuzzy matcher; claims 0.5-4ms per keystroke against nvim-cmp's 60ms debounce, but publishes no measurements.

| | |
|---|---|
| **Beats** | nvim-cmp, the standard Neovim completion plugin, written in Lua |
| **Claimed result** | Updates on every keystroke with 0.5-4ms of overhead, versus nvim-cmp's default debounce of 60ms with 2-50ms hitches from processing; frizbee matcher ~6x the performance of FZF (TODO: add benchmarks) |
| **Workload** | Interactive completion in Neovim: refiltering and re-sorting LSP, buffer, path and snippet items on each keystroke |
| **Metric** | per-keystroke latency (unmeasured claim) |
| **Toolchain** | frizbee 0.13 through mlua 0.11 (LuaJIT module) |
| **Last commit** | 2026-12-04 |
| **Platforms** | Neovim 0.12+; prebuilt fuzzy-matcher binaries for Linux (glibc, musl, Android), macOS, Windows, FreeBSD and OpenBSD on x86_64 and aarch64, with a Lua fallback elsewhere |
| **Install** | lazy.nvim: { 'saghen/blink.cmp', version = '1.*' } |
| **Links** | [repository](https://github.com/saghen/blink.cmp) · [documentation](https://cmp.saghen.dev/) · [benchmark](https://github.com/saghen/blink.cmp/blob/548789e0c5c799405d78fca3c89b2f855c1e5d10/doc/index.md) |

## Verdict

The speed claim against nvim-cmp, 0.5-4ms of overhead per keystroke versus nvim-cmp's default debounce of 60ms with 2-50ms hitches, is not backed by any published measurement: no benchmark, harness or machine accompanies it, and it sets blink's processing time against a configurable delay (nvim-cmp's performance.debounce defaults to 60). The supporting '~6x the performance of FZF' for its frizbee matcher carries a 'TODO: add benchmarks' in the architecture notes, and there are no numbers for the Rust matcher against blink's own Lua fallback. The plugin is popular and likely feels faster, but the published figures are assertions.

**Why tier D:** First-party documentation statements with no benchmark code, data or environment; the matcher's own repository (saghen/frizbee, catalogued separately) has the real benchmarks.

## Use it when

- You want completion that refilters on every keystroke without a debounce
- Large completion lists (10k+ items) where a compiled matcher matters

## Skip it when

- You depend on nvim-cmp-only sources not covered by blink.compat
- You cannot use the prebuilt binary or Cargo: the Lua fallback gives up the Rust matcher's advantages

## How it is fast

Filtering and sorting run in Rust through an mlua FFI module using frizbee, a SIMD Smith-Waterman matcher that skips fzf's prefilter so it can tolerate typos, and results are drawn through Neovim's decoration provider. nvim-cmp does matching and sorting in Lua and waits a debounce interval before refreshing the menu.

## What it costs

- Ships a native library per platform, downloaded on release tags
- Typo-tolerant ranking differs from fzf-style exact subsequence matching

## Problems with the evidence

- No published benchmark for the plugin or for Rust vs the Lua fallback
- Comparing processing time to nvim-cmp's debounce setting is not like for like; nvim-cmp's debounce can be lowered
- The fzf comparison is marked TODO in the project's own docs

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> Updates on every keystroke with 0.5-4ms of overhead, versus nvim-cmp's default debounce of 60ms with 2-50ms hitches from processing
>
> — [github.com/saghen/blink.cmp/blob/548789e0c5c799405d78fca3c89b2f855c…](https://github.com/saghen/blink.cmp/blob/548789e0c5c799405d78fca3c89b2f855c1e5d10/doc/index.md)

> The fuzzy matching uses smith-waterman, same as FZF, but implemented in SIMD for ~6x the performance of FZF (TODO: add benchmarks).
>
> — [github.com/saghen/blink.cmp/blob/548789e0c5c799405d78fca3c89b2f855c…](https://github.com/saghen/blink.cmp/blob/548789e0c5c799405d78fca3c89b2f855c1e5d10/doc/development/architecture.md)

> However, for unsupported systems or when the download fails, it will automatically fallback to a Lua implementation, emitting a warning.
>
> — [github.com/saghen/blink.cmp/blob/548789e0c5c799405d78fca3c89b2f855c…](https://github.com/saghen/blink.cmp/blob/548789e0c5c799405d78fca3c89b2f855c1e5d10/doc/configuration/fuzzy.md)

> frizbee = "0.13.0"
>
> — [github.com/saghen/blink.cmp/blob/548789e0c5c799405d78fca3c89b2f855c…](https://github.com/saghen/blink.cmp/blob/548789e0c5c799405d78fca3c89b2f855c1e5d10/Cargo.toml)

> debounce = 60,
>
> — [github.com/hrsh7th/nvim-cmp/blob/fe29aba4117227a6df637bc41e4b4fb4e9…](https://github.com/hrsh7th/nvim-cmp/blob/fe29aba4117227a6df637bc41e4b4fb4e98864a0/lua/cmp/config/default.lua)

</details>
