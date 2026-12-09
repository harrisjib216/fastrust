# Circuit breakers

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md)</sub>

**The default:** failsafe (failsafe-rs).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**recloser (lock-free circuit breaker)**](lerouxrgd-recloser.md) | Circuit breaker with atomic state instead of a mutex; about 10-17x faster than failsafe under 8-thread contention in a 2019 benchmark that mostly times the open-state rejection path. | C | 🟡 Holds up in part |
