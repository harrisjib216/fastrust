# Software floating point

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md)</sub>

**The default:** Berkeley SoftFloat 3e (C).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**softfpu (software IEEE and x87 80-bit floating point, against Berkeley SoftFloat 3e)**](robertothais-softfpu.md) | Safe-Rust, no_std soft-float library for 32-, 64- and 80-bit arithmetic and x87 transcendentals that beat Berkeley SoftFloat 3e in 39 of 40 native comparisons, mostly by 1.2x-2x. | C | ✅ Holds up |
