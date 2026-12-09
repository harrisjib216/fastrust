# RustFFT.jl (RustFFT for Julia)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [FFT and signal processing](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Julia wrapper (jlrs) over the Rust rustfft crate, shipped as rustfft_jll` · `MIT` · 🟢 active

> RustFFT behind Julia's AbstractFFTs API; ~2x FFTW only for small power-of-two sizes against an unplanned FFTW, and roughly a tie at 65536 points.

| | |
|---|---|
| **Beats** | FFTW.jl, Julia's default FFT package (the FFTW C library), single-threaded |
| **Claimed result** | Author: 'approximately twice as fast as FFTW.jl for powers-of-two sizes' (sizes 2 to 4096, FFTW default plan). Independent, x86_64 with FFTW.PATIENT: 2^16 median 569.428 μs vs FFTW 573.886 μs; 2^16+7: 3.263 ms vs 3.699 ms; next 7-smooth size above 2^16: 650.530 μs vs 730.624 μs. Apple M1: 385.834 μs vs FFTW 316.834 μs at 2^16; 890.855 μs vs 468.583 μs at the 7-smooth size |
| **Workload** | In-place forward complex FFT of a ComplexF64 vector: the author swept lengths 2-128 and 256-4096 with @btime on ones() data; the independent run timed random vectors of length 2^16, 2^16+7 and the next 7-smooth size above 2^16 with BenchmarkTools (evals=1) |
| **Metric** | median time per transform |
| **Hardware** | Author: Intel Core i7-12700H, 32 GB; independent: Intel Core i7-4870HQ (x86_64 Linux) and Apple M1 (macOS) |
| **OS** | Ubuntu 22.04.2 (author); Linux x86_64 and macOS arm64 (independent) |
| **Toolchain** | Author: Julia 1.9.2, FFTW.jl 1.7.1, RustFFT.jl 0.2.0; independent: Julia 1.9.0 with RustFFT.jl's first release, single thread |
| **Measured** | 2023-08 |
| **Last commit** | 2026-09-15 |
| **Platforms** | Platforms with a rustfft_jll binary; Julia 1.10+ for the current release |
| **Install** | pkg> add RustFFT |
| **Links** | [repository](https://github.com/Taaitaaiger/RustFFT.jl) · [documentation](https://taaitaaiger.github.io/RustFFT.jl/dev/) · [benchmark](https://discourse.julialang.org/t/ann-rustfft-jl-compute-forward-and-inverse-ffts-with-rustfft/99574) |

## Verdict

The announcement's 'approximately twice as fast as FFTW.jl for powers-of-two sizes' comes from small transforms (up to 4096 points) with FFTW planned in its default ESTIMATE mode, and the author's own ratio chart shows FFTW ahead at many lengths below about 20. An independent run in the release thread with FFTW planned PATIENT on x86_64 found a tie at 2^16 (569.428 μs vs 573.886 μs median) and RustFFT about 1.1x faster at 2^16+7 and at a 7-smooth length (derived from page data); on Apple M1, where Julia's FFTW lacked planner support, FFTW won by about 1.2-1.9x. Real gains for odd sizes, not a general 2x.

**Why tier B:** The decisive numbers are an independent forum benchmark with the code, Julia version, CPU and FFTW flags shown; the author's README chart states the machine and package versions but publishes no numbers, and the independent run used the first release (before the 0.2 overhead fixes).

## Use it when

- You run many small or odd-length 1-D complex FFTs and want a non-GPL alternative to FFTW
- Your lengths are not 2^a3^b5^c7^d, where RustFFT's Rader/Bluestein paths beat FFTW in the independent run

## Skip it when

- You need multidimensional, real-input or multithreaded transforms, or DCT/DST: only 1-D complex vectors are supported
- You already plan FFTW with MEASURE/PATIENT for large power-of-two sizes, where the two tie

## How it is fast

RustFFT picks a SIMD (AVX/SSE/Neon) algorithm per length at plan time, including mixed-radix and Rader/Bluestein paths for awkward sizes, and the wrapper hands it the Julia array in place. Version 0.2 cut per-call overhead by letting callers skip array checks and reuse a planner, which matters most for the tiny lengths where the 2x shows up.

## What it costs

- Only Vector{ComplexF64} and Vector{ComplexF32}; FFTW.jl covers N-d, real and r2r transforms
- Each call allocates a little (64 bytes, 2 allocations in the independent run); FFTW's in-place plans allocate nothing

## Problems with the evidence

- The author's 2x is read off charts of lengths up to 4096 with FFTW in its default ESTIMATE planning; no table of numbers is published
- The independent benchmark ran the first release, before 0.2's overhead reductions, and on one machine per architecture
- On aarch64 the Julia FFTW build lacked planner support at the time, which handicaps FFTW there
- Results from 2023 with Julia 1.9; neither library has been re-measured since

## Evidence

<details>
<summary>21 quotes from the sources, checked 2026-12-09</summary>

> While there are many cases where FFTW.jl is faster than RustFFT.jl, the overall trend is that RustFFT.jl is approximately twice as fast as FFTW.jl for powers-of-two sizes.
>
> — [discourse.julialang.org/t/rustfft-jl-v0-2-abstractffts-interface-an…](https://discourse.julialang.org/t/rustfft-jl-v0-2-abstractffts-interface-and-performance-improvements/102502)

> The benchmarks performed the following benchmark, with `j` ranging from 2 up to and including 128 in steps of 1, and from 256 up to and including 4096 in steps of 256:
>
> — [github.com/Taaitaaiger/RustFFT.jl/blob/a137e9ac463656fce84288890718…](https://github.com/Taaitaaiger/RustFFT.jl/blob/a137e9ac463656fce84288890718cf3d188e3668/README.md)

> @btime plan * data setup = (data = ones(ComplexF64, j); plan = plan_fft!(data))
>
> — [github.com/Taaitaaiger/RustFFT.jl/blob/a137e9ac463656fce84288890718…](https://github.com/Taaitaaiger/RustFFT.jl/blob/a137e9ac463656fce84288890718cf3d188e3668/README.md)

> CPU: Intel Core i7-12700H
>
> — [github.com/Taaitaaiger/RustFFT.jl/blob/a137e9ac463656fce84288890718…](https://github.com/Taaitaaiger/RustFFT.jl/blob/a137e9ac463656fce84288890718cf3d188e3668/README.md)

> fftw_plan! = FFTW.plan_fft!(copy(v); flags=FFTW.PATIENT)
>
> — [discourse.julialang.org/t/ann-rustfft-jl-compute-forward-and-invers…](https://discourse.julialang.org/t/ann-rustfft-jl-compute-forward-and-inverse-ffts-with-rustfft/99574)

> CPU: 8 × Intel(R) Core(TM) i7-4870HQ CPU @ 2.50GHz
>
> — [discourse.julialang.org/t/ann-rustfft-jl-compute-forward-and-invers…](https://discourse.julialang.org/t/ann-rustfft-jl-compute-forward-and-inverse-ffts-with-rustfft/99574)

> Time  (median):     569.428 μs
>
> — [discourse.julialang.org/t/ann-rustfft-jl-compute-forward-and-invers…](https://discourse.julialang.org/t/ann-rustfft-jl-compute-forward-and-inverse-ffts-with-rustfft/99574)

> Time  (median):     573.886 μs
>
> — [discourse.julialang.org/t/ann-rustfft-jl-compute-forward-and-invers…](https://discourse.julialang.org/t/ann-rustfft-jl-compute-forward-and-inverse-ffts-with-rustfft/99574)

> Time  (median):     3.263 ms
>
> — [discourse.julialang.org/t/ann-rustfft-jl-compute-forward-and-invers…](https://discourse.julialang.org/t/ann-rustfft-jl-compute-forward-and-inverse-ffts-with-rustfft/99574)

> Time  (median):     3.699 ms
>
> — [discourse.julialang.org/t/ann-rustfft-jl-compute-forward-and-invers…](https://discourse.julialang.org/t/ann-rustfft-jl-compute-forward-and-inverse-ffts-with-rustfft/99574)

> julia> bench(nextprod((2, 3, 5, 7), 1<<16 + 1))
>
> — [discourse.julialang.org/t/ann-rustfft-jl-compute-forward-and-invers…](https://discourse.julialang.org/t/ann-rustfft-jl-compute-forward-and-inverse-ffts-with-rustfft/99574)

> Time  (median):     650.530 μs
>
> — [discourse.julialang.org/t/ann-rustfft-jl-compute-forward-and-invers…](https://discourse.julialang.org/t/ann-rustfft-jl-compute-forward-and-inverse-ffts-with-rustfft/99574)

> Time  (median):     730.624 μs
>
> — [discourse.julialang.org/t/ann-rustfft-jl-compute-forward-and-invers…](https://discourse.julialang.org/t/ann-rustfft-jl-compute-forward-and-inverse-ffts-with-rustfft/99574)

> Here RustFFT seems to beat FFTW on non-powers-of-2 sizes.
>
> — [discourse.julialang.org/t/ann-rustfft-jl-compute-forward-and-invers…](https://discourse.julialang.org/t/ann-rustfft-jl-compute-forward-and-inverse-ffts-with-rustfft/99574)

> I had tried PATIENT for the 2^16 vector and didn’t find any significant difference.
>
> — [discourse.julialang.org/t/ann-rustfft-jl-compute-forward-and-invers…](https://discourse.julialang.org/t/ann-rustfft-jl-compute-forward-and-inverse-ffts-with-rustfft/99574)

> Time  (median):     385.834 μs
>
> — [discourse.julialang.org/t/ann-rustfft-jl-compute-forward-and-invers…](https://discourse.julialang.org/t/ann-rustfft-jl-compute-forward-and-inverse-ffts-with-rustfft/99574)

> Time  (median):     316.834 μs
>
> — [discourse.julialang.org/t/ann-rustfft-jl-compute-forward-and-invers…](https://discourse.julialang.org/t/ann-rustfft-jl-compute-forward-and-inverse-ffts-with-rustfft/99574)

> Time  (median):     890.855 μs
>
> — [discourse.julialang.org/t/ann-rustfft-jl-compute-forward-and-invers…](https://discourse.julialang.org/t/ann-rustfft-jl-compute-forward-and-inverse-ffts-with-rustfft/99574)

> Time  (median):     468.583 μs
>
> — [discourse.julialang.org/t/ann-rustfft-jl-compute-forward-and-invers…](https://discourse.julialang.org/t/ann-rustfft-jl-compute-forward-and-inverse-ffts-with-rustfft/99574)

> Julia’s FFTW build for aarch64 is missing planner support due to a missing configure flag if I recall correctly so that’s why MEASURE made no difference.
>
> — [discourse.julialang.org/t/ann-rustfft-jl-compute-forward-and-invers…](https://discourse.julialang.org/t/ann-rustfft-jl-compute-forward-and-inverse-ffts-with-rustfft/99574)

> It looks like RustFFT doesn’t currently have multidimensional transforms, real-input transforms, DCTs/DSTs, or multi-threading?
>
> — [discourse.julialang.org/t/ann-rustfft-jl-compute-forward-and-invers…](https://discourse.julialang.org/t/ann-rustfft-jl-compute-forward-and-inverse-ffts-with-rustfft/99574)

</details>
