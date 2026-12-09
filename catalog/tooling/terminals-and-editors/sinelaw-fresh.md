# Fresh (terminal text editor with lazy loading of huge files)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Terminals, editors and shells](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `GPL-3.0-or-later` · 🟢 active

> Non-modal terminal editor that opens huge files lazily: ~600 ms for a 2 GB log vs 6.5 s in Neovim, in one informal run.

| | |
|---|---|
| **Beats** | Neovim, Emacs and VS Code opening the same file |
| **Claimed result** | 2 GB log file with ANSI codes: Fresh ~600ms, ~36 MB; Neovim ~6.5 seconds, ~2 GB; Emacs ~10 seconds, ~2 GB; VS Code ~20 seconds, OOM killed |
| **Workload** | Opening a 2 GB log file containing ANSI color codes |
| **Metric** | load time and memory |
| **Measured** | 2025-12-03 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Linux, macOS, Windows terminals |
| **Install** | cargo install fresh-editor (or release binaries) |
| **Links** | [repository](https://github.com/sinelaw/fresh) · [documentation](https://getfresh.dev/) · [benchmark](https://news.ycombinator.com/item?id=46135067) |

## Verdict

Opening a 2 GB log file took about 600 ms in Fresh against about 6.5 s in Neovim, 10 s in Emacs and 20 s in VS Code, because Fresh reads only the visible piece of a large file while the others load it whole. That holds for its design, but it is one informal run on unstated hardware, with no editor versions or settings (Neovim and Emacs both have large-file modes), and it measures opening only, not search or editing across the file.

**Why tier D:** A one-off 'quick benchmark' in the author's Show HN post, with approximate figures and no hardware, versions or script.

## Use it when

- Viewing or lightly editing multi-gigabyte logs in a terminal

## Skip it when

- Normal-sized source files, where startup differences between editors are small
- Operations that must scan the whole file, which still cost a full read

## How it is fast

Files over 10 MB are opened lazily through a piece tree that reads chunks on demand, shows byte offsets until a line index is requested, and skips starting a language server.

## What it costs

- Large files show byte offsets instead of line numbers until scanned

## Problems with the evidence

- One informal run, approximate numbers
- No editor versions, settings or hardware
- Only Fresh rendered the ANSI colors, so the work differed

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> I did a quick benchmark loading a 2GB log file with ANSI color codes.
>
> — [news.ycombinator.com/item?id=46135067](https://news.ycombinator.com/item?id=46135067)

> Fresh:   Load Time: *~600ms*     | Memory: *~36 MB*
>
> — [news.ycombinator.com/item?id=46135067](https://news.ycombinator.com/item?id=46135067)

> Neovim:  Load Time: ~6.5 seconds | Memory: ~2 GB
>
> — [news.ycombinator.com/item?id=46135067](https://news.ycombinator.com/item?id=46135067)

> Emacs:   Load Time: ~10 seconds  | Memory: ~2 GB
>
> — [news.ycombinator.com/item?id=46135067](https://news.ycombinator.com/item?id=46135067)

> VS Code: Load Time: ~20 seconds  | Memory: OOM Killed (~4.3 GB available)
>
> — [news.ycombinator.com/item?id=46135067](https://news.ycombinator.com/item?id=46135067)

> (Only Fresh rendered the ansi colors.)
>
> — [news.ycombinator.com/item?id=46135067](https://news.ycombinator.com/item?id=46135067)

> Large files open instantly because Fresh loads them lazily, a piece at a time, and they don't start a language server.
>
> — [github.com/sinelaw/fresh/blob/0bc9abb438aa12eefa4c0449e5adce1fab6bd…](https://github.com/sinelaw/fresh/blob/0bc9abb438aa12eefa4c0449e5adce1fab6bd06f/docs/features/navigation.md)

</details>
