# Actor frameworks

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md)</sub>

**The default:** actix (ractor or kameo for Tokio-native actors).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**messages (runtime-agnostic async actors)**](popzxc-messages-rs.md) | Runtime-agnostic async actor library; beats actix only when actix handlers return boxed futures (1.18x), and stock synchronous actix is 1.84x faster on the same ring benchmark. | C | 🟡 Holds up in part |
