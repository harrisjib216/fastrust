# Deep learning frameworks

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md)</sub>

**The default:** PyTorch in eager mode driven from Python.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**floDl (Rust deep learning framework on libtorch)**](flodl-labs-flodl.md) | Rust deep learning framework on libtorch; training epochs ran up to 31% faster than eager PyTorch on dispatch-bound models and tied on compute-bound ones. | A | ✅ Holds up |
| [**burn-flex (Burn's CPU backend)**](tracel-ai-burn-burn-flex.md) | Burn's from-scratch CPU backend that replaced burn-ndarray; 2-4x faster on convolutions and large matmul in the team's own run, level on f32 elementwise ops. | C | 🟡 Holds up in part |
