# RimStack (native RimWorld mod manager)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [File managers](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (GPUI)` · `GPL-3.0-or-later` · 🟢 active

> A native RimWorld mod manager that shows a 1,853-mod list in 0.2 s against 7.0 s for RimSort, measured by different methods on one install.

| | |
|---|---|
| **Beats** | RimSort 1.15.0, the widely used community RimWorld mod manager |
| **Claimed result** | Mod list on screen 0.2 s vs 7.0 s for RimSort 1.15.0 ('About 35 times faster'); window up 0.27 s vs 0.65 s |
| **Workload** | Launch to mod list on screen with 1,853 installed and 101 active RimWorld mods |
| **Metric** | seconds from launch to mod list shown (RimSort: mean of three runs from its logs; RimStack: internal timer) |
| **Last commit** | 2026-12-07 |
| **Platforms** | Windows, macOS, Linux (release downloads) |
| **Install** | Download a release from GitHub, or the nixpkgs rimstack package |
| **Links** | [repository](https://github.com/TheForgotten69/RimStack) · [documentation](https://theforgotten69.github.io/RimStack/) · [benchmark](https://github.com/TheForgotten69/RimStack/blob/f87c00b2c09dd0a262c737de2f8ec8c8476ac9c8/README.md#fast-for-real) |

## Verdict

On one install of 1,853 mods (101 active), the README reports the mod list on screen in 0.2 s for RimStack versus 7.0 s for RimSort, 'about 35 times faster', with the window itself up in 0.27 s vs 0.65 s (2.4x, derived from page data). The two sides are timed differently: RimSort's figure is the average of three runs read from its own log lines, while RimStack's is a single number from an internal timer started in main() (mods_shown_ms). RimStack also keeps a per-mod facts cache on disk (mod-facts.json, keyed by folder stamps), and the README does not say whether the 0.2 s is a first start or a warm one. The machine is not named. A large gap is plausible for a native app against a Python/Qt one, but 35x rests on one unpaired measurement.

**Why tier C:** First-party, single install, unnamed machine, and different timing methods for the two tools.

## Use it when

- You manage large RimWorld mod lists and RimSort's startup or refresh is slow for you

## Skip it when

- You rely on RimSort features or sorting rules that RimStack does not implement

## How it is fast

A native Rust (GPUI) app that keeps per-mod facts on disk keyed by folder stamps, so unchanged mods are not re-analysed, and does heavier scans with rayon; RimSort is a Python application.

## What it costs

- Its own sorting approach (reads mod contents) rather than RimSort's community rules

## Problems with the evidence

- Different timers for the two tools; RimStack's figure is not averaged
- Cold vs warm cache not stated; machine not named

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> Same machine, same install (1,853 mods, 101 active), launch to mod list on screen:
>
> — [github.com/TheForgotten69/RimStack/blob/f87c00b2c09dd0a262c737de2f8…](https://github.com/TheForgotten69/RimStack/blob/f87c00b2c09dd0a262c737de2f8ec8c8476ac9c8/README.md)

> | Mod list on screen | **0.2 s** | 7.0 s | | Window up | **0.27 s** | 0.65 s |
>
> — [github.com/TheForgotten69/RimStack/blob/f87c00b2c09dd0a262c737de2f8…](https://github.com/TheForgotten69/RimStack/blob/f87c00b2c09dd0a262c737de2f8ec8c8476ac9c8/README.md)

> About 35 times faster to your mod list. RimSort's numbers are the average of three runs, from launch until it logs that its window started and that its lists are filled. RimStack's come from its own timer from process start (it prints `mods_shown_ms`).
>
> — [github.com/TheForgotten69/RimStack/blob/f87c00b2c09dd0a262c737de2f8…](https://github.com/TheForgotten69/RimStack/blob/f87c00b2c09dd0a262c737de2f8ec8c8476ac9c8/README.md)

> //! `mod-facts.json`: `{"format":N,"game":"1.6","mods":{"<mod folder>":{"stamp":{…},"facts":{…}}}}`,
>
> — [github.com/TheForgotten69/RimStack/blob/f87c00b2c09dd0a262c737de2f8…](https://github.com/TheForgotten69/RimStack/blob/f87c00b2c09dd0a262c737de2f8ec8c8476ac9c8/crates/core/src/kept/mod_facts.rs)

> STARTED.get_or_init(Instant::now);
>
> — [github.com/TheForgotten69/RimStack/blob/f87c00b2c09dd0a262c737de2f8…](https://github.com/TheForgotten69/RimStack/blob/f87c00b2c09dd0a262c737de2f8ec8c8476ac9c8/crates/app/src/main.rs)

</details>
