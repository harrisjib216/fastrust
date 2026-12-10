# Clocks and timers

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md)</sub>

**The default:** std::time::Instant::now (clock_gettime(CLOCK_MONOTONIC) through the vDSO on Linux).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**minstant (TSC-based Instant)**](tikv-minstant.md) | Drop-in std::time::Instant that reads the TSC directly on Linux x86; 2.6x faster than std's Instant::now in a 2022 run, and no faster on other platforms. | B | ✅ Holds up |
| [**quanta (TSC-based clock)**](metrics-rs-quanta.md) | TSC-based clock with mockable time and a cached 'recent' time under 2 ns; its 100x lead over Instant::now was measured where the OS clock was unusually slow. | B | 🟡 Holds up in part |
