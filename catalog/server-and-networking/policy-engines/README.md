# Authorization policy engines

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md)</sub>

**The default:** Open Policy Agent (OPA, Go) for Rego; the Cedar Rust engine for Cedar policies.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**datalogic-rs (JSONLogic rule engine)**](goplasmatic-datalogic-rs.md) | A JSONLogic engine that compiles rules to opcodes and runs them in an arena; 28x faster than jsonlogic-rs and 84x faster than json-logic-js in its benchmark. | A | ✅ Holds up |
| [**Cedar (authorization policy language and Rust evaluation engine)**](cedar-policy-cedar.md) | Rust authorization engine for the Cedar policy language; 29-35x faster median decisions than OpenFGA and 43-81x faster than OPA's Rego in its 2024 paper, with flat scaling. | C | ✅ Holds up |
| [**Regorus (Rego policy engine)**](microsoft-regorus.md) | Microsoft's embeddable Rego interpreter; about 10x faster than the OPA CLI on a one-shot policy evaluation, and 1.35x-2.15x Cedar on Cedar's own benchmarks via its bytecode VM. | C | 🟡 Holds up in part |
