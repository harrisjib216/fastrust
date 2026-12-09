# Persistent collections

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md)</sub>

**The default:** im / im-rc 15.1 (or imbl, its maintained fork).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**im_ternary_tree (TernaryTreeList persistent sequence)**](calcit-lang-ternary-tree-rs.md) | Persistent 2-3 ternary tree list with finger-tree-style shallow ends; 1.4-3.2x faster than rpds' persistent vector at bulk build and tail push/pop, up to 33x slower at random reads. | A | 🟡 Holds up in part |
| [**imbl (maintained fork of the im persistent collections)**](jneem-imbl.md) | Maintained fork of im; its HashMap is 1.4x-5.6x faster than im's, but its OrdMap only wins on clone-then-mutate and std still beats both when nothing is shared. | A | 🟡 Holds up in part |
| [**perennial (im-compatible persistent collections)**](avarok-cybersecurity-perennial.md) | im-compatible persistent collections with an RRB Vector; concatenates 28.7x faster than imbl, but its HashMap inserts, lookups and removes are slower than imbl's. | A | 🟡 Holds up in part |
| [**fral (functional random-access lists)**](lucasem-fral.md) | Okasaki's purely functional random-access list (O(1) cons, O(log n) get); in 2018 it beat im 10's Vector at the front but lost on lookups, and im has since replaced that Vector. | C | 🟡 Holds up in part |
| [**vart**](surrealdb-vart.md) | SurrealDB's versioned adaptive radix trie: point reads about 2x faster than BTreeMap and 1.6x faster than imbl::OrdMap, but slower inserts and range scans. | C | 🟡 Holds up in part |
