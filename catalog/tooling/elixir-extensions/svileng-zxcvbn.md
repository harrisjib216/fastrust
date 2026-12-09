# zxcvbn_nif (zxcvbn-rs password strength estimation for Elixir)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Elixir/Erlang packages (Rustler NIFs)](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🔴 abandoned

> Dropbox's zxcvbn password-strength estimator for Elixir via the zxcvbn-rs crate, 21x to 88x faster than the pure-Elixir zxcvbn port in a 2019-2020-era benchmark.

| | |
|---|---|
| **Beats** | The pure-Elixir zxcvbn package on Hex (ZXCVBN.zxcvbn/1) |
| **Claimed result** | Intel Core i7-5557U, Elixir 1.9.2, Erlang 21.0.3: 'elixir nifs are great' 785.01 ips (1.27 ms) vs 37.51 ips (26.66 ms), 20.93x slower; 'password' 3.51 K ips (0.29 ms) vs 0.0397 K (25.22 ms), 88.44x slower |
| **Workload** | Estimating the strength of two passwords ('elixir nifs are great' and 'password') with the default dictionaries |
| **Metric** | iterations per second (Benchee) |
| **Hardware** | Intel Core i7-5557U @ 3.10GHz, 4 logical cores, 16 GB |
| **OS** | macOS |
| **Toolchain** | Elixir 1.9.2, Erlang/OTP 21.0.3; zxcvbn crate (2.x) through Rustler |
| **Last commit** | 2021-07-17 |
| **Platforms** | Elixir on the BEAM, compiled with Rustler (Rust toolchain required) |
| **Install** | {:zxcvbn_nif, "~> 1.0"} in mix.exs |
| **Links** | [repository](https://github.com/svileng/zxcvbn) · [documentation](https://hexdocs.pm/zxcvbn_nif) · [benchmark](https://github.com/svileng/zxcvbn/blob/ecb6d399c66f7d77ea029ddc3531ce23c09e1f8d/README.md) |

## Verdict

The README's Benchee run has the Rust NIF scoring 'elixir nifs are great' 20.93x faster (1.27 ms vs 26.66 ms) and 'password' 88.44x faster (0.29 ms vs 25.22 ms) than the pure-Elixir port. The numbers are from Elixir 1.9 and OTP 21 on a 2015 laptop CPU, before the BEAM JIT, and the project has had no commits since July 2021, so the size of the gap today is unknown.

**Why tier A:** Public Benchee snippet in bench/run.exs with the CPU, core count, Elixir and Erlang versions printed; first-party, Rust toolchain not stated.

## Use it when

- You check password strength on registration or password change in Phoenix and the pure-Elixir zxcvbn shows up in latency
- You are fine pinning an old Rustler version or vendoring the NIF

## Skip it when

- You need a maintained dependency on current OTP and Rustler releases
- Password checks are rare, where 25 ms per check does not matter

## How it is fast

zxcvbn-rs runs the dictionary, spatial, sequence and date matchers and the minimum-guesses search over compiled frequency lists in native code, while the Elixir port does the same pattern matching over lists and maps on the process heap.

## What it costs

- Unmaintained since 2021 (Rustler 0.22)
- Runs on a dirty CPU scheduler, so each call pays a scheduler hop on top of the scoring
- Needs a Rust toolchain to compile; no precompiled NIFs

## Problems with the evidence

- Benchmark from Elixir 1.9.2 / OTP 21 (2019-2020), before the BEAM JIT; no date given
- Only two inputs, both short
- The bench script is a commented-out snippet that needs the project renamed to run

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> Compared to [zxcvbn](https://hex.pm/packages/zxcvbn) (pure Elixir) package:
>
> — [github.com/svileng/zxcvbn/blob/ecb6d399c66f7d77ea029ddc3531ce23c09e…](https://github.com/svileng/zxcvbn/blob/ecb6d399c66f7d77ea029ddc3531ce23c09e1f8d/README.md)

> Operating System: macOS CPU Information: Intel(R) Core(TM) i7-5557U CPU @ 3.10GHz Number of Available Cores: 4 Available memory: 16 GB Elixir 1.9.2 Erlang 21.0.3
>
> — [github.com/svileng/zxcvbn/blob/ecb6d399c66f7d77ea029ddc3531ce23c09e…](https://github.com/svileng/zxcvbn/blob/ecb6d399c66f7d77ea029ddc3531ce23c09e1f8d/README.md)

> zxcvbn-nif           785.01        1.27 ms    ±26.05%        1.21 ms        2.42 ms zxcvbn-elixir         37.51       26.66 ms    ±15.42%       25.99 ms       50.74 ms
>
> — [github.com/svileng/zxcvbn/blob/ecb6d399c66f7d77ea029ddc3531ce23c09e…](https://github.com/svileng/zxcvbn/blob/ecb6d399c66f7d77ea029ddc3531ce23c09e1f8d/README.md)

> zxcvbn-elixir         37.51 - 20.93x slower +25.38 ms
>
> — [github.com/svileng/zxcvbn/blob/ecb6d399c66f7d77ea029ddc3531ce23c09e…](https://github.com/svileng/zxcvbn/blob/ecb6d399c66f7d77ea029ddc3531ce23c09e1f8d/README.md)

> zxcvbn-nif           3.51 K        0.29 ms    ±68.93%        0.27 ms        0.43 ms zxcvbn-elixir      0.0397 K       25.22 ms    ±12.50%       24.72 ms       43.75 ms
>
> — [github.com/svileng/zxcvbn/blob/ecb6d399c66f7d77ea029ddc3531ce23c09e…](https://github.com/svileng/zxcvbn/blob/ecb6d399c66f7d77ea029ddc3531ce23c09e1f8d/README.md)

> zxcvbn-elixir      0.0397 K - 88.44x slower +24.93 ms
>
> — [github.com/svileng/zxcvbn/blob/ecb6d399c66f7d77ea029ddc3531ce23c09e…](https://github.com/svileng/zxcvbn/blob/ecb6d399c66f7d77ea029ddc3531ce23c09e1f8d/README.md)

> ##### With input Password: elixir nifs are great #####
>
> — [github.com/svileng/zxcvbn/blob/ecb6d399c66f7d77ea029ddc3531ce23c09e…](https://github.com/svileng/zxcvbn/blob/ecb6d399c66f7d77ea029ddc3531ce23c09e1f8d/README.md)

> #     "zxcvbn-elixir" => fn input -> ZXCVBN.zxcvbn(input) end
>
> — [github.com/svileng/zxcvbn/blob/ecb6d399c66f7d77ea029ddc3531ce23c09e…](https://github.com/svileng/zxcvbn/blob/ecb6d399c66f7d77ea029ddc3531ce23c09e1f8d/bench/run.exs)

> ## [1.0.4] - 2021-07-17
>
> — [github.com/svileng/zxcvbn/blob/ecb6d399c66f7d77ea029ddc3531ce23c09e…](https://github.com/svileng/zxcvbn/blob/ecb6d399c66f7d77ea029ddc3531ce23c09e1f8d/CHANGELOG.md)

> #[rustler::nif(schedule = "DirtyCpu", name = "run_nif")]
>
> — [github.com/svileng/zxcvbn/blob/ecb6d399c66f7d77ea029ddc3531ce23c09e…](https://github.com/svileng/zxcvbn/blob/ecb6d399c66f7d77ea029ddc3531ce23c09e1f8d/native/zxcvbn_wrapper/src/lib.rs)

</details>
