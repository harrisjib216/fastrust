# Quill (GPUI-based Telegram desktop client)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Web frontend frameworks and GUI toolkits](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Telegram desktop client drawn with GPUI on TDLib; its README reports about a third of Telegram Desktop's memory and a 2x to 4x faster launch, as rounded ratios only.

| | |
|---|---|
| **Beats** | Telegram Desktop 7.2.9/7.3.1 (the official Qt client) |
| **Claimed result** | Against Telegram Desktop on an Apple M1 Pro: memory a minute after launch about a third as much, after opening five chats about 40% as much; window on screen about 4× faster on a warm launch and about 2× faster on a cold launch |
| **Workload** | Launching each client signed in to the same account with its own local cache until the window is on screen, and measuring memory after launch and after opening five chats |
| **Metric** | Time to window on screen and physical memory footprint (ratios) |
| **Hardware** | Apple M1 Pro, 16 GB |
| **OS** | macOS 27.0.1 |
| **Measured** | 2026-10-18 |
| **Last commit** | 2026-12-09 |
| **Platforms** | macOS, Windows 10+ x64 and Linux (Windows and Linux little used) |
| **Install** | Install scripts on the project website (macOS shell script, Windows PowerShell) |
| **Links** | [repository](https://github.com/shinycake/quill) · [benchmark](https://github.com/shinycake/quill/blob/99c02311bca5b776e11f8813e9178ac155c1c029/README.md) |

## Verdict

The comparison is plausible and its method is stated (median of three, macOS footprint including GPU memory, cold launch with the file cache emptied), but it publishes only rounded ratios (about a third of the memory, about 4x faster warm launch, about 2x cold) with no absolute times or memory figures, from one Mac, and the two apps do different amounts of work for 'window on screen'.

**Why tier D:** First-party, ratios only ('about'), no raw numbers or measurement script.

## Use it when

- You want a lighter Telegram client on a Mac and accept experimental software

## Skip it when

- You need a dependable client: the README calls it early and experimental and advises keeping an official app installed
- You need measured numbers on Windows or Linux, which have not been measured

## How it is fast

The interface is drawn on the GPU with GPUI (Zed's UI framework) in one native process over TDLib, with no browser engine or web view.

## What it costs

- Feature coverage of a from-scratch client trails the official app

## Problems with the evidence

- Only rounded ratios are published
- Memory and launch were measured against different Telegram Desktop versions on different dates

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> | Memory a minute after launch | About a third as much | | Memory after opening five chats | About 40% as much | | Window on screen, warm launch | About 4× faster | | Window on screen, cold launch | About 2× faster |
>
> — [github.com/shinycake/quill/blob/99c02311bca5b776e11f8813e9178ac155c…](https://github.com/shinycake/quill/blob/99c02311bca5b776e11f8813e9178ac155c1c029/README.md)

> The machine was an Apple M1 Pro with 16 GB running macOS 27.0.1.
>
> — [github.com/shinycake/quill/blob/99c02311bca5b776e11f8813e9178ac155c…](https://github.com/shinycake/quill/blob/99c02311bca5b776e11f8813e9178ac155c1c029/README.md)

> - **Memory:** physical footprint from macOS `footprint`, which includes GPU memory. Each comparison uses the median of three runs per app. Measured on 8 October 2026 against Telegram Desktop 7.2.9. - **Launch:** the time until the window is on screen. A cold launch empties the file cache first. Measured on 18 October 2026 against Telegram Desktop 7.3.1.
>
> — [github.com/shinycake/quill/blob/99c02311bca5b776e11f8813e9178ac155c…](https://github.com/shinycake/quill/blob/99c02311bca5b776e11f8813e9178ac155c1c029/README.md)

> > Quill is early, experimental software. It is made and tested day to day on a Mac; the Windows and Linux builds pass automated tests but have had little use on real computers so far.
>
> — [github.com/shinycake/quill/blob/99c02311bca5b776e11f8813e9178ac155c…](https://github.com/shinycake/quill/blob/99c02311bca5b776e11f8813e9178ac155c1c029/README.md)

</details>
