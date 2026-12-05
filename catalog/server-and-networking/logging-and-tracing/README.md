# Logging and tracing

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md)</sub>

**The default:** tracing with tracing-subscriber, or log with env_logger.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**fastrace (formerly minitrace)**](fast-fastrace.md) | Span-based tracing library whose '100x faster than tracing' comes from 2022 runs on the slowest of four VMs; elsewhere 29-36x at 100 spans and about 5x for one span. | A | 🟡 Holds up in part |
