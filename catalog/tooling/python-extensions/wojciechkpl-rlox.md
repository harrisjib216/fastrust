# rlox (Rust data plane for reinforcement learning in Python)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust (PyO3) with a Python training API` · `MIT OR Apache-2.0` · 🟢 active

> A Rust-backed RL library whose 135x GAE and 3-10x buffer headlines shrink to 0.7-4x faster whole-training throughput than Stable-Baselines3.

| | |
|---|---|
| **Beats** | Stable-Baselines3 2.7.1 (and NumPy loops / TorchRL 0.11.1 for individual operations) |
| **Claimed result** | Data plane (Apple M3 Pro): GAE (32K steps) 69 µs vs 9,376 µs NumPy loop (135x); replay buffer push 3.2 ms vs 14.7 ms SB3 (4.6x); sample 2.0 µs vs 19.3 µs (9.7x); end-to-end rollout 669 ms vs 2,057 ms (3.1x). Training throughput vs SB3: PPO CartPole 1,691 vs 687 SPS (2.46x), A2C CartPole 4.15x, PPO Walker2d 1.22x, SAC HalfCheetah 42 vs 63 SPS (0.68x), DQN CartPole 462 vs 642 (0.72x) |
| **Workload** | GAE over 32K steps, replay-buffer push/sample, 256x2048-transition rollouts, and full PPO/SAC/TD3/DQN/A2C training runs on Gymnasium/MuJoCo tasks with rl-zoo3 hyperparameters |
| **Metric** | time per operation; environment steps per second during training |
| **Hardware** | Apple M3 Pro (12-core), CPU only; convergence runs on a GCP e2-standard-8 |
| **OS** | macOS; Linux for convergence runs |
| **Toolchain** | Rust 1.97.1 (rust-toolchain.toml); stable-baselines3 2.7.1, torchrl 0.11.1 |
| **Measured** | 2026-04-08 |
| **Last commit** | 2026-07-28 |
| **Platforms** | CPython 3.10+ wheels |
| **Install** | pip install rlox |
| **Links** | [repository](https://github.com/wojciechkpl/rlox) · [documentation](https://pypi.org/project/rlox/) · [benchmark](https://github.com/wojciechkpl/rlox/blob/21e2f7fd6f04a219a14c3fbb9ec188280825e870/README.md) |

## Verdict

The 135x GAE, 4.6-9.7x replay buffer and 3.1x rollout figures are measured on isolated data-plane operations; the project's own end-to-end training comparison against SB3 shows 0.68x-4.15x steps per second, with SAC on HalfCheetah and DQN slower than SB3, and the docs note that environment stepping dilutes the GAE gain.

**Why tier A:** First-party, but the benchmark harness, raw data and methodology are published, the CPU (Apple M3 Pro, 12-core), SB3 and TorchRL versions, date and a pinned Rust toolchain (1.97.1) are stated, and the slower end-to-end cells are published too.

## Use it when

- On-policy training (PPO, A2C) on cheap environments, where data-plane overhead is a large share of each step
- Many parallel environments (the docs put the crossover at about 16)

## Skip it when

- Off-policy training such as SAC or DQN, where SB3 was as fast or faster in the project's own table
- Few environments, where the docs say Rayon overhead makes it slower than sequential Python
- LLM fine-tuning, where the docs say advantage computation is under 0.01% of wall-clock

## How it is fast

Advantage estimation, replay buffers and vectorized environment stepping run in Rust (with Rayon across environments) instead of Python loops over NumPy arrays; network forward and backward passes still run in PyTorch, which bounds the end-to-end gain.

## What it costs

- A new framework rather than an SB3 drop-in
- Rust-native environments are needed for the env-stepping gains; Gymnasium environments go through Python

## Problems with the evidence

- Headline ratios are microbenchmarks against Python loops; end-to-end SPS ratios are far smaller
- Convergence parity was measured with 5 seeds on 10 cells; wide confidence intervals on several cells

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> Measured 2026-04-08 on Apple M3 Pro (ARM, 12-core), CPU only, against stable-baselines3 2.7.1 and torchrl 0.11.1. All results statistically significant (bootstrap 95% CI lower bound > 1.0).
>
> — [github.com/wojciechkpl/rlox/blob/21e2f7fd6f04a219a14c3fbb9ec1882808…](https://github.com/wojciechkpl/rlox/blob/21e2f7fd6f04a219a14c3fbb9ec188280825e870/README.md)

> | Operation | rlox | Baseline | Speedup | |-----------|------|-----------|---------| | GAE (32K steps) | 69 µs | 9,376 µs (NumPy loop) | **135x** | | Replay buffer push (10K, obs_dim=4) | 3.2 ms | 14.7 ms (SB3) | **4.6x** | | Replay buffer sample (batch=32) | 2.0 µs | 19.3 µs (SB3) | **9.7x** | | E2E rollout (256×2048 trans) | 669 ms | 2,057 ms (SB3) | **3.1x** |
>
> — [github.com/wojciechkpl/rlox/blob/21e2f7fd6f04a219a14c3fbb9ec1882808…](https://github.com/wojciechkpl/rlox/blob/21e2f7fd6f04a219a14c3fbb9ec188280825e870/README.md)

> | Algorithm | Environment | rlox SPS | SB3 SPS | Speedup | |-----------|-------------|----------|---------|---------| | PPO | CartPole-v1 | 1,691 | 687 | **2.46x** | | PPO | Acrobot-v1 | 2,520 | 1,306 | **1.93x** | | PPO | HalfCheetah-v4 | 800 | 437 | **1.83x** | | PPO | Hopper-v4 | 1,237 | 770 | **1.61x** | | PPO | Walker2d-v4 | 931 | 762 | **1.22x** | | SAC | Pendulum-v1 | 46 | 42 | **1.11x** | …
>
> — [github.com/wojciechkpl/rlox/blob/21e2f7fd6f04a219a14c3fbb9ec1882808…](https://github.com/wojciechkpl/rlox/blob/21e2f7fd6f04a219a14c3fbb9ec188280825e870/docs/benchmark/convergence-results.md)

> - **Hardware:** e2-standard-8 (8 vCPU, 32GB RAM), CPU-only
>
> — [github.com/wojciechkpl/rlox/blob/21e2f7fd6f04a219a14c3fbb9ec1882808…](https://github.com/wojciechkpl/rlox/blob/21e2f7fd6f04a219a14c3fbb9ec188280825e870/docs/benchmark/convergence-results.md)

> 3. **End-to-end advantage compounds**: Individual speedups (env stepping: ~7x, buffer: ~4.6x, GAE: ~135x) compound to 3.1x vs SB3 at the largest configuration. The GAE advantage is diluted because env stepping dominates wall clock time.
>
> — [github.com/wojciechkpl/rlox/blob/21e2f7fd6f04a219a14c3fbb9ec1882808…](https://github.com/wojciechkpl/rlox/blob/21e2f7fd6f04a219a14c3fbb9ec188280825e870/docs/benchmark/README.md)

> 4. **Env stepping scales with parallelism**: rlox reaches **2.7M steps/s** at 512 envs (8.2x vs Gymnasium). At low env counts (4), Rayon thread pool overhead makes rlox slower than sequential Python. The crossover is at ~16 envs.
>
> — [github.com/wojciechkpl/rlox/blob/21e2f7fd6f04a219a14c3fbb9ec1882808…](https://github.com/wojciechkpl/rlox/blob/21e2f7fd6f04a219a14c3fbb9ec188280825e870/docs/benchmark/README.md)

> channel = "1.97.1"
>
> — [github.com/wojciechkpl/rlox/blob/21e2f7fd6f04a219a14c3fbb9ec1882808…](https://github.com/wojciechkpl/rlox/blob/21e2f7fd6f04a219a14c3fbb9ec188280825e870/rust-toolchain.toml)

</details>
