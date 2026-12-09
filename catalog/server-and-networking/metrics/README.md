# Metrics

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md)</sub>

**The default:** The prometheus crate (tikv's rust-prometheus), or metrics with metrics-exporter-prometheus.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**fastmetrics (OpenMetrics/Prometheus client)**](koushiro-fastmetrics.md) | OpenMetrics/Prometheus client that encodes scrapes 3.3x faster than the prometheus crate and 1.8x faster than prometheus-client in its own benchmark; updates tie. | A | ✅ Holds up |
| [**opentelemetry-prometheus-text-exporter**](sandhose-opentelemetry-prometheus-text-exporter.md) | OpenTelemetry metrics exporter that writes Prometheus text directly; 2.5x faster than opentelemetry-prometheus on 500 counter series in its one published run. | C | ✅ Holds up |
| [**measured (typed Prometheus metrics)**](conradludgate-measured.md) | Typed Prometheus metrics with integer-encoded labels; labelled updates 2-3x faster than prometheus and prometheus-client single-threaded, up to 31x under contention. | A | 🟡 Holds up in part |
