# quantrs (Rust option-pricing library with Python bindings, against py_vollib and QuantLib)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier D** (directional only) · ❌ Doesn't hold up · Open source · `Rust with PyO3 Python bindings` · `MIT OR Apache-2.0` · 🟢 active

> Rust option-pricing crate whose 87x-over-py_vollib claim times native Rust against Python calls; its own Python bindings were never benchmarked, and QuantLib C++ is 1.7x faster.

| | |
|---|---|
| **Beats** | py_vollib (Black-Scholes pricing and implied volatility in Python) and QuantLib's Python bindings; QuantLib C++ and the RustQuant crate alongside |
| **Claimed result** | European call, Black-Scholes, mean µs: quantrs 0.0971, py_vollib 8.5341, QuantLib (py) 2.8551, RustQuant 1.4777, Q-Fin 0.2900, QuantLib (cpp) 0.0556 (README: 87x faster than py_vollib, 29x faster than QuantLib python bindings, 1.7x slower than QuantLib cpp); quantrs (py) TODO |
| **Workload** | Pricing one European call option with the Black-Scholes(-Merton) formula, repeated |
| **Metric** | mean and median execution time per pricing call (µs) and operations per second |
| **Hardware** | self-hosted VM, AMD Ryzen 7 PRO 6850U @ 2.70GHz, 32 GB RAM |
| **OS** | Manjaro Linux x86_64 |
| **Last commit** | 2026-08-06 |
| **Platforms** | Rust crate (MSRV 1.86); Python package (PyPI 0.0.1) or built with maturin |
| **Install** | cargo add quantrs |
| **Links** | [repository](https://github.com/carlobortolan/quantrs) · [documentation](https://docs.rs/quantrs) · [benchmark](https://github.com/carlobortolan/quantrs/blob/6584ad647c9755860bd99c0978ca76846c594dee/README.md) |

## Verdict

The 87x-over-py_vollib and 29x-over-QuantLib-Python figures set quantrs's native Rust criterion time (0.0971 µs per European call) against Python-level calls to the other libraries, so they mostly measure the CPython call boundary, not the pricing code. The row that would show what a Python user gets from quantrs's own bindings is still 'TODO' in the bindings README, and the harness for the Python baselines is not published. Against compiled peers the picture is ordinary: QuantLib C++ is 1.7x faster.

**Why tier D:** First-party; only the Rust side has a benchmark in the repository (criterion), the baselines' timing code and versions are not published, and the VM is described but the date is not.

## Use it when

- You price options from Rust and want a small, documented crate

## Skip it when

- You price from Python and expect 87x: that figure is not for the bindings
- You need the fastest compiled pricing: QuantLib C++ was faster in the same table

## How it is fast

Closed-form Black-Scholes pricing compiled to native code with no interpreter or object overhead; the headline gap against Python libraries is mainly that overhead, which quantrs's Python bindings would also pay.

## What it costs

- Narrower model coverage than QuantLib

## Problems with the evidence

- Native Rust against Python-level calls for py_vollib, QuantLib (py) and Q-Fin
- The quantrs (py) row is TODO, so no Python-to-Python comparison exists
- Single scalar pricings; vectorised Python pricers (for example py_vollib_vectorized) are not compared

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> - **87x faster** than `py_vollib` - **29x faster** than `QuantLib` (python bindings) - **15x faster** than `RustQuant` - **3x faster** than `Q-Fin` - **1.7x slower** than `QuantLib` (cpp)
>
> — [github.com/carlobortolan/quantrs/blob/6584ad647c9755860bd99c0978ca7…](https://github.com/carlobortolan/quantrs/blob/6584ad647c9755860bd99c0978ca76846c594dee/README.md)

> | quantrs                                                | 0.0971                   | 0.0970                     | 0.0007                  | 10,142,000                | | [py_vollib](https://github.com/vollib/py_vollib)       | 8.5341
>
> — [github.com/carlobortolan/quantrs/blob/6584ad647c9755860bd99c0978ca7…](https://github.com/carlobortolan/quantrs/blob/6584ad647c9755860bd99c0978ca76846c594dee/README.md)

> | [QuantLib](https://pypi.org/project/QuantLib) (py)     | 2.8551
>
> — [github.com/carlobortolan/quantrs/blob/6584ad647c9755860bd99c0978ca7…](https://github.com/carlobortolan/quantrs/blob/6584ad647c9755860bd99c0978ca76846c594dee/README.md)

> | [RustQuant](https://github.com/avhz/RustQuant)         | 1.4777
>
> — [github.com/carlobortolan/quantrs/blob/6584ad647c9755860bd99c0978ca7…](https://github.com/carlobortolan/quantrs/blob/6584ad647c9755860bd99c0978ca76846c594dee/README.md)

> | [Q-Fin](https://github.com/romanmichaelpaolucci/Q-Fin) | 0.2900
>
> — [github.com/carlobortolan/quantrs/blob/6584ad647c9755860bd99c0978ca7…](https://github.com/carlobortolan/quantrs/blob/6584ad647c9755860bd99c0978ca76846c594dee/README.md)

> | [QuantLib](https://www.quantlib.org) (cpp)             | 0.0556
>
> — [github.com/carlobortolan/quantrs/blob/6584ad647c9755860bd99c0978ca7…](https://github.com/carlobortolan/quantrs/blob/6584ad647c9755860bd99c0978ca76846c594dee/README.md)

> _Published benchmarks have been measured on a selfhosted VM with 32 GB RAM, AMD Ryzen 7 PRO 6850U @ 2.70GHz, and Manjaro Linux x86_64_
>
> — [github.com/carlobortolan/quantrs/blob/6584ad647c9755860bd99c0978ca7…](https://github.com/carlobortolan/quantrs/blob/6584ad647c9755860bd99c0978ca76846c594dee/README.md)

> | quantrs (py)                                           | TODO                     | TODO                       | TODO                    | TODO                      |
>
> — [github.com/carlobortolan/quantrs/blob/6584ad647c9755860bd99c0978ca7…](https://github.com/carlobortolan/quantrs/blob/6584ad647c9755860bd99c0978ca76846c594dee/bindings/python/README.md)

> quantrs (Rust) competes well in terms of performance
>
> — [github.com/carlobortolan/quantrs/blob/6584ad647c9755860bd99c0978ca7…](https://github.com/carlobortolan/quantrs/blob/6584ad647c9755860bd99c0978ca76846c594dee/bindings/python/README.md)

</details>
