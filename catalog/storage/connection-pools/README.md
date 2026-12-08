# Connection pools

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md)</sub>

**The default:** bb8 (async) or r2d2 (sync).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**qp (Quick Pool, lock-free async resource pool)**](astro36-qp.md) | Lock-free async resource pool; 8-11% faster than bb8 at 64 tasks in its author's charts, slower than bb8 at 16 and 256 tasks; unmaintained since 2022. | D | 🟡 Holds up in part |
| [**deadpool (async object and connection pool)**](deadpool-rs-deadpool.md) | Executor-agnostic async object pool; its 'is fast' claim has no numbers, and the one published comparison has it 2.2-3.9x slower than bb8 at checkout. | D | ❌ Doesn't hold up |
