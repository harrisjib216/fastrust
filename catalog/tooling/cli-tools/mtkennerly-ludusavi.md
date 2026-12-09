# Ludusavi (PC game save backup)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Cross-platform game save backup tool with GUI and CLI; its README's 2022 run scanned in 10 s and backed up in 4.5 s where GameSave Manager took 2 min and 4 min 16 s.

| | |
|---|---|
| **Beats** | GameSave Manager v3.1.512.0 (closed-source Windows backup tool for game saves) |
| **Claimed result** | Whole-system scan: GameSave Manager 2 minutes vs Ludusavi 10 seconds (12x, derived from page data); backup right after: 4 minutes 16 seconds vs 4.5 seconds (about 57x, derived from page data). GSM found 257 games with 2.84 GB, Ludusavi 297 games with 2.95 GiB |
| **Workload** | Scan a Windows PC for game save data and then back it all up, each tool with default settings on the same hardware |
| **Metric** | time |
| **OS** | Windows (GameSave Manager is Windows-only) |
| **Toolchain** | GameSave Manager v3.1.512.0; Ludusavi version not stated (the comparison was added in November 2022) |
| **Measured** | 2022-11-16 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Windows, Linux and macOS (GUI and CLI); Steam Deck |
| **Install** | brew install ludusavi, cargo install ludusavi, winget, Flathub or a release binary |
| **Links** | [repository](https://github.com/mtkennerly/ludusavi) · [documentation](https://github.com/mtkennerly/ludusavi/tree/master/docs/help) · [benchmark](https://github.com/mtkennerly/ludusavi/blob/9917157d228085a8a9cf4ab73ed4237ab5a84f11/README.md#comparison-with-other-tools) |

## Verdict

The README reports one side-by-side on the same machine: a full-system scan took 2 minutes in GameSave Manager against 10 seconds in Ludusavi, and the following backup 4 minutes 16 seconds against 4.5 seconds. The gap is large enough that it plausibly still holds, but it is a single run, added to the README in November 2022, against a closed tool version of that time, with no hardware, OS or backup settings given, and the two tools found different sets of games (257 vs 297).

**Why tier C:** First-party prose in the README with the competitor's version but no machine, storage, settings or method beyond 'same hardware and default settings'; one run.

## Use it when

- Backing up save data for many PC games across Steam, GOG, Epic and other launchers, especially from scripts via its CLI
- You need the same tool on Windows, Linux, macOS or a Steam Deck

## Skip it when

- You rely on GameSave Manager's symlink feature, which Ludusavi does not support

## How it is fast

Ludusavi checks only the save paths listed for each game in its manifest (sourced from PCGamingWiki) and scans and copies with Rayon worker threads; the README gives no detail of how GameSave Manager scans.

## What it costs

- Coverage depends on the community manifest; games missing from it need custom entries

## Problems with the evidence

- One run, added to the README in November 2022 against GameSave Manager v3.1.512.0; both tools have changed since
- No hardware, storage or backup settings stated; the tools found different game sets (257 vs 297)
- First-party comparison against a closed-source competitor

## Evidence

<details>
<summary>3 quotes from the sources, checked 2026-12-09</summary>

> * [GameSave Manager](https://www.gamesave-manager.com) (as of v3.1.512.0):   * Only supports Windows.   * Much slower than Ludusavi. On the same hardware and with default settings,     an initial scan of the whole system takes 2 minutes in GSM versus 10 seconds in Ludusavi.     Performing a backup immediately after that scan takes 4 minutes 16 seconds in GSM versus 4.5 seconds in Ludusavi.     In …
>
> — [github.com/mtkennerly/ludusavi/blob/9917157d228085a8a9cf4ab73ed4237…](https://github.com/mtkennerly/ludusavi/blob/9917157d228085a8a9cf4ab73ed4237ab5a84f11/README.md)

>   * Can create symlinks for games and game data.     Ludusavi does not support this.
>
> — [github.com/mtkennerly/ludusavi/blob/9917157d228085a8a9cf4ab73ed4237…](https://github.com/mtkennerly/ludusavi/blob/9917157d228085a8a9cf4ab73ed4237ab5a84f11/README.md)

> This tool uses the [Ludusavi Manifest](https://github.com/mtkennerly/ludusavi-manifest) for info on what to back up for each game.
>
> — [github.com/mtkennerly/ludusavi/blob/9917157d228085a8a9cf4ab73ed4237…](https://github.com/mtkennerly/ludusavi/blob/9917157d228085a8a9cf4ab73ed4237ab5a84f11/README.md)

</details>
