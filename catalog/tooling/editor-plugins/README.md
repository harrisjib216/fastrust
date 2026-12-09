# Rust-powered editor plugins (Neovim, Vim, Emacs)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md)</sub>

**The default:** the Lua/Vimscript/Elisp implementation or the editor's built-in (nvim-cmp, fzf/ripgrep pickers, Emacs's JSON parser).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**blink.cmp (Neovim completion with a Rust fuzzy matcher)**](saghen-blink-cmp.md) | Neovim completion engine with a SIMD Rust fuzzy matcher; claims 0.5-4ms per keystroke against nvim-cmp's 60ms debounce, but publishes no measurements. | D | 🟡 Holds up in part |
| [**emacs-lsp-booster (LSP wrapper for lsp-mode and eglot)**](blahgeek-emacs-lsp-booster.md) | Rust wrapper that turns LSP JSON into Elisp bytecode so Emacs reads it faster; its ~4x parsing figure lives in a CI log and predates Emacs 30's new JSON parser. | D | 🟡 Holds up in part |
| [**fff / fff.nvim (resident file and content search)**](dmtrkovalenko-fff.md) | Rust file-search core behind fff.nvim and an MCP server; claims 10x over fzf and 20-50x over ripgrep by keeping the index warm, but publishes no search benchmark and its agent test is mixed. | D | 🟡 Holds up in part |
