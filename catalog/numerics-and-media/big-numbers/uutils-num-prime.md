# num-prime (primality testing and factorization)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Big integers and decimals](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Number-theory crate whose u64 primality test ran about 24x faster than primal-check and factorization 3.8x faster than number-theory, but 2.5x to 4.5x slower than glass_pumpkin on big integers.

| | |
|---|---|
| **Beats** | primal-check's Miller-Rabin for u64; glass_pumpkin for big-integer primality and prime generation; number-theory |
| **Claimed result** | u64 primality: 756.01 us vs 17.932 ms for primal-check and 1.1586 ms for number-theory. u64 factorization: 9.9713 ms vs 38.307 ms for number-theory. 256-bit prime generation: 1.5778 ms vs 2.4890 ms for glass_pumpkin. Slower on big integers: u256 primality 848.85 us vs 337.31 us and u2048 26.424 ms vs 5.8078 ms for glass_pumpkin. About 24x, 1.5x, 3.8x and 1.6x faster, then 2.5x and 4.5x slower (ratios derived from page data). |
| **Workload** | u64 primality: every 101st integer below 1,000,000 and from 8,000,000,000 to 8,001,000,000 (mostly composites); u64 factorization: every 501st integer over the same ranges; big integers: 32 random 256-bit and 8 random 2048-bit numbers; prime generation of 256-bit primes. |
| **Metric** | time per batch (criterion mean) |
| **Hardware** | AMD Ryzen 7 4700U laptop |
| **Measured** | 2022-04 |
| **Last commit** | 2026-11-28 |
| **Platforms** | Any Rust target; big-integer support behind the big-int feature (num-bigint) |
| **Install** | cargo add num-prime |
| **Links** | [repository](https://github.com/uutils/num-prime) · [documentation](https://docs.rs/num-prime) · [benchmark](https://github.com/uutils/num-prime/blob/0b1c0d482dcdb897a131550a0c5dca6b5e6d2d5c/PERFORMANCE.md) |

## Verdict

On u64 it is far ahead: about 24x faster than primal-check and 1.5x faster than number-theory at primality, and 3.8x faster than number-theory at factorization. It generates 256-bit primes about 1.6x faster than glass_pumpkin. But on random 256-bit and 2048-bit integers its primality check was 2.5x and 4.5x slower than glass_pumpkin, so the win is for machine-word inputs only.

**Why tier C:** First-party criterion run of public benchmark code in bench/, on a named laptop CPU (Ryzen 4700U), with no rustc version or flags; numbers from April 2022 (num-prime 0.3.1).

## Use it when

- Testing or factoring many u64 values, such as in a coreutils-style factor tool, where the wheel and tables pay off
- You want one crate for primality, factorization, prime generation and related number-theory functions on both machine integers and num-bigint values

## Skip it when

- Testing large random integers (256 bits and up) or safe primes: glass_pumpkin was 2.5x to 4.5x faster in the same run
- You only need a u64 primality check in a dependency-light crate: primal-check is tiny, and the u64 gap here comes largely from the input set being mostly composite

## How it is fast

is_prime64 rejects even numbers, looks small values up in a prime table, and filters the rest through a wheel table of residues coprime to the wheel size before running a deterministic Miller-Rabin test with fixed witness sets (hashed witnesses for 64-bit inputs), so most composites never reach modular exponentiation. Factorization reuses the same tables, then Pollard's rho with Brent's cycle detection and SQUFOF.

## What it costs

- Precomputed tables add binary size (more with the big-table feature)
- Big-integer paths go through num-bigint, which is slower than glass_pumpkin's specialized code

## Problems with the evidence

- Numbers are from num-prime 0.3.1 in April 2022; the crate is now 0.7.0 and the comparison has not been re-run in PERFORMANCE.md
- The u64 workload is dominated by composites, which num-prime's wheel rejects before Miller-Rabin while primal-check's miller_rabin runs the full test
- The number-theory crate is no longer a dependency of the bench, so its rows cannot be reproduced from the current code
- The 2026 bench drops num-primes because its Miller-Rabin marks some primes as composite; the remaining baselines were not re-measured

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-08</summary>

> The following benchmark results are produced by criterion (the code is under `bench/`) on my Laptop (Ryzen 4700U).
>
> — [github.com/uutils/num-prime/blob/0b1c0d482dcdb897a131550a0c5dca6b5e…](https://github.com/uutils/num-prime/blob/0b1c0d482dcdb897a131550a0c5dca6b5e6d2d5c/PERFORMANCE.md)

> primality check (u64)/num-prime (this crate) time: [750.96 us 756.01 us 763.51 us]
>
> — [github.com/uutils/num-prime/blob/0b1c0d482dcdb897a131550a0c5dca6b5e…](https://github.com/uutils/num-prime/blob/0b1c0d482dcdb897a131550a0c5dca6b5e6d2d5c/PERFORMANCE.md)

> primality check (u64)/number-theory time: [1.1550 ms 1.1586 ms 1.1624 ms]
>
> — [github.com/uutils/num-prime/blob/0b1c0d482dcdb897a131550a0c5dca6b5e…](https://github.com/uutils/num-prime/blob/0b1c0d482dcdb897a131550a0c5dca6b5e6d2d5c/PERFORMANCE.md)

> primality check (u64)/primal-check time: [17.693 ms 17.932 ms 18.215 ms]
>
> — [github.com/uutils/num-prime/blob/0b1c0d482dcdb897a131550a0c5dca6b5e…](https://github.com/uutils/num-prime/blob/0b1c0d482dcdb897a131550a0c5dca6b5e6d2d5c/PERFORMANCE.md)

> primality check (u256)/num-prime (this crate) time: [828.72 us 848.85 us 871.09 us]
>
> — [github.com/uutils/num-prime/blob/0b1c0d482dcdb897a131550a0c5dca6b5e…](https://github.com/uutils/num-prime/blob/0b1c0d482dcdb897a131550a0c5dca6b5e6d2d5c/PERFORMANCE.md)

> primality check (u256)/glass_pumpkin time: [332.27 us 337.31 us 344.24 us]
>
> — [github.com/uutils/num-prime/blob/0b1c0d482dcdb897a131550a0c5dca6b5e…](https://github.com/uutils/num-prime/blob/0b1c0d482dcdb897a131550a0c5dca6b5e6d2d5c/PERFORMANCE.md)

> primality check (u2048)/num-prime (this crate) time: [26.156 ms 26.424 ms 26.757 ms]
>
> — [github.com/uutils/num-prime/blob/0b1c0d482dcdb897a131550a0c5dca6b5e…](https://github.com/uutils/num-prime/blob/0b1c0d482dcdb897a131550a0c5dca6b5e6d2d5c/PERFORMANCE.md)

> primality check (u2048)/glass_pumpkin time: [5.7849 ms 5.8078 ms 5.8308 ms]
>
> — [github.com/uutils/num-prime/blob/0b1c0d482dcdb897a131550a0c5dca6b5e…](https://github.com/uutils/num-prime/blob/0b1c0d482dcdb897a131550a0c5dca6b5e6d2d5c/PERFORMANCE.md)

> factorize (u64)/num-prime (this crate) time: [9.8809 ms 9.9713 ms 10.071 ms]
>
> — [github.com/uutils/num-prime/blob/0b1c0d482dcdb897a131550a0c5dca6b5e…](https://github.com/uutils/num-prime/blob/0b1c0d482dcdb897a131550a0c5dca6b5e6d2d5c/PERFORMANCE.md)

> factorize (u64)/number-theory time: [38.202 ms 38.307 ms 38.417 ms]
>
> — [github.com/uutils/num-prime/blob/0b1c0d482dcdb897a131550a0c5dca6b5e…](https://github.com/uutils/num-prime/blob/0b1c0d482dcdb897a131550a0c5dca6b5e6d2d5c/PERFORMANCE.md)

> prime generation (256 bits)/num-prime (this crate) time: [1.5424 ms 1.5778 ms 1.6093 ms]
>
> — [github.com/uutils/num-prime/blob/0b1c0d482dcdb897a131550a0c5dca6b5e…](https://github.com/uutils/num-prime/blob/0b1c0d482dcdb897a131550a0c5dca6b5e6d2d5c/PERFORMANCE.md)

> prime generation (256 bits)/glass_pumpkin time: [2.3650 ms 2.4890 ms 2.6202 ms]
>
> — [github.com/uutils/num-prime/blob/0b1c0d482dcdb897a131550a0c5dca6b5e…](https://github.com/uutils/num-prime/blob/0b1c0d482dcdb897a131550a0c5dca6b5e6d2d5c/PERFORMANCE.md)

> most functions are decently optimized with pre-computed tables
>
> — [github.com/uutils/num-prime/blob/0b1c0d482dcdb897a131550a0c5dca6b5e…](https://github.com/uutils/num-prime/blob/0b1c0d482dcdb897a131550a0c5dca6b5e6d2d5c/README.md)

</details>
