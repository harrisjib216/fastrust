# Model training (gradient boosting and AutoML)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md)</sub>

**The default:** LightGBM or XGBoost tuned with Optuna; AutoGluon for AutoML.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**Perpetual (PerpetualBooster, tuning-free gradient boosting)**](perpetual-ml-perpetual.md) | Gradient boosting that needs no hyperparameter search; one fit matched a 100-trial Optuna-tuned LightGBM 72x-405x faster in wall time, by skipping the search. | C | 🟡 Holds up in part |
