# System information and host metrics

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md)</sub>

**The default:** sysinfo crate (psutil in Python).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**sys_metrics (host CPU, memory, disk and network metrics)**](martichou-sys-metrics.md) | Synchronous, low-dependency host metrics library for Linux and macOS; its 2021 table beats heim and sysinfo on most single reads, but not on disk partitions, and is AGPL-licensed. | C | 🟡 Holds up in part |
