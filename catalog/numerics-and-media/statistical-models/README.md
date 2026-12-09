# Statistical models (mixed-effects and regression)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md)</sub>

**The default:** R lme4/stats or Python statsmodels.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**infomeasure-rs (information-theoretic measures and estimators)**](codeberg-org-cbueth-infomeasure-rs.md) | Rust port of the infomeasure entropy/MI/transfer-entropy estimators; single-threaded it averages 9.3x faster than the Python reference and 3.7-34.5x faster than JIDT per measure. | C | ✅ Holds up |
| [**lme-rs (mixed-effects models in Rust, against R lme4 and Julia MixedModels.jl)**](x4g4p3x-lme-rs.md) | Rust mixed-effects models with lme4-style formulas; beats lme4 on small textbook fits but trails Julia's MixedModels.jl on larger crossed and nested designs. | C | 🟡 Holds up in part |
| [**Farseer (Prophet-style forecasting with a Rust core, against Prophet)**](ryanbieber-farseer.md) | Prophet look-alike with a Rust core that runs Prophet's own Stan model through the same CmdStan L-BFGS; its 5-10x speedup has no benchmark behind it. | D | ❌ Doesn't hold up |
