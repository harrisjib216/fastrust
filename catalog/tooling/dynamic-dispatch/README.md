# Dynamic dispatch

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md)</sub>

**The default:** Box<dyn Trait> / &dyn Trait trait objects.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**Zero_V (static collections of trait implementors)**](fergaljoconnor-zero-v.md) | Macro-generated nested-tuple collections that iterate trait outputs without vtables; about 4x faster than Box<dyn Trait> on a one-operation microbenchmark. | D | ✅ Holds up |
| [**enum_dispatch (trait objects to enums)**](gitlab-com-antonok-enum-dispatch.md) | Proc macro that turns a trait object into an enum of its implementors; 12x faster than Box<dyn> in its README, but only on methods that return a constant. | C | 🟡 Holds up in part |
