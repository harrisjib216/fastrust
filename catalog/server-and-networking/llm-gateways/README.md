# LLM gateways and routers

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md)</sub>

**The default:** LiteLLM proxy (Python).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**litellm-rs**](majiayu000-litellm-rs.md) | Independent Rust reimplementation of the LiteLLM gateway that served 16-21x the LiteLLM proxy's requests per second in a carefully recorded same-host run. | A | ✅ Holds up |
| [**agentgateway (LLM proxy mode)**](agentgateway-agentgateway.md) | Linux Foundation Rust proxy for LLM, MCP and agent traffic whose maintainers measured 54-70x lower latency than the LiteLLM proxy at the same 3,000 QPS against a mock. | C | ✅ Holds up |
| [**TensorZero Gateway**](tensorzero-tensorzero.md) | Rust LLM gateway that measured far lower latency than the LiteLLM proxy, though by less than its docs claim, and whose repository was archived in June 2026. | A | 🟡 Holds up in part |
| [**Doubleword Control Layer (dwctl)**](doublewordai-control-layer-public.md) | Rust AI gateway with auth and user management that added far less latency than LiteLLM in its maker's 2025 tests, with headline 450x and 15.3x figures each taken from a different best case. | C | 🟡 Holds up in part |
| [**Fast LiteLLM (Rust acceleration for LiteLLM)**](neul-labs-fast-litellm.md) | PyO3 extension that monkey-patches parts of LiteLLM; its own report shows a 1.22x average and slower token counting and routing. | C | 🟡 Holds up in part |
| [**LiteLLM Rust gateway (LITELLM_RUST_FIRST)**](berriai-litellm-rust-gateway.md) | LiteLLM's Rust front end for its Python proxy: far lower overhead in vendor runs, but the big ratios came from a toy forwarder and a branch, and the shipped path covers only /v1/messages. | C | 🟡 Holds up in part |
| [**Bhumi (Python LLM API client with a Rust core)**](justrach-bhumi.md) | Python LLM client with a Rust networking core; its speed claims rest on a few hosted-API calls, and its own analysis finds async calls 2.3x slower than the openai library. | D | ❌ Doesn't hold up |
| [**Helicone AI Gateway**](helicone-ai-gateway.md) | Helicone's Rust LLM gateway, whose README comparison against a "Typical Setup" has no named or measured baseline behind it. | D | ❌ Doesn't hold up |
