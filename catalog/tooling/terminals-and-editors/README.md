# Terminals, editors and shells

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md)</sub>

**The default:** The platform's default terminal (xterm or GNOME Terminal, Terminal.app, conhost or Windows Terminal), tmux, VS Code or Vim, bash or zsh with a native prompt, and fzf.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**mosh-rs (mosh rewritten in Rust)**](arunjay4213-mosh-rs.md) | A protocol-compatible Rust port of mosh that measures the same keystroke, output and recovery times as mosh 1.4.0 with a third of the memory, less server CPU and a native Windows client. | A | ✅ Holds up |
| [**wongtty (Rust terminal engine for wasm and N-API, with an xterm.js-compatible Terminal API)**](openwong2kim-wongtty.md) | An Alacritty-based terminal engine in wasm with the xterm.js API: about 3.5x less renderer memory for many panes and 2.7-8x faster parsing than xterm.js headless, but slower whole-buffer text reads. | A | ✅ Holds up |
| [**posh-tabcomplete (git tab completion for PowerShell)**](domsleee-posh-tabcomplete.md) | Rust-backed tab completion for git, npm and cargo in PowerShell that loads about 6x faster than posh-git and completes about 2x faster. | C | ✅ Holds up |
| [**zsh-patina (Zsh command-line syntax highlighting through a Rust daemon)**](michel-kraemer-zsh-patina.md) | Zsh syntax highlighting done by a shared Rust daemon using syntect; about 5x lower input lag and 6x lower command lag than zsh-syntax-highlighting in zsh-bench. | C | ✅ Holds up |
| [**Romacs (Emacs in Rust)**](romacs-org-romacs.md) | Emacs-compatible editor rewritten in Rust with a multi-threaded core; 1.2-180x faster than GNU Emacs on editing operations, slower on pure Elisp. | A | 🟡 Holds up in part |
| [**Alacritty (GPU-rendered terminal emulator)**](alacritty-alacritty.md) | OpenGL terminal emulator that sinks output several times faster than most default terminals, but in independent tests its keypress latency was no better than xterm, Terminal.app or conhost. | B | 🟡 Holds up in part |
| [**beamterm (terminal-emulator example)**](junkdog-beamterm.md) | GPU terminal renderer for WebGL2 and OpenGL 3.3 whose example terminal beats alacritty and Konsole on cell-update and throughput tests but loses on scrolling and unicode. | C | 🟡 Holds up in part |
| [**skim (sk, fuzzy finder)**](skim-rs-skim.md) | Rust fzf alternative; in its own runs it was 1.9x to 4x faster than fzf 0.70 at 10M to 100M lines, but tied at 100K and slower at 1M. | C | 🟡 Holds up in part |
| [**zshrs (zsh-compatible shell with a bytecode VM and JIT)**](menketechnologies-zshrs.md) | zsh port in Rust with a bytecode VM, Cranelift JIT and in-process coreutils; faster than zsh at command substitution and string appends, slower at start-up and loops. | C | 🟡 Holds up in part |
| [**Fresh (terminal text editor with lazy loading of huge files)**](sinelaw-fresh.md) | Non-modal terminal editor that opens huge files lazily: ~600 ms for a 2 GB log vs 6.5 s in Neovim, in one informal run. | D | 🟡 Holds up in part |
| [**rust-vcprompt (version-control shell prompt, against Python git-prompt)**](sscherfke-rust-vcprompt.md) | A small Rust program that prints git or hg status for a shell prompt in about 12-24 ms, against at least 50 ms for the Python git-prompt. | D | 🟡 Holds up in part |
| [**Zed (code editor)**](zed-industries-zed.md) | Native Rust editor claiming sub-second startup and sub-10 ms typing latency vs VS Code, with no published method; an independent Typometer run found it no faster than Sublime Text. | D | 🟡 Holds up in part |
| [**starship (cross-shell prompt)**](starship-starship.md) | Cross-shell prompt billed as blazing-fast; in zsh-bench it added 35 ms per command in a git repo, 7x a plain vcs_info prompt and 19x powerlevel10k. | B | ❌ Doesn't hold up |
| [**WezTerm (GPU-accelerated terminal emulator and multiplexer)**](wezterm-wezterm.md) | GPU-rendered terminal and multiplexer whose keypress latency and output throughput in third-party tests were no better than the platform's own terminals, except legacy conhost and xterm on throughput. | B | ❌ Doesn't hold up |
| [**SideX (VS Code workbench on Tauri with a Rust backend)**](sidenai-sidex.md) | Port of the VS Code workbench from Electron to Tauri and the system webview; its 16.4 MB vs 797.8 MB figure is app bundle size on disk, not memory, and no memory or speed benchmark is published. | D | ❌ Doesn't hold up |
