# Ropes and text buffers

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md)</sub>

**The default:** ropey, or String for small text.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**jumprope (skip-list rope)**](josephg-jumprope-rs.md) | Skip-list rope with gap-buffer nodes that replayed real editing traces 2.8x to 3.9x faster than ropey, in its author's run and in an independent one. | B | ✅ Holds up |
| [**crop (B-tree rope)**](noib3-crop.md) | B-tree rope with gap-buffer leaves and O(1) clones that replayed real editing traces 3.0x to 3.8x faster than Ropey in its author's benchmark. | C | ✅ Holds up |
