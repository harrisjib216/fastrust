# Physics engines

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md)</sub>

**The default:** Rapier (rapier2d/rapier3d, or bevy_rapier in Bevy); nphysics before 2020.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**box2d-rust (pure-Rust port of Box2D v3)**](larsbrubaker-box2d-rust.md) | Pure-Rust, bit-exact port of Box2D v3; about 1.25x slower than the C library single-threaded (1.13-1.47x per scene), and it has no multithreading. | A | 🟡 Holds up in part |
| [**Rapier (2D and 3D rigid-body physics)**](dimforge-rapier.md) | Dimforge's pure-Rust 2D/3D physics engine; 5-8x faster than nphysics in 2020, but trails Box2D v3 on most 2D scenes and Box3D on some 3D ones. | C | 🟡 Holds up in part |
