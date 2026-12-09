# Procedural noise

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md)</sub>

**The default:** noise-rs (the noise crate).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**fastnoise2 (Rust bindings to the C++ FastNoise2 SIMD library)**](lemonzyy-fastnoise2-rs.md) | Safe Rust wrapper for the C++ FastNoise2 SIMD node-graph noise library; 2.4x-14x faster than noise-rs in a third-party fBm benchmark. | B | ✅ Holds up |
| [**simdnoise (SIMD Simplex and Cellular noise)**](verpeteren-rust-simd-noise.md) | SIMD block generator for Simplex and Cellular noise with runtime CPU detection; 4.2x-7.6x faster than noise-rs in a third-party benchmark. | B | ✅ Holds up |
| [**quick-noise (SIMD grid and batch noise)**](alysara-quick-noise.md) | SIMD Perlin, Value, Simplex and Cellular noise; 4x-19x faster than noise-rs per arbitrary point and 32x-257x on uniform grids, in its author's benchmark. | C | ✅ Holds up |
| [**libnoise (Rust noise library inspired by libnoise for C++)**](cookiephone-libnoise-rs.md) | Generator-combinator noise library (1D-4D, f64); 1.6x-12x faster than noise-rs in noiz's book but on par or slower in quick-noise's fBm table. | B | 🟡 Holds up in part |
| [**noise-functions (static-table noise functions)**](bluurryy-noise-functions.md) | Lightweight f32 noise functions with static hashing; 2x-5x faster than noise-rs on 2D Perlin, Value and Cellular, slower on 3D Simplex, in a third-party benchmark. | B | 🟡 Holds up in part |
| [**noiz (configurable noise for Bevy)**](elliottjpierce-noiz.md) | Composable, no_std noise library for Bevy; its own book shows 1.2x-11x over noise-rs, an independent fBm benchmark roughly parity. | B | 🟡 Holds up in part |
| [**fastnoise-lite (Rust port of FastNoise Lite)**](auburn-fastnoiselite.md) | Rust port of the portable FastNoise Lite library; not faster than noise-rs overall in two third-party benchmarks. | B | ❌ Doesn't hold up |
