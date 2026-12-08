# Entity component systems

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md)</sub>

**The default:** bevy_ecs (used standalone or through Bevy).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**hecs (archetypal ECS library)**](ralith-hecs.md) | Minimal archetypal ECS world; 1.1x-7.9x faster than bevy_ecs on construction, entity operations, random access and iteration in a 2026 suite, but slower on most fragmented queries. | B | 🟡 Holds up in part |
| [**shipyard (sparse-set ECS)**](leudz-shipyard.md) | Sparse-set ECS; 3x faster add/remove and 8x faster fragmented iteration than bevy_ecs in a 2026 suite, but 1.8x slower plain iteration and far slower multi-component fragmented queries. | B | 🟡 Holds up in part |
| [**specs (parallel ECS with bitset joins)**](slide-rs-specs.md) | Parallel ECS with per-component storages joined by hierarchical bitsets; 15x faster add/remove than bevy_ecs 0.5 in 2021, but slower at insert, iteration and scheduling, and unmeasured since. | B | 🟡 Holds up in part |
| [**legion (archetypal ECS)**](amethyst-legion.md) | Archetypal ECS with a parallel system scheduler; 1.7x-3.5x faster than bevy_ecs 0.5 on insert, iteration and scheduling in 2021, but unmaintained since and never measured against a current bevy_ecs. | C | 🟡 Holds up in part |
