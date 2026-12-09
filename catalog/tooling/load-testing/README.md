# HTTP load testing

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md)</sub>

**The default:** wrk, k6 or Locust.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**oha (HTTP load generator)**](hatoo-oha.md) | Rust replacement for hey with a live TUI; independently measured at 1.6x hey's request rate on a tiny page but about 80% of wrk's. | B | 🟡 Holds up in part |
| [**Goose (load testing framework)**](tag1consulting-goose.md) | Locust-style load testing framework in Rust; in Tag1's own two-core test it sent 21,400 req/s against Locust's 8,400 and k6's 15,800. | C | 🟡 Holds up in part |
| [**Drill (YAML-driven HTTP load tester)**](fcsonline-drill.md) | Rust HTTP load tester with Ansible-style YAML plans; the one independent benchmark (2020) measured 176 req/s against wrk's 50,000+. | B | ❌ Doesn't hold up |
