# Authorization policy engines

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md)</sub>

**The default:** Open Policy Agent (OPA, Go) for Rego; the Cedar Rust engine for Cedar policies.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**Regorus (Rego policy engine)**](microsoft-regorus.md) | Microsoft's embeddable Rego interpreter; about 10x faster than the OPA CLI on a one-shot policy evaluation, and 1.35x-2.15x Cedar on Cedar's own benchmarks via its bytecode VM. | C | 🟡 Holds up in part |
