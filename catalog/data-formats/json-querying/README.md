# JSON querying (jq filters and JSONPath)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md)</sub>

**The default:** jq (the C command-line tool, 1.7+).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**jaq (jq clone in Rust)**](01mf02-jaq.md) | A jq clone in Rust; its own benchmarks beat jq 1.8.1 on 23 of 30 interpreter-heavy filters, up to about 15x, but lose on 7 and match it on startup. | A | 🟡 Holds up in part |
