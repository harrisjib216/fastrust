# Statistical models (mixed-effects and regression)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md)</sub>

**The default:** R lme4/stats or Python statsmodels.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**fixreg / fereg (high-dimensional fixed-effects regression for R, Python and Stata on one Rust core)**](leoliu0-fereg.md) | A Rust fixed-effects regression engine with fixest-compatible R syntax that ran 5x faster than fixest on plain OLS and 16-100x faster on Poisson and hard fixed-effect graphs at 10M rows. | A | ✅ Holds up |
| [**bsts-causalimpact (CausalImpact for Python with a Rust Gibbs sampler)**](yuminosukesato-bsts-causalimpact.md) | A Python CausalImpact whose Rust Gibbs sampler runs the R bsts model 11-31x faster than R's CausalImpact. | C | ✅ Holds up |
| [**changeforest (random-forest multiple change point detection)**](mlondschien-changeforest.md) | Rust random-forest change point detector for Python and R; 2.6 s where R's ecp takes 5356 s on a 13,611-observation data set, and the most accurate method in its study. | C | ✅ Holds up |
| [**dml-rs (double/debiased machine learning in Rust, for Python and R)**](asadgudzevic94-dml-rs.md) | A Rust reimplementation of DoubleML that returns the same estimates 1.7-11x faster, and runs 15-93x faster than causal-inference R packages written in plain R. | C | ✅ Holds up |
| [**infomeasure-rs (information-theoretic measures and estimators)**](codeberg-org-cbueth-infomeasure-rs.md) | Rust port of the infomeasure entropy/MI/transfer-entropy estimators; single-threaded it averages 9.3x faster than the Python reference and 3.7-34.5x faster than JIDT per measure. | C | ✅ Holds up |
| [**PALB (exact least-absolute-deviations line fitting, Rust with Python API)**](sv-97-piecewise-affine-lower-bounding.md) | Exact L1 line fitting in Rust: half the real-data problems within 1.8x of the best time, where CPLEX needs 15.89x and R's L1pack 66.35x, with identical objectives. | C | ✅ Holds up |
| [**pelt (Pruned Exact Linear Time changepoint detection, Rust with Python bindings)**](cemsbv-pelt.md) | Rust PELT changepoint detector, callable from Python, that runs 240-4174x faster than ruptures on the author's synthetic signals. | C | ✅ Holds up |
| [**polars-ols (least-squares regression as a Polars plugin, in Rust)**](azmyrajab-polars-ols.md) | Polars expressions for OLS, ridge, WLS, elastic net, rolling and recursive least squares, several times faster than the NumPy, scikit-learn and statsmodels round trip on small and wide problems. | C | ✅ Holds up |
| [**topica (topic models in Rust for Python: STM, LDA, keyATM and more)**](nealcaren-topica.md) | Rust topic-model library for Python that fits STM 1.8x (1 core) to 5x (8 cores) faster than R stm to convergence, and matches MALLET on LDA. | C | ✅ Holds up |
| [**rscopulas (Rust copula and vine-copula library with Python bindings)**](alexwox-rscopulas.md) | A Rust copula library for Python that is 20-500x faster than R's VineCopula but only about 1.1-1.4x faster than pyvinecopulib at fitting vines. | A | 🟡 Holds up in part |
| [**lme-rs (mixed-effects models in Rust, against R lme4 and Julia MixedModels.jl)**](x4g4p3x-lme-rs.md) | Rust mixed-effects models with lme4-style formulas; beats lme4 on small textbook fits but trails Julia's MixedModels.jl on larger crossed and nested designs. | C | 🟡 Holds up in part |
| [**smoothbp (R package with a Rust MCMC sampler for smoothed piecewise regression)**](abindoff-smoothbp.md) | R package with a Rust Metropolis-within-Gibbs/HMC sampler for smoothed change-point models; 28 s vs brms's 90 s on one fit, but that includes Stan compilation and per-parameter efficiency is mixed. | C | 🟡 Holds up in part |
| [**Vectrix (time-series forecasting library with a built-in Rust engine)**](eddmpython-vectrix.md) | A forecasting library whose Rust extension speeds up its own Python models 5-10x end to end; it has no speed comparison against statsforecast or statsmodels. | D | 🟡 Holds up in part |
| [**Farseer (Prophet-style forecasting with a Rust core, against Prophet)**](ryanbieber-farseer.md) | Prophet look-alike with a Rust core that runs Prophet's own Stan model through the same CmdStan L-BFGS; its 5-10x speedup has no benchmark behind it. | D | ❌ Doesn't hold up |
