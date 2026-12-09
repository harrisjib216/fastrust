# Erasure coding (Reed-Solomon)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md)</sub>

**The default:** reed-solomon-erasure.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**rusty_erasure (Reed-Solomon erasure coding, against Intel ISA-L)**](remade-with-rust-rusty-erasure.md) | Pure-Rust, byte-identical port of ISA-L's Reed-Solomon erasure coding that matched or beat Intel's GFNI assembly on one CPU: encode 0.99-1.64x, recovery 1.22-1.26x. | C | ✅ Holds up |
| [**reed-solomon-simd (O(n log n) Reed-Solomon erasure coding, Leopard-RS algorithm)**](anderstrier-reed-solomon-simd.md) | O(n log n) Reed-Solomon erasure coding over GF(2^16); claims to beat reed-solomon-erasure and three others except small decodes, with no rival numbers shown. | D | 🟡 Holds up in part |
