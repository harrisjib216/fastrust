# RandNif (Rust rand NIF for Elixir)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Elixir/Erlang packages (Rustler NIFs)](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust NIF (rand crate via rustler) with an Elixir API` · `MIT` · 🔴 abandoned

> Experimental Rust NIF for random numbers in Elixir: 3.23x :rand.uniform/0 on OTP 21 in 2019, before the JIT and :rand's faster niche generators.

| | |
|---|---|
| **Beats** | Erlang's :rand module (:rand.uniform/0 and /1 with the process-dictionary state), as of OTP 21 |
| **Claimed result** | :rand.uniform/0 '3.23x slower' than RandNif.uniform/0 (44.99 K vs 145.35 K ips); RandNif.uniform/1 71.77 K vs :rand.uniform/1 37.81 K ips |
| **Workload** | Benchee: each iteration makes 100 calls to uniform/0 (float) or uniform(10000) (integer), 2 s warmup, 10 s timing |
| **Metric** | throughput (iterations of 100 calls per second) |
| **Hardware** | Intel Core i7-3720QM @ 2.60GHz, 8 threads, 16 GB |
| **OS** | macOS |
| **Toolchain** | Elixir 1.8.1, Erlang 21.2.4; rand 0.6.5 via rustler 0.19 |
| **Measured** | 2019-02 |
| **Last commit** | 2019-03-07 |
| **Platforms** | Erlang/OTP with a Rust toolchain to compile (rustler 0.19, no precompiled NIFs) |
| **Install** | {:rand_nif, "~> 0.1.1"} in mix.exs |
| **Links** | [repository](https://github.com/gyson/rand_nif) · [documentation](https://hexdocs.pm/rand_nif) · [benchmark](https://github.com/gyson/rand_nif/blob/2f087b9081766fdffd7bc6a383017930c412dc05/README.md) |

## Verdict

The 3.23x holds on the author's 2019 run: 145.35 K against 44.99 K iterations/s for uniform/0, but only about 1.9x for uniform/1 (71.77 K vs 37.81 K) (derived from page data), each iteration being 100 calls, so about 69 ns against 222 ns per number. The author calls it an experiment not for production, it predates the BEAM JIT (OTP 24) and the OTP 25 niche generators such as rand:mwc59 that were added to :rand for speed, and it was never released past 0.1.1 (2019).

**Why tier A:** First-party, but the Benchee script is in the repository and the output states the CPU, OS, Elixir and Erlang versions and Benchee settings; Rust toolchain not stated and from 2019.

## Use it when

- Studying NIF call overhead versus BEAM code for tiny functions; not for production use, per its author

## Skip it when

- You need fast random numbers on current OTP: use :rand with an explicit state or the rand:mwc59 niche generator
- You need reproducible seeding or :rand's distributions: RandNif has neither

## How it is fast

Each call runs the rand crate's thread-local generator in native code and returns a float or integer, while OTP 21's :rand.uniform/0 fetched and stored its state in the process dictionary and ran a 58-bit xorshift in interpreted Erlang. The NIF call itself was measured by the author at about two thirds of RandNif's per-call time.

## What it costs

- Thread-local native RNG state instead of per-process state, so sequences cannot be seeded or reproduced
- Needs Rust at compile time

## Problems with the evidence

- 2019 numbers on Erlang 21, before the JIT; :rand has since gained faster generators
- Single run on one laptop; ±192.62% deviation on the headline case
- Unmaintained and built against rustler 0.19

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> Note: this is mostly an **experiment** so far, you may not want to use it in production.
>
> — [github.com/gyson/rand_nif/blob/2f087b9081766fdffd7bc6a383017930c412…](https://github.com/gyson/rand_nif/blob/2f087b9081766fdffd7bc6a383017930c412dc05/README.md)

> CPU Information: Intel(R) Core(TM) i7-3720QM CPU @ 2.60GHz Number of Available Cores: 8 Available memory: 16 GB Elixir 1.8.1 Erlang 21.2.4
>
> — [github.com/gyson/rand_nif/blob/2f087b9081766fdffd7bc6a383017930c412…](https://github.com/gyson/rand_nif/blob/2f087b9081766fdffd7bc6a383017930c412dc05/README.md)

> RandNif.uniform/0      145.35 K        6.88 μs   ±192.62%        5.96 μs       14.30 μs RandNif.uniform/1       71.77 K       13.93 μs    ±38.32%       12.55 μs       22.28 μs :rand.uniform/0         44.99 K       22.23 μs    ±42.47%       20.53 μs       42.35 μs :rand.uniform/1         37.81 K       26.45 μs    ±34.67%       24.31 μs       43.62 μs
>
> — [github.com/gyson/rand_nif/blob/2f087b9081766fdffd7bc6a383017930c412…](https://github.com/gyson/rand_nif/blob/2f087b9081766fdffd7bc6a383017930c412dc05/README.md)

> :rand.uniform/0         44.99 K - 3.23x slower
>
> — [github.com/gyson/rand_nif/blob/2f087b9081766fdffd7bc6a383017930c412…](https://github.com/gyson/rand_nif/blob/2f087b9081766fdffd7bc6a383017930c412dc05/README.md)

> @n 100
>
> — [github.com/gyson/rand_nif/blob/2f087b9081766fdffd7bc6a383017930c412…](https://github.com/gyson/rand_nif/blob/2f087b9081766fdffd7bc6a383017930c412dc05/bench/comparison.exs)

> measured that the cost of NIF call is about 67% of RandNif.uniform/0 by comparing a noop NIF function with RandNif.uniform/0
>
> — [elixirforum.com/t/randnif-an-experiment-to-speed-up-random-number-g…](https://elixirforum.com/t/randnif-an-experiment-to-speed-up-random-number-generator-with-rust/20395)

> rand = "0.6.5"
>
> — [github.com/gyson/rand_nif/blob/2f087b9081766fdffd7bc6a383017930c412…](https://github.com/gyson/rand_nif/blob/2f087b9081766fdffd7bc6a383017930c412dc05/native/randnif/Cargo.toml)

> The niche algorithms API contains special purpose algorithms that do not use the plug-in framework, mainly for performance reasons.
>
> — [erlang.org/doc/apps/stdlib/rand.html](https://www.erlang.org/doc/apps/stdlib/rand.html)

> mwc59(CX0) (since OTP 25.0)
>
> — [erlang.org/doc/apps/stdlib/rand.html](https://www.erlang.org/doc/apps/stdlib/rand.html)

</details>
