# Plotting and charts

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md)</sub>

**The default:** plotters (matplotlib in Python).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**ManimGX (Manim API on a Rust/wgpu engine)**](academa-labs-manimgx.md) | Manim-compatible animation engine on Rust and wgpu: five 1080p60 scenes in 3.1 s against 279 s for ManimCE. | A | ✅ Holds up |
| [**dataviz (plotting library)**](dataviz-rs-dataviz.md) | A Rust plotting library with its own rasterizer that beats plotters on most charts in its own benchmarks and matplotlib by 8x to 53x. | C | ✅ Holds up |
| [**rustplotlib (matplotlib-compatible plotting with a tiny-skia renderer)**](thi4gon-rustplotlib.md) | A from-scratch Rust reimplementation of the matplotlib pyplot API that saves simple figures 2-6x faster, with an 18.7x histogram headline and no gain on large line plots. | C | 🟡 Holds up in part |
| [**sdr-heatmap (rtl_power CSV to heatmap image)**](j2ghz-sdr-heatmap.md) | Rust renderer for rtl_power sweeps that is 12-14x faster than heatmap.py but does not yet draw its frequency header or palettes. | C | 🟡 Holds up in part |
