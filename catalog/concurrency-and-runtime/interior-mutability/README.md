# Interior mutability (cells)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md)</sub>

**The default:** std::cell::RefCell (and Cell).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**unchecked-refcell (RefCell without release-mode borrow checks)**](mcmah309-unchecked-refcell.md) | RefCell look-alike that checks borrows in debug builds and skips them in release: 3-4x faster per borrow, at the price of undefined behaviour if a borrow rule is ever broken. | C | ✅ Holds up |
