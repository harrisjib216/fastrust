# Technical analysis indicators

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md)</sub>

**The default:** ta-rs (the ta crate) for Rust streaming indicators; TA-Lib in Python.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**fugazi (incremental trading indicators and backtesting engine, Rust with Python bindings)**](acpuchades-fugazi.md) | Streaming (per-bar) indicators that match or beat TA-Lib's array C code on most indicators, with a stated 3.5x loss on stddev for accuracy. | A | ✅ Holds up |
| [**volas (OHLCV DataFrame and technical indicators for Python)**](kaelzhang-volas.md) | Rust-backed OHLCV DataFrame for Python: refreshes indicators on a new bar in under 1 µs against about 15 µs for TA-Lib recomputing. | A | ✅ Holds up |
| [**ferro-ta (Rust technical-analysis indicators for Python and other languages)**](pratikbhadane24-ferro-ta.md) | Rust indicator library with TA-Lib-style API; near parity with TA-Lib on a curated 12, slower on 29 of 55 in its own full table. | A | 🟡 Holds up in part |
| [**RaptorBT (Rust strategy runtime's indicator library, against TA-Lib)**](alphabench-raptorbt.md) | Rust backtesting and live-trading runtime whose indicators are mostly slower than TA-Lib one at a time, and 3-10x faster only when expressions share work or parameters are swept. | A | 🟡 Holds up in part |
| [**talib-rs (pure-Rust TA-Lib replacement, against C TA-Lib)**](0xcjun-talib-rs.md) | Bit-exact, C-free TA-Lib replacement with 158 indicators: median speed equal to C TA-Lib, with 1.5-10x wins on a handful of indicators at long series. | A | 🟡 Holds up in part |
| [**Wickra (technical-analysis indicators)**](wickra-lib-wickra.md) | Streaming technical indicators far faster than recompute-per-tick Python libraries; in Rust, ta-rs streams all six measured indicators faster and only its SIMD batch beats kand. | A | 🟡 Holds up in part |
| [**OpenAlgo Python library (indicators moved from Numba to a Rust core)**](marketcalls-openalgo-python-library.md) | OpenAlgo's indicators rewritten in Rust; the 50-2,500x speedups are against the old Numba kernels run without the JIT, so they overstate the gain. | C | 🟡 Holds up in part |
| [**ta-tools (Rust/WebAssembly technical-analysis indicators for JavaScript)**](bnn1-ta-tools.md) | Technical-analysis indicators in Rust compiled to WASM that beat JavaScript libraries on large batch calculations but are level or slower on small inputs and single streaming updates. | C | 🟡 Holds up in part |
| [**Haze-Library (Rust technical-analysis indicators for Python, PyPI: haze-library)**](kwannz-haze.md) | A proprietary-licensed Rust indicator library whose 5-8x-over-TA-Lib table has no benchmark code behind it. | D | ❌ Doesn't hold up |
