# Direkuta (REST web framework on Hyper)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Web frameworks](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `MIT/Apache-2.0` · 🔴 abandoned

> Small REST framework over Hyper 0.12 billed as fast; its own benchmark puts it slightly below raw Hyper and at under half of Actix and Warp.

| | |
|---|---|
| **Beats** | Raw Hyper (the base for today's default axum), plus Actix, Gotham, Shio and Warp |
| **Claimed result** | Hello world, wrk -t10 -c400 -d30s: Direkuta 25436.42 req/s vs Hyper 26540.04, Actix 55151.73, Warp 71377.15, Shio 35017.76, Gotham 24155.22 |
| **Workload** | Each framework's hello-world example in release mode, wrk with 10 threads and 400 connections for 30 s |
| **Metric** | requests per second, latency |
| **Hardware** | Intel i3 8100 @ 3.60GHz |
| **Toolchain** | release build |
| **Measured** | 2018 |
| **Last commit** | 2018-10-16 |
| **Platforms** | Any (Hyper 0.12) |
| **Install** | cargo add direkuta |
| **Links** | [repository](https://gitlab.com/akibisuto/direkuta) · [documentation](https://docs.rs/direkuta) · [benchmark](https://gitlab.com/akibisuto/direkuta/-/raw/191845ef93bee7bce623ac6213a62323b09f5901/BENCHMARK.md) |

## Verdict

The crate is described as 'A fast REST focused web framework', but its own wrk hello-world table has it at 25,436 requests/s, below the plain Hyper server it wraps (26,540) and less than half of Actix (55,152) and Warp (71,377). It is a thin layer that costs about 4% (derived) rather than a speedup.

**Why tier C:** First-party wrk runs with the CPU and each framework's commit stated; rustc version not given.

## Skip it when

- You want speed: raw Hyper, Actix and Warp all beat it in its own table
- Any new project: unmaintained since 2018 on Hyper 0.12

## How it is fast

It is not faster: routing, state and middleware are layered over Hyper's service, adding a small cost per request.

## What it costs

- Unmaintained

## Problems with the evidence

- Hello-world only; 2018 versions of every framework

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> | **Hyper**       | 26540.04       | 2.23MB         | 7.77ms    |
>
> — [gitlab.com/akibisuto/direkuta/-/raw/191845ef93bee7bce623ac6213a6232…](https://gitlab.com/akibisuto/direkuta/-/raw/191845ef93bee7bce623ac6213a62323b09f5901/BENCHMARK.md)

> | **Direkuta**    | 25436.42       | 2.13MB         | 8.13ms    |
>
> — [gitlab.com/akibisuto/direkuta/-/raw/191845ef93bee7bce623ac6213a6232…](https://gitlab.com/akibisuto/direkuta/-/raw/191845ef93bee7bce623ac6213a62323b09f5901/BENCHMARK.md)

> | **Actix**       | 55151.73       | 6.78MB         | 3.71ms    |
>
> — [gitlab.com/akibisuto/direkuta/-/raw/191845ef93bee7bce623ac6213a6232…](https://gitlab.com/akibisuto/direkuta/-/raw/191845ef93bee7bce623ac6213a62323b09f5901/BENCHMARK.md)

> | **Gotham**      | 24155.22       | 4.45MB         | 8.63ms    |
>
> — [gitlab.com/akibisuto/direkuta/-/raw/191845ef93bee7bce623ac6213a6232…](https://gitlab.com/akibisuto/direkuta/-/raw/191845ef93bee7bce623ac6213a62323b09f5901/BENCHMARK.md)

> | **Shio**        | 35017.76       | 2.97MB         | 11.38ms   |
>
> — [gitlab.com/akibisuto/direkuta/-/raw/191845ef93bee7bce623ac6213a6232…](https://gitlab.com/akibisuto/direkuta/-/raw/191845ef93bee7bce623ac6213a62323b09f5901/BENCHMARK.md)

> | **Warp**        | 71377.15       | 6.06MB         | 4.80ms    |
>
> — [gitlab.com/akibisuto/direkuta/-/raw/191845ef93bee7bce623ac6213a6232…](https://gitlab.com/akibisuto/direkuta/-/raw/191845ef93bee7bce623ac6213a62323b09f5901/BENCHMARK.md)

> Each test was ran with the server's 'hello world' example, compile to release, and ran on a Intel i3 8100 @ 3.60GHz.
>
> — [gitlab.com/akibisuto/direkuta/-/raw/191845ef93bee7bce623ac6213a6232…](https://gitlab.com/akibisuto/direkuta/-/raw/191845ef93bee7bce623ac6213a62323b09f5901/BENCHMARK.md)

> $ wrk -t10 -c400 -d30s http://0.0.0.0:3000/ --latency
>
> — [gitlab.com/akibisuto/direkuta/-/raw/191845ef93bee7bce623ac6213a6232…](https://gitlab.com/akibisuto/direkuta/-/raw/191845ef93bee7bce623ac6213a62323b09f5901/BENCHMARK.md)

> description = "A fast REST focused web framework"
>
> — [gitlab.com/akibisuto/direkuta/-/raw/191845ef93bee7bce623ac6213a6232…](https://gitlab.com/akibisuto/direkuta/-/raw/191845ef93bee7bce623ac6213a62323b09f5901/Cargo.toml)

</details>
