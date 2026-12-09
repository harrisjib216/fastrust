# ExPBKDF2 (RustCrypto PBKDF2 NIF for Elixir)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Elixir/Erlang packages (Rustler NIFs)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust NIF (RustCrypto pbkdf2 via Rustler) with an Elixir API` · `MIT` · 🟡 stale

> A RustCrypto PBKDF2 NIF for Elixir; about 5-6x faster per hash than pbkdf2_elixir in 2021 Benchee output, but with unpublished parameters and no comparison with OTP's own :crypto.pbkdf2_hmac.

| | |
|---|---|
| **Beats** | pbkdf2_elixir, the usual Elixir PBKDF2 password hasher, which runs the iteration loop in Elixir and calls :crypto.mac once per round |
| **Claimed result** | README: 'This NIF is 5 times faster than [pbkdf2_elixir] - 4.48 ms vs 22.89.ms'. Committed Benchee output: sequential ex_pbkdf2 334.23 ips (2.99 ms average) vs pbkdf2_elixir 63.80 ips (15.67 ms, 99th percentile 22.89 ms); parallel 4 callers 300.21 ips (3.33 ms) vs 49.21 ips (20.32 ms). Memory per call 264 B vs 822.96 KB on the BEAM heap |
| **Workload** | Benchee, 1.67 min runs, sequential and with parallel: 4: hash one password with PBKDF2 (parameters not published; both libraries default to SHA-512). |
| **Metric** | latency |
| **Hardware** | Intel Core i5-1038NG7 @ 2.00GHz, 8 cores, 16 GB |
| **OS** | macOS |
| **Toolchain** | Elixir 1.13.1, Erlang 24.0.6; RustCrypto pbkdf2 crate via Rustler |
| **Measured** | 2021-12-22 |
| **Last commit** | 2025-07-30 |
| **Platforms** | Erlang/OTP with precompiled NIFs (rustler_precompiled) |
| **Install** | {:ex_pbkdf2, "~> 0.8.5"} in mix.exs (ExPBKDF2.pbkdf2(password, %{salt: salt, alg: "sha512", iterations: n, length: 64})) |
| **Links** | [repository](https://github.com/ayrat555/ex_pbkdf2) · [documentation](https://hex.pm/packages/ex_pbkdf2) · [benchmark](https://github.com/ayrat555/ex_pbkdf2/blob/3267ab349fdc66998f4fa07a4c7a01aeafce0d2c/README.md) |

## Verdict

The committed Benchee outputs support roughly 5x: 2.99 ms against 15.67 ms average per hash sequentially and 3.33 ms against 20.32 ms with four parallel callers, about 5.2x and 6.1x (derived from page data). But the README's '4.48 ms vs 22.89.ms' matches neither run (22.89 ms is pbkdf2_elixir's 99th percentile), the benchmark script and its iteration count and digest are not published, and the run is from Elixir 1.13 on OTP 24.0, before OTP 24.2 added the native :crypto.pbkdf2_hmac, which is not compared.

**Why tier C:** First-party; raw Benchee output with CPU and Elixir/OTP versions is committed, but the script and hash parameters are not.

## Use it when

- You verify PBKDF2 hashes in Elixir (for example Django-compatible hashes) and the per-round overhead of pbkdf2_elixir shows up in login latency or CPU

## Skip it when

- You are on OTP 24.2 or later and can call :crypto.pbkdf2_hmac/5, which runs the loop natively in OpenSSL without an extra dependency
- You are choosing a password hash for new code (Argon2 or bcrypt are the usual Elixir choices)

## How it is fast

The whole PBKDF2 loop, thousands of HMAC rounds, runs inside one NIF call with the HMAC key schedule computed once. pbkdf2_elixir iterates in Elixir and calls :crypto.mac for every round, paying a NIF crossing, re-keying the HMAC and allocating a binary each time, which is also where its 822.96 KB per call comes from.

## What it costs

- A native NIF in the authentication path instead of OTP's crypto
- Its own option map and hash format rather than pbkdf2_elixir's

## Problems with the evidence

- README figures (4.48 ms vs 22.89 ms) don't match the committed runs; the averages are 2.99 ms vs 15.67 ms
- Iteration count and digest used in the benchmark are not published
- Measured in December 2021 on Elixir 1.13/OTP 24.0

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> This NIF is 5 times faster than [pbkdf2_elixir](https://github.com/riverrun/pbkdf2_elixir) - 4.48 ms vs 22.89.ms.
>
> — [github.com/ayrat555/ex_pbkdf2/blob/3267ab349fdc66998f4fa07a4c7a01ae…](https://github.com/ayrat555/ex_pbkdf2/blob/3267ab349fdc66998f4fa07a4c7a01aeafce0d2c/README.md)

> CPU Information: Intel(R) Core(TM) i5-1038NG7 CPU @ 2.00GHz Number of Available Cores: 8 Available memory: 16 GB Elixir 1.13.1 Erlang 24.0.6
>
> — [github.com/ayrat555/ex_pbkdf2/blob/3267ab349fdc66998f4fa07a4c7a01ae…](https://github.com/ayrat555/ex_pbkdf2/blob/3267ab349fdc66998f4fa07a4c7a01aeafce0d2c/benchmarks/sequential_ex_pbkdf2)

> pbkdf2_seq        334.23        2.99 ms    ±12.15%        2.89 ms        4.38 ms
>
> — [github.com/ayrat555/ex_pbkdf2/blob/3267ab349fdc66998f4fa07a4c7a01ae…](https://github.com/ayrat555/ex_pbkdf2/blob/3267ab349fdc66998f4fa07a4c7a01aeafce0d2c/benchmarks/sequential_ex_pbkdf2)

> pbkdf2_seq           264 B
>
> — [github.com/ayrat555/ex_pbkdf2/blob/3267ab349fdc66998f4fa07a4c7a01ae…](https://github.com/ayrat555/ex_pbkdf2/blob/3267ab349fdc66998f4fa07a4c7a01aeafce0d2c/benchmarks/sequential_ex_pbkdf2)

> pbkdf2_seq1         63.80       15.67 ms    ±12.71%       15.15 ms       22.89 ms
>
> — [github.com/ayrat555/ex_pbkdf2/blob/3267ab349fdc66998f4fa07a4c7a01ae…](https://github.com/ayrat555/ex_pbkdf2/blob/3267ab349fdc66998f4fa07a4c7a01aeafce0d2c/benchmarks/sequential_pbkdf2_elixir)

> pbkdf2_seq1       822.96 KB
>
> — [github.com/ayrat555/ex_pbkdf2/blob/3267ab349fdc66998f4fa07a4c7a01ae…](https://github.com/ayrat555/ex_pbkdf2/blob/3267ab349fdc66998f4fa07a4c7a01aeafce0d2c/benchmarks/sequential_pbkdf2_elixir)

> pbkdf2_par        300.21        3.33 ms    ±21.53%        3.08 ms        5.81 ms
>
> — [github.com/ayrat555/ex_pbkdf2/blob/3267ab349fdc66998f4fa07a4c7a01ae…](https://github.com/ayrat555/ex_pbkdf2/blob/3267ab349fdc66998f4fa07a4c7a01aeafce0d2c/benchmarks/parallel_ex_pbkdf2)

> parallel: 4
>
> — [github.com/ayrat555/ex_pbkdf2/blob/3267ab349fdc66998f4fa07a4c7a01ae…](https://github.com/ayrat555/ex_pbkdf2/blob/3267ab349fdc66998f4fa07a4c7a01aeafce0d2c/benchmarks/parallel_ex_pbkdf2)

> pbkdf2_par1         49.21       20.32 ms    ±20.84%       18.92 ms       34.80 ms
>
> — [github.com/ayrat555/ex_pbkdf2/blob/3267ab349fdc66998f4fa07a4c7a01ae…](https://github.com/ayrat555/ex_pbkdf2/blob/3267ab349fdc66998f4fa07a4c7a01aeafce0d2c/benchmarks/parallel_pbkdf2_elixir)

> defp iterate(fun, round, prev, acc) do     next = fun.(prev)     iterate(fun, round - 1, next, :crypto.exor(next, acc))   end
>
> — [github.com/riverrun/pbkdf2_elixir/blob/3f8d4bfc48da3a641d66a8c96d82…](https://github.com/riverrun/pbkdf2_elixir/blob/3f8d4bfc48da3a641d66a8c96d827870b0cc324f/lib/pbkdf2/base.ex)

> defp hmac_fun(digest, key), do: &:crypto.mac(:hmac, digest, key, &1)
>
> — [github.com/riverrun/pbkdf2_elixir/blob/3f8d4bfc48da3a641d66a8c96d82…](https://github.com/riverrun/pbkdf2_elixir/blob/3f8d4bfc48da3a641d66a8c96d827870b0cc324f/lib/pbkdf2/base.ex)

</details>
