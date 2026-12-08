# Glob and path matching

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md)</sub>

**The default:** globset (or the glob crate).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**fast-glob (glob matching without a compile step)**](oxc-project-fast-glob.md) | Glob matcher with no compile step, from the oxc project; hundreds of times faster than compiling a globset per call, but not faster than a globset matcher compiled once. | C | 🟡 Holds up in part |
