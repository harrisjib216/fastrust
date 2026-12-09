# Workflow orchestrators and job schedulers

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md)</sub>

**The default:** Apache Airflow (also Prefect, Temporal).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**Windmill**](windmill-labs-windmill.md) | Rust workflow engine and script platform; vendor run shows 8.3 s vs Airflow's 54.7 s on 10 heavy tasks and 4.4 s vs 116 s on 40 light ones, but Temporal and Hatchet edge it. | C | 🟡 Holds up in part |
