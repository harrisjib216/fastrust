# Technical analysis indicators

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md)</sub>

**The default:** ta-rs (the ta crate) for Rust streaming indicators; TA-Lib in Python.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**volas (OHLCV DataFrame and technical indicators for Python)**](kaelzhang-volas.md) | Rust-backed OHLCV DataFrame for Python: refreshes indicators on a new bar in under 1 µs against about 15 µs for TA-Lib recomputing. | A | ✅ Holds up |
| [**talib-rs (pure-Rust TA-Lib replacement, against C TA-Lib)**](0xcjun-talib-rs.md) | Bit-exact, C-free TA-Lib replacement with 158 indicators: median speed equal to C TA-Lib, with 1.5-10x wins on a handful of indicators at long series. | A | 🟡 Holds up in part |
| [**Wickra (technical-analysis indicators)**](wickra-lib-wickra.md) | Streaming technical indicators far faster than recompute-per-tick Python libraries; in Rust, ta-rs streams all six measured indicators faster and only its SIMD batch beats kand. | A | 🟡 Holds up in part |
