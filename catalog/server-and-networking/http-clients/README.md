# HTTP clients

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md)</sub>

**The default:** reqwest.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**hyper-util (hyper's own client, used directly instead of reqwest)**](hyperium-hyper-util.md) | hyper's connection-pooling client without reqwest's layers: 1.4-1.6x the throughput at thousands of concurrent h2c requests on one core, but level with reqwest on sequential requests. | B | 🟡 Holds up in part |
| [**ureq (blocking HTTP client)**](algesten-ureq.md) | Blocking HTTP client with a small dependency tree; no measured speed advantage over reqwest for sequential requests. | B | ❌ Doesn't hold up |
