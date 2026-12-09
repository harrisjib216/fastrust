# Bitfield structs

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md)</sub>

**The default:** Hand-written shift-and-mask accessors over a byte array (or the bitfield crate's macros).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**modular-bitfield (#[bitfield] macro)**](modular-bitfield-modular-bitfield.md) | Attribute macro that generates bitfield structs and accessors; its benchmarks show the generated getters and setters running at the same speed as hand-written shift-and-mask code. | C | ✅ Holds up |
