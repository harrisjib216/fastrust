# GPU texture compression (BCn/ASTC)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md)</sub>

**The default:** Microsoft DirectXTex (texconv) for BCn, ARM astcenc for ASTC.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**rusty_dds (pure-Rust DDS container, BCn and ASTC texture codec)**](remade-with-rust-rusty-dds.md) | Pure-Rust DDS toolkit whose BC7 encoder is two orders of magnitude faster than DirectXTex's BC7_QUICK per core; its '24/24 faster' encode headline is mostly threads. | C | 🟡 Holds up in part |
