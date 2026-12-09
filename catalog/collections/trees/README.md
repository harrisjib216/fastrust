# Tree data structures

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md)</sub>

**The default:** ego-tree or indextree (arena trees addressed by node ids).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**tree-flat (pre-order tree stored in flat vectors)**](mamcx-tree-flat.md) | A tree stored as three pre-order Vecs; its one published 5x over ego-tree comes from a benchmark where only the ego-tree side does a linear search and both clone the tree. | C | ❌ Doesn't hold up |
