# Diffing

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md)</sub>

**The default:** The similar crate.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**imara-diff (Myers and Histogram line diff)**](pascalkuthe-imara-diff.md) | Line diff library with git's Histogram and a heuristic Myers that diffed 2.8x to 4.7x faster than similar in an independent run; its own 30x claim has no data. | B | 🟡 Holds up in part |
| [**diff-match-patch-rs**](anubhabb-diff-match-patch-rs.md) | Rust port of Google's diff-match-patch; patch_apply is 17x to 23x faster than other Rust ports, but diffing is roughly level with them and behind go-diff. | C | 🟡 Holds up in part |
| [**rapid-diff (jsdiff's line diff ported to Rust, native addon and WebAssembly, against jsdiff)**](imnitish-dev-rapid-diff.md) | Rust port of jsdiff's line diff and patch functions with identical output; 3-10x faster natively in Node, but its WebAssembly build is only 1.4-2x faster than jsdiff 10. | C | 🟡 Holds up in part |
