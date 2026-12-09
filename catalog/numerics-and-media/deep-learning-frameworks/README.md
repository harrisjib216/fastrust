# Deep learning frameworks

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md)</sub>

**The default:** PyTorch in eager mode driven from Python.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**floDl (Rust deep learning framework on libtorch)**](flodl-labs-flodl.md) | Rust deep learning framework on libtorch; training epochs ran up to 31% faster than eager PyTorch on dispatch-bound models and tied on compute-bound ones. | A | ✅ Holds up |
| [**Ferrotensor (LoRA fine-tuning and training on any GPU through wgpu)**](puranikyashaswin-ferrotensor.md) | A Rust LoRA fine-tuning and training stack on wgpu that runs steps about 1.1x to 1.9x faster than eager PyTorch + PEFT on an A10G, but still loses to compiled PyTorch. | A | 🟡 Holds up in part |
| [**Bagua-Net (Rust NCCL network plugin from Bagua)**](baguasys-bagua-bagua-net.md) | Rust replacement for NCCL's TCP transport that balances traffic across sockets; its authors measured VGG16 training on 32 V100s over Ethernet at 4046.6 vs 2744.9 images/s. | C | 🟡 Holds up in part |
| [**burn-flex (Burn's CPU backend)**](tracel-ai-burn-burn-flex.md) | Burn's from-scratch CPU backend that replaced burn-ndarray; 2-4x faster on convolutions and large matmul in the team's own run, level on f32 elementwise ops. | C | 🟡 Holds up in part |
| [**data-core (Rust/Arrow data loader for LeRobot imitation learning)**](pair-data-platform-data-core-rs.md) | Rust/Arrow data loader for LeRobot datasets; 3.94x torchcodec in isolation, but its own paper shows no measurable change in end-to-end training time. | C | 🟡 Holds up in part |
| [**nabla (GPU tensor and training library, against PyTorch)**](fumishiki-nabla.md) | Rust GPU tensor library whose 8-12x over PyTorch is Python dispatch overhead on a toy MLP; PyTorch with CUDA Graphs ties it at batch 1. | C | 🟡 Holds up in part |
| [**RLX (Rust tensor compiler and runtime)**](mit-rlx-rlx.md) | Rust ML compiler and runtime with one IR for many backends; on one small encoder on an M4 Pro its Metal path beats eager PyTorch-MPS (16.6 ms vs 26.7 ms at batch 32). | C | 🟡 Holds up in part |
| [**micrograd-rust (Rust port of Karpathy's micrograd scalar autograd engine, with Python bindings)**](kiaghods-micrograd-rust.md) | Educational Rust port of micrograd whose 13-75x speedup is the native Rust binary over pure-Python micrograd; PyTorch, the actual default, is faster than it on all but the smallest network. | C | ❌ Doesn't hold up |
