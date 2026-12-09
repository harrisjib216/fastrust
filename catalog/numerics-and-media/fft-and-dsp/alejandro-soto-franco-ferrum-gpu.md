# ferrum-gpu (pure-Rust CUDA FFT kernels with Python bindings)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [FFT and signal processing](README.md)</sub>

**Tier A** (reproducible public benchmark) · ❌ Doesn't hold up · Open source · `Rust (cuda-oxide kernels, cudarc host) with PyO3 bindings` · `Apache-2.0` · 🟢 active

> Pure-Rust GPU FFT kernels written without CUDA C; correct against numpy.fft, but 1.3x to 3.7x slower than cuFFT in its own benchmark.

| | |
|---|---|
| **Beats** | NVIDIA cuFFT (batched 1D forward C2C FFT on the same GPU) |
| **Claimed result** | Slower than cuFFT: ratio (ferrum / cufft) 1.32 at N=256, 2.13 at N=1024, 3.69 at N=4096 (0.035 vs 0.026, 0.102 vs 0.047, 0.509 vs 0.137 us per FFT); specialised kernels 2–5× faster than its own radix-2 fallback |
| **Workload** | Batched 1D forward complex-to-complex FFT, N in {256, 1024, 4096}, batch = 256 |
| **Metric** | median CUDA-event kernel time per FFT over 100 alternating trials after 10 warm-up trials |
| **Hardware** | NVIDIA RTX 5060 Laptop GPU (sm_120, Blackwell), graphics clock locked to 1500 MHz |
| **Toolchain** | Rust 1.99.1 with cuda-oxide (Rust to PTX), CUDA Toolkit 13.1, driver 580.159.03 |
| **Measured** | 2026-05-29 |
| **Last commit** | 2026-11-17 |
| **Platforms** | Linux with an NVIDIA GPU; Python 3.10+ |
| **Install** | pip install ferrum-gpu |
| **Links** | [repository](https://github.com/alejandro-soto-franco/ferrum-gpu) · [documentation](https://pypi.org/project/ferrum-gpu/) · [benchmark](https://github.com/alejandro-soto-franco/ferrum-gpu/blob/28bd3dd99c4b856bc315738dfb4e90e7ce2e7fbb/README.md#performance) |

## Verdict

By the project's own numbers it is slower than the default. In batched 1D C2C FFTs on an RTX 5060 Laptop GPU with a locked clock, ferrum takes 0.035 / 0.102 / 0.509 us per FFT vs cuFFT 0.026 / 0.047 / 0.137 us at N = 256 / 1024 / 4096, ratios 1.32, 2.13 and 3.69 (lower is better). The '2–5× faster' in the README compares its specialised kernels with its own generic radix-2 fallback, not with cuFFT. Its 0.9× perf-gate target is met at no size, as the README says. The method is sound: alternating launches, CUDA-event timing, and cuFFT plan setup kept out of the loop.

**Why tier A:** Runnable public harness (make perf-gate), pinned Rust 1.99.1 toolchain, CUDA 13.1, driver version, named GPU with a locked graphics clock, medians of 100 trials. The numbers themselves appear only in the README.

## Use it when

- You want GPU FFT kernels written entirely in Rust and accept being slower than cuFFT

## Skip it when

- You want the fastest GPU FFT: use cuFFT (or CuPy / torch.fft, which call it)
- You need non-power-of-two sizes

## How it is fast

Specialised radix-4 and radix-8 Stockham kernels compiled from Rust to PTX via cuda-oxide.

## What it costs

- No CUDA C dependency, at a 1.3x to 3.7x kernel-time cost versus cuFFT

## Problems with the evidence

- Power-of-two C2C sizes only
- Times are per FFT within a batch of 256 on a laptop GPU

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> | 256  | radix-4 | 0.035           | 0.026          | 1.32                   | | 1024 | radix-4 | 0.102           | 0.047          | 2.13                   | | 4096 | radix-8 | 0.509           | 0.137          | 3.69                   |
>
> — [github.com/alejandro-soto-franco/ferrum-gpu/blob/28bd3dd99c4b856bc3…](https://github.com/alejandro-soto-franco/ferrum-gpu/blob/28bd3dd99c4b856bc315738dfb4e90e7ce2e7fbb/README.md)

> `ratio = ferrum_event_us / cufft_event_us`; 1.0 is parity, lower is better.
>
> — [github.com/alejandro-soto-franco/ferrum-gpu/blob/28bd3dd99c4b856bc3…](https://github.com/alejandro-soto-franco/ferrum-gpu/blob/28bd3dd99c4b856bc315738dfb4e90e7ce2e7fbb/README.md)

> The specialised radix-4 (256, 1024) and radix-8 (4096) Stockham kernels are 2–5× faster than the generic radix-2 fallback; against cuFFT they range from within 1.3× at N=256 to 3.7× at N=4096.
>
> — [github.com/alejandro-soto-franco/ferrum-gpu/blob/28bd3dd99c4b856bc3…](https://github.com/alejandro-soto-franco/ferrum-gpu/blob/28bd3dd99c4b856bc315738dfb4e90e7ce2e7fbb/README.md)

> Hardware: RTX 5060 Laptop (sm_120, Blackwell), graphics clock locked to 1500 MHz. Driver: 580.159.03. CUDA Toolkit: 13.1. Date: 2026-05-29.
>
> — [github.com/alejandro-soto-franco/ferrum-gpu/blob/28bd3dd99c4b856bc3…](https://github.com/alejandro-soto-franco/ferrum-gpu/blob/28bd3dd99c4b856bc315738dfb4e90e7ce2e7fbb/README.md)

> `make perf-gate` reports a 0.9× target (10 % faster than cuFFT). No size meets it yet.
>
> — [github.com/alejandro-soto-franco/ferrum-gpu/blob/28bd3dd99c4b856bc3…](https://github.com/alejandro-soto-franco/ferrum-gpu/blob/28bd3dd99c4b856bc315738dfb4e90e7ce2e7fbb/README.md)

> batched 1D forward C2C FFTs at N in {256, 1024, 4096}, batch = 256, with the GPU graphics clock locked. Numbers below are medians over 100 trials with a 10-trial warmup, alternating ferrum and cuFFT launches per trial so DVFS affects both backends symmetrically.
>
> — [github.com/alejandro-soto-franco/ferrum-gpu/blob/28bd3dd99c4b856bc3…](https://github.com/alejandro-soto-franco/ferrum-gpu/blob/28bd3dd99c4b856bc315738dfb4e90e7ce2e7fbb/README.md)

> channel = "1.99.1"
>
> — [github.com/alejandro-soto-franco/ferrum-gpu/blob/28bd3dd99c4b856bc3…](https://github.com/alejandro-soto-franco/ferrum-gpu/blob/28bd3dd99c4b856bc315738dfb4e90e7ce2e7fbb/rust-toolchain.toml)

</details>
