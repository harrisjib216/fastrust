# CRDTs for collaborative text

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md)</sub>

**The default:** automerge or yrs.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**y-octo (Yjs-compatible CRDT)**](toeverything-y-octo.md) | Thread-safe Rust CRDT binary-compatible with Yjs, up to 75x faster than yrs on trace replay and ahead of it on every measured workload. | A | ✅ Holds up |
| [**diamond-types (Eg-walker text CRDT)**](josephg-diamond-types.md) | Plain-text CRDT built on Eg-walker; replayed a real editing trace 2.6x faster than Automerge 2 and 19x faster than yrs through WASM, far from its 5000x headline. | B | 🟡 Holds up in part |
| [**Loro (CRDT library)**](loro-dev-loro.md) | CRDT library for text, lists, maps and trees that replayed a real editing trace 9.3x faster than yrs and 1.25x faster than Automerge 2 through WASM, but lost some tests. | B | 🟡 Holds up in part |
| [**crdt-richtext (Peritext + Fugue rich-text CRDT)**](loro-dev-crdt-richtext.md) | Experimental Rust rich-text CRDT (Peritext on Fugue) that applied a real editing trace 4.7x faster than automerge-wasm and 133x faster than ywasm in 2023; superseded by Loro. | C | 🟡 Holds up in part |
