# SpectRust (locate an image on screen)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Computer vision and OCR](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🔴 abandoned

> Pure-Rust template search on screenshots, 53 ms vs 150 ms for PyAutoGUI on one icon search.

| | |
|---|---|
| **Beats** | PyAutoGUI's locateOnScreen (pyscreeze) in Python |
| **Claimed result** | "over 3x faster than pyautogui"; Python 150ms vs Rust 53ms finding a 225x225px icon on a 1920x1080 screen |
| **Workload** | Locating a 225x225-pixel icon anywhere on a 1920x1080 screen, including the screenshot |
| **Metric** | time per search |
| **Measured** | 2023-07 |
| **Last commit** | 2023-08-27 |
| **Platforms** | Windows, macOS, Linux (through the screenshots crate) |
| **Install** | cargo add spectrust |
| **Links** | [repository](https://github.com/Bullesta/SpectRust) · [documentation](https://docs.rs/spectrust) · [benchmark](https://github.com/Bullesta/SpectRust/blob/9fa29bf294734db46633c11dac4c0ea478c13113/README.md) |

## Verdict

The README says "over 3x faster than pyautogui", but its only numbers are 150 ms for Python and 53 ms for Rust finding a 225x225 icon on a 1920x1080 screen, about 2.8x (derived from page data). It is one task with no stated machine, repetitions, or whether PyAutoGUI used its OpenCV path.

**Why tier D:** Two single numbers in the README with no benchmark code, hardware, toolchain or method.

## Use it when

- Writing Rust automation bots that must find a known image on screen

## Skip it when

- You need scale- or rotation-invariant matching (it compares pixels exactly within a tolerance)
- You already use OpenCV template matching

## How it is fast

Compiled pixel-by-pixel comparison of the template against the screenshot with a per-channel tolerance and a match-fraction threshold, without OpenCV.

## What it costs

- Exact-size pixel matching only

## Problems with the evidence

- One measurement with no machine or method
- PyAutoGUI's speed depends on whether OpenCV is installed, which is not stated

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> It can search the entire screen over 3x faster than pyautogui and does not require OpenCV for options like Confidence.
>
> — [github.com/Bullesta/SpectRust/blob/9fa29bf294734db46633c11dac4c0ea4…](https://github.com/Bullesta/SpectRust/blob/9fa29bf294734db46633c11dac4c0ea478c13113/README.md)

> **Python**: 150ms
>
> — [github.com/Bullesta/SpectRust/blob/9fa29bf294734db46633c11dac4c0ea4…](https://github.com/Bullesta/SpectRust/blob/9fa29bf294734db46633c11dac4c0ea478c13113/README.md)

> **Rust**: 53ms
>
> — [github.com/Bullesta/SpectRust/blob/9fa29bf294734db46633c11dac4c0ea4…](https://github.com/Bullesta/SpectRust/blob/9fa29bf294734db46633c11dac4c0ea478c13113/README.md)

> (Both finding the Rust icon with a size of 225x225px on a 1920x1080 screen)
>
> — [github.com/Bullesta/SpectRust/blob/9fa29bf294734db46633c11dac4c0ea4…](https://github.com/Bullesta/SpectRust/blob/9fa29bf294734db46633c11dac4c0ea478c13113/README.md)

</details>
