# Text wrapping

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md)</sub>

**The default:** textwrap.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**@rust-js-replacements/wrap-ansi (Rust drop-in for chalk/wrap-ansi via napi-rs and wasm)**](teddydarkvador-rust-js-replacements-wrap-ansi.md) | A same-output Rust wrap-ansi that is 1.6-3.8x faster on ASCII and coloured CLI text and 7-16x on emoji and CJK. | A | ✅ Holds up |
| [**bwrap (allocation-free greedy text wrapping)**](micl2e2-bwrap.md) | A no_std greedy text wrapper whose README chart beats textwrap by a wide margin on multi-megabyte single paragraphs, against textwrap's slower optimal-fit default. | D | 🟡 Holds up in part |
