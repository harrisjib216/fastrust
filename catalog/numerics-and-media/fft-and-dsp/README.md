# FFT and signal processing

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md)</sub>

**The default:** RustFFT for pure Rust, or FFTW3 through the fftw crate bindings.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**RustFFT**](ejmahler-rustfft.md) | Pure-Rust FFT of any length; beat a non-SIMD FFTW build on Apple Silicon at large sizes, but there is no published comparison with a SIMD FFTW. | B | 🟡 Holds up in part |
| [**microfft (no_std FFT for microcontrollers)**](gitlab-com-teskje-microfft-rs.md) | Allocation-free, table-driven radix-2 FFT for microcontrollers; fewer cycles than the Fourier crate on a Cortex-M4, by 8.5x at 4 points and 1.08x at 512. | C | 🟡 Holds up in part |
| [**PhastFT**](smu160-phastft.md) | In-place, low-memory power-of-two FFT in safe Rust; up to 1.9x faster than RustFFT on large transforms only when given multiple threads. | C | 🟡 Holds up in part |
