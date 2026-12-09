# FFT and signal processing

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md)</sub>

**The default:** RustFFT for pure Rust, or FFTW3 through the fftw crate bindings.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**cqt-rs (constant-Q transform)**](f0rty-tw0-cqt-rs.md) | Multi-rate constant-Q transform: 1.7 ms vs librosa's 18.0 ms on a 30 s signal on one core, and ahead of essentia and other Rust CQT crates. | A | ✅ Holds up |
| [**lowpass-filter (first-order low-pass filter)**](phip1611-lowpass-filter.md) | no_std first-order low-pass filter; 1.3-1.5x biquad's throughput per sample and 1.4-6.2x on slices (up to 9x with SIMD) in its own benchmarks. | A | ✅ Holds up |
| [**fast-hrv (Rust ECG heart-rate-variability pipeline with a Python binding, against NeuroKit2)**](omrylcn-fast-hrv.md) | Rust HRV pipeline matching NeuroKit2's results; its 42-182x headline rests on NeuroKit2 computing extra entropy and fractal metrics, while like-for-like steps run 1-12x faster. | A | 🟡 Holds up in part |
| [**idsp (fixed- and floating-point IIR biquads and DSP for microcontrollers)**](quartiq-idsp.md) | no_std DSP crate with fixed-point biquads at ~9-11 cycles/sample on Cortex-M7; its own benchmark shows f32 ties or trails the biquad crate. | A | 🟡 Holds up in part |
| [**RustFFT**](ejmahler-rustfft.md) | Pure-Rust FFT of any length; beat a non-SIMD FFTW build on Apple Silicon at large sizes, but there is no published comparison with a SIMD FFTW. | B | 🟡 Holds up in part |
| [**RustFFT.jl (RustFFT for Julia)**](taaitaaiger-rustfft-jl.md) | RustFFT behind Julia's AbstractFFTs API; ~2x FFTW only for small power-of-two sizes against an unplanned FFTW, and roughly a tie at 65536 points. | B | 🟡 Holds up in part |
| [**Fluxion (differentiable audio DSP runtime: IIR/FIR filters)**](matteospanio-fluxion.md) | Rust audio DSP runtime for differentiable IIR/FIR filters; 9-41x torchaudio and 1.1-1.7x torchfx on multi-threaded CPU filtering, but slower to train on CPU and only ties SoX on files. | C | 🟡 Holds up in part |
| [**microfft (no_std FFT for microcontrollers)**](gitlab-com-teskje-microfft-rs.md) | Allocation-free, table-driven radix-2 FFT for microcontrollers; fewer cycles than the Fourier crate on a Cortex-M4, by 8.5x at 4 points and 1.08x at 512. | C | 🟡 Holds up in part |
| [**PhastFT**](smu160-phastft.md) | In-place, low-memory power-of-two FFT in safe Rust; up to 1.9x faster than RustFFT on large transforms only when given multiple threads. | C | 🟡 Holds up in part |
| [**ferrum-gpu (pure-Rust CUDA FFT kernels with Python bindings)**](alejandro-soto-franco-ferrum-gpu.md) | Pure-Rust GPU FFT kernels written without CUDA C; correct against numpy.fft, but 1.3x to 3.7x slower than cuFFT in its own benchmark. | A | ❌ Doesn't hold up |
| [**yfft (small power-of-two FFT kernels, nightly x86 intrinsics)**](yvt-yfft-rs.md) | 2017 FFT library that beat RustFFT 3 by about 2-3x in a 2020 chart, a lead current AVX-enabled RustFFT has erased; unmaintained and nightly-only. | D | ❌ Doesn't hold up |
