# Oryx (lightweight text, code and Markdown editor)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Terminals, editors and shells](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `GPL-3.0-only` · 🟢 active

> Native Markdown and text editor: an 8 MB Markdown page in under a second against about 40 s in VS Code's preview, by one rounded run.

| | |
|---|---|
| **Beats** | VS Code 1.138.0 and its Markdown preview; also Zed, Sublime Text, Kate, Lapce, Obsidian, MarkText and Typora |
| **Claimed result** | 8 MB Markdown file: Oryx shows the page in under a second vs Zed's preview about 6 s, Obsidian about 9 s and VS Code's preview about 40 s; memory about 550 MB vs VS Code 2 GB, Zed 2.6 GB, Obsidian 1.3 GB. 50 MB Rust file: colours in under a second (Kate the same, Zed about 23 s); jump 1.5 million lines in under 0.3 s for Oryx, Zed, VS Code and Sublime Text; Oryx about 600 MB vs Sublime Text 200 MB; Sublime Text about 270 frames in 5 seconds vs Oryx about 120 |
| **Workload** | Opening a 50 MB Rust file (1.7 million lines) and an 8 MB Markdown file in each editor on first launch with default settings and no language server, then jumping, scrolling and measuring memory |
| **Metric** | time to display or colour (rounded, one run), peak memory, frames drawn while scrolling |
| **Hardware** | 2019 laptop, Intel Core i7-8565U, 16 GB RAM, NVMe, no dedicated GPU |
| **Toolchain** | Oryx 1.4.0; Zed 1.30.2, VS Code 1.138.0, Sublime Text 4 build 4215, Kate 26.08.3, Lapce 0.4.6, MarkText 0.23.0, Typora 1.14.9, Obsidian 1.15.1 |
| **Measured** | 2026-11-30 |
| **Last commit** | 2026-12-01 |
| **Platforms** | Windows, macOS and Linux |
| **Install** | winget install Steerania.Oryx, the Microsoft Store, brew install --cask wmahfoudh/tap/oryx, .deb/.rpm packages or the AppImage |
| **Links** | [repository](https://github.com/wmahfoudh/oryx) · [documentation](https://github.com/wmahfoudh/oryx#readme) · [benchmark](https://github.com/wmahfoudh/oryx/blob/6eb94ff3695aa940d9bd7a78580677aa3f78173a/PERFORMANCE.md) |

## Verdict

The README's claim that Oryx starts and renders faster than VS Code or Zed rests on one run per editor on two very large files, with rounded figures. On the 8 MB Markdown file the gap is large and believable: the page shown in under a second against about 40 s for VS Code's preview and about 6 s for Zed's, in about 550 MB against VS Code's 2 GB. On the 50 MB Rust file the picture is mixed: Oryx colours the code in under a second, but jumps to a line no faster than VS Code or Sublime Text, keeps a core busy for about three minutes colouring the whole file, scrolls less smoothly than Sublime Text and uses more memory than VS Code. The author says the results are not a ranking.

**Why tier C:** First-party; the machine, date, editor versions and settings are stated, but each editor was run once, figures are rounded, there is no harness, and the two files are extreme sizes rather than everyday documents.

## Use it when

- You open very large Markdown or text files that make Electron editors' previews stall
- You want a Notepad or Notepad++ replacement with Markdown rendering and PDF export

## Skip it when

- You need IDE features: there is no Git client, plugin ecosystem or language server integration
- Huge code files where background colouring keeps a core busy for minutes

## How it is fast

A native GUI that lays out only the first screen before showing it (about 40 ms regardless of file size) and parses, lays out and colours the rest in the background, so opening a huge document is not blocked on processing all of it.

## What it costs

- While Page Down is held Oryx shows text without colours
- Higher memory than Sublime Text on large code files

## Problems with the evidence

- One run per editor, rounded figures, one 2019 laptop
- Only two very large files were compared; everyday-size files were not
- Oryx's own figures are self-reported against the previous release

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-09</summary>

> a 2019 laptop with an Intel Core i7-8565U, 16 GB of RAM, an NVMe drive, and no dedicated GPU.
>
> — [github.com/wmahfoudh/oryx/blob/6eb94ff3695aa940d9bd7a78580677aa3f78…](https://github.com/wmahfoudh/oryx/blob/6eb94ff3695aa940d9bd7a78580677aa3f78173a/PERFORMANCE.md)

> The results are relative: one machine, two files, one run per editor. They are not a ranking, and the other editors do many things that Oryx does not.
>
> — [github.com/wmahfoudh/oryx/blob/6eb94ff3695aa940d9bd7a78580677aa3f78…](https://github.com/wmahfoudh/oryx/blob/6eb94ff3695aa940d9bd7a78580677aa3f78173a/PERFORMANCE.md)

> **How it was measured:** on 30 November 2026, each editor on its first launch, with its default settings and no language server. The two files are a Rust file of 50 MB (1.7 million lines)
>
> — [github.com/wmahfoudh/oryx/blob/6eb94ff3695aa940d9bd7a78580677aa3f78…](https://github.com/wmahfoudh/oryx/blob/6eb94ff3695aa940d9bd7a78580677aa3f78173a/PERFORMANCE.md)

> `markdown-challenge.md`, an 8 MB Markdown file
>
> — [github.com/wmahfoudh/oryx/blob/6eb94ff3695aa940d9bd7a78580677aa3f78…](https://github.com/wmahfoudh/oryx/blob/6eb94ff3695aa940d9bd7a78580677aa3f78173a/PERFORMANCE.md)

> **The editors:** Zed 1.30.2, VS Code 1.138.0, Sublime Text 4 (build 4215), Kate 26.08.3, Lapce 0.4.6, MarkText 0.23.0, Typora 1.14.9 and Obsidian 1.15.1.
>
> — [github.com/wmahfoudh/oryx/blob/6eb94ff3695aa940d9bd7a78580677aa3f78…](https://github.com/wmahfoudh/oryx/blob/6eb94ff3695aa940d9bd7a78580677aa3f78173a/PERFORMANCE.md)

> - Oryx showed the page in under a second. Zed's preview took about 6 s, Obsidian about 9 s and VS Code's preview about 40 s.
>
> — [github.com/wmahfoudh/oryx/blob/6eb94ff3695aa940d9bd7a78580677aa3f78…](https://github.com/wmahfoudh/oryx/blob/6eb94ff3695aa940d9bd7a78580677aa3f78173a/PERFORMANCE.md)

> - Oryx used about 550 MB of memory, Obsidian 1.3 GB, VS Code 2 GB and Zed 2.6 GB.
>
> — [github.com/wmahfoudh/oryx/blob/6eb94ff3695aa940d9bd7a78580677aa3f78…](https://github.com/wmahfoudh/oryx/blob/6eb94ff3695aa940d9bd7a78580677aa3f78173a/PERFORMANCE.md)

> - The code has its colors in under a second in Oryx and in Kate. Zed took about 23 s.
>
> — [github.com/wmahfoudh/oryx/blob/6eb94ff3695aa940d9bd7a78580677aa3f78…](https://github.com/wmahfoudh/oryx/blob/6eb94ff3695aa940d9bd7a78580677aa3f78173a/PERFORMANCE.md)

> - A jump to a line 1.5 million lines down took under 0.3 s in Oryx, Zed, VS Code and Sublime Text.
>
> — [github.com/wmahfoudh/oryx/blob/6eb94ff3695aa940d9bd7a78580677aa3f78…](https://github.com/wmahfoudh/oryx/blob/6eb94ff3695aa940d9bd7a78580677aa3f78173a/PERFORMANCE.md)

> - After it opens the Rust file, Oryx keeps one CPU core busy for about three minutes, to color the whole file.
>
> — [github.com/wmahfoudh/oryx/blob/6eb94ff3695aa940d9bd7a78580677aa3f78…](https://github.com/wmahfoudh/oryx/blob/6eb94ff3695aa940d9bd7a78580677aa3f78173a/PERFORMANCE.md)

> - Oryx used about 600 MB of memory on the Rust file. Sublime Text used 200 MB. VS Code and Kate used a little less than Oryx.
>
> — [github.com/wmahfoudh/oryx/blob/6eb94ff3695aa940d9bd7a78580677aa3f78…](https://github.com/wmahfoudh/oryx/blob/6eb94ff3695aa940d9bd7a78580677aa3f78173a/PERFORMANCE.md)

> It drew about 270 frames in the 5 seconds, and Oryx about 120.
>
> — [github.com/wmahfoudh/oryx/blob/6eb94ff3695aa940d9bd7a78580677aa3f78…](https://github.com/wmahfoudh/oryx/blob/6eb94ff3695aa940d9bd7a78580677aa3f78173a/PERFORMANCE.md)

> staying flat at 40 ms regardless of file size
>
> — [github.com/wmahfoudh/oryx/blob/6eb94ff3695aa940d9bd7a78580677aa3f78…](https://github.com/wmahfoudh/oryx/blob/6eb94ff3695aa940d9bd7a78580677aa3f78173a/PERFORMANCE.md)

> While it starts and renders faster than heavyweights like VS Code or Zed
>
> — [github.com/wmahfoudh/oryx/blob/6eb94ff3695aa940d9bd7a78580677aa3f78…](https://github.com/wmahfoudh/oryx/blob/6eb94ff3695aa940d9bd7a78580677aa3f78173a/README.md)

</details>
