# Glob and path matching

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md)</sub>

**The default:** globset (or the glob crate).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**zlob (SIMD glob and file walker, Zig with Rust bindings)**](dmtrkovalenko-zlob.md) | Zig glob and file-walking library with a Rust crate; 2.0x to 3.4x faster than the glob crate on a Linux kernel tree and 3.3x faster than walkdir for a plain walk. | C | ✅ Holds up |
| [**fast-glob (glob matching without a compile step)**](oxc-project-fast-glob.md) | Glob matcher with no compile step, from the oxc project; hundreds of times faster than compiling a globset per call, but not faster than a globset matcher compiled once. | C | 🟡 Holds up in part |
