# Qrusty (QR code generation NIF for Elixir)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Elixir/Erlang packages (Rustler NIFs)](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust NIF (qrcode and image crates via Rustler) with an Elixir API` · `MIT` · 🟢 active

> A QR code NIF for Elixir; 7-27x faster than EQRCode for PNG, about 42x for SVG and about 12x faster than QRCode in its 2022 benchmark.

| | |
|---|---|
| **Beats** | EQRCode (the most-used pure-Elixir QR library, SVG and PNG) and QRCode (pure Elixir, SVG only) |
| **Claimed result** | 100 codes per run, Qrusty vs EQRCode, x times faster: PNG 27.43x (100x100), 18.86x (200x200), 7.21x (500x500); SVG 42.46x, 42.70x, 42.72x. Vs QRCode (SVG): 11.87x, 11.78x, 12.02x. PNG 100x100: 0.0952 s vs 2.61 s per 100 codes |
| **Workload** | Benchee: encode "https://elixir-lang.org/" as a QR code and render 100 images per iteration as PNG or SVG at 100, 200 and 500 pixels. |
| **Metric** | time |
| **Hardware** | Intel Core i7-1060NG7 @ 1.20GHz, 8 cores, 16 GB |
| **OS** | macOS |
| **Toolchain** | Elixir 1.12.2, Erlang 24.0.6; qrcode crate via Rustler |
| **Measured** | 2022-05-30 |
| **Last commit** | 2026-11-12 |
| **Platforms** | Erlang/OTP with precompiled NIFs (rustler_precompiled) for common targets |
| **Install** | {:qrusty, "~> 0.1"} in mix.exs (Qrusty.qr(data, :png, width: 200)) |
| **Links** | [repository](https://github.com/nbw/qrusty) · [documentation](https://hex.pm/packages/qrusty) · [benchmark](https://github.com/nbw/qrusty/blob/af412bc086b147a180cf88dcfe88ab48e9a86d7c/BENCHMARKS.md) |

## Verdict

Generating 100 codes for the same URL, Qrusty is 27.43x, 18.86x and 7.21x faster than EQRCode for 100, 200 and 500-pixel PNGs, and about 42.5x faster for SVG at every size; against QRCode's SVG output it is 11.78x to 12.02x faster. The numbers are from 2022 on Elixir 1.12 and OTP 24.0, so they predate later BEAM JIT gains, but the ratios are large.

**Why tier A:** First-party, but the Benchee scripts are in the repository and the full output states the CPU, cores, RAM, OS, Elixir and Erlang versions.

## Use it when

- Generating many QR codes on request (tickets, 2FA enrolment, invoices) in Phoenix
- You want JPG or base64 output without ImageMagick

## Skip it when

- You generate a handful of codes, where EQRCode's ~26 ms each is already fine
- You need a dependency without native code

## How it is fast

Encoding (Reed-Solomon, masking) and rasterising or SVG writing happen in Rust and return one binary. EQRCode builds the QR matrix in Elixir (EQRCode takes 25-35 ms per code here, most of it independent of image size), then expands pixel rows in Elixir and compresses them with :zlib for PNG, or assembles SVG strings per module. Since that fixed encoding cost dominates, the PNG ratio falls as Qrusty's own rasterising time grows with image size.

## What it costs

- A native NIF dependency
- Fewer styling options than some pure-Elixir libraries

## Problems with the evidence

- First-party numbers from 2022 on Elixir 1.12/OTP 24.0 and a laptop CPU
- The PNG gain shrinks with image size (7.21x at 500 pixels)

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> | PNG | 27.43x  | 18.86x  | 7.21x   | | SVG | 42.46x  | 42.70x  | 42.72x  |
>
> — [github.com/nbw/qrusty/blob/af412bc086b147a180cf88dcfe88ab48e9a86d7c…](https://github.com/nbw/qrusty/blob/af412bc086b147a180cf88dcfe88ab48e9a86d7c/README.md)

> | SVG | 11.87x  | 11.78x  | 12.02x  |
>
> — [github.com/nbw/qrusty/blob/af412bc086b147a180cf88dcfe88ab48e9a86d7c…](https://github.com/nbw/qrusty/blob/af412bc086b147a180cf88dcfe88ab48e9a86d7c/README.md)

> **the benchmarks measure the execution time for generating 100 QR codes.**
>
> — [github.com/nbw/qrusty/blob/af412bc086b147a180cf88dcfe88ab48e9a86d7c…](https://github.com/nbw/qrusty/blob/af412bc086b147a180cf88dcfe88ab48e9a86d7c/README.md)

> CPU Information: Intel(R) Core(TM) i7-1060NG7 CPU @ 1.20GHz Number of Available Cores: 8 Available memory: 16 GB Elixir 1.12.2 Erlang 24.0.6
>
> — [github.com/nbw/qrusty/blob/af412bc086b147a180cf88dcfe88ab48e9a86d7c…](https://github.com/nbw/qrusty/blob/af412bc086b147a180cf88dcfe88ab48e9a86d7c/BENCHMARKS.md)

> png_qrusty          10.51       0.0952 s
>
> — [github.com/nbw/qrusty/blob/af412bc086b147a180cf88dcfe88ab48e9a86d7c…](https://github.com/nbw/qrusty/blob/af412bc086b147a180cf88dcfe88ab48e9a86d7c/BENCHMARKS.md)

> png_eqrcode          0.38 - 27.43x slower +2.52 s
>
> — [github.com/nbw/qrusty/blob/af412bc086b147a180cf88dcfe88ab48e9a86d7c…](https://github.com/nbw/qrusty/blob/af412bc086b147a180cf88dcfe88ab48e9a86d7c/BENCHMARKS.md)

> png_eqrcode          0.38         2.61 s
>
> — [github.com/nbw/qrusty/blob/af412bc086b147a180cf88dcfe88ab48e9a86d7c…](https://github.com/nbw/qrusty/blob/af412bc086b147a180cf88dcfe88ab48e9a86d7c/BENCHMARKS.md)

> inputs: 100x100 QR (100 codes), 200x200 QR (100 codes), 500x500 QR (100 codes)
>
> — [github.com/nbw/qrusty/blob/af412bc086b147a180cf88dcfe88ab48e9a86d7c…](https://github.com/nbw/qrusty/blob/af412bc086b147a180cf88dcfe88ab48e9a86d7c/BENCHMARKS.md)

> [last run: 2022/05/30]
>
> — [github.com/nbw/qrusty/blob/af412bc086b147a180cf88dcfe88ab48e9a86d7c…](https://github.com/nbw/qrusty/blob/af412bc086b147a180cf88dcfe88ab48e9a86d7c/BENCHMARKS.md)

> input |> EQRCode.encode() |> EQRCode.png(width: size)
>
> — [github.com/nbw/qrusty/blob/af412bc086b147a180cf88dcfe88ab48e9a86d7c…](https://github.com/nbw/qrusty/blob/af412bc086b147a180cf88dcfe88ab48e9a86d7c/benchmarks/png.exs)

</details>
