# Automatic differentiation

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md)</sub>

**The default:** num-dual (forward-mode dual numbers).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**echidna (automatic differentiation: forward, reverse, bytecode tape, Taylor)**](entrolution-echidna.md) | Rust AD library with an Adept-style reverse tape; about 1.8x faster than ad_trait's reverse mode on Rosenbrock gradients, and 13x faster than forward-mode num-dual at 100 inputs. | C | 🟡 Holds up in part |
