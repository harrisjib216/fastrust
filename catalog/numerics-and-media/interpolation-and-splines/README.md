# Interpolation and spline curves

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md)</sub>

**The default:** The splines and bspline crates.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**NeoPDF (parton distribution function interpolation)**](qcdlab-neopdf.md) | Rust PDF interpolation library with an LHAPDF-compatible API; in its paper at least 5x faster per interpolation than LHAPDF with identical results, 2.5x+ faster set loading and half-size files. | C | ✅ Holds up |
| [**enterpolation (B-spline sampling)**](nicolasklenert-enterpolation.md) | Generic linear, Bezier and B-spline interpolation; about 3x faster than the bspline crate only with compile-time-sized curves, slightly slower with Vec-backed ones. | C | 🟡 Holds up in part |
