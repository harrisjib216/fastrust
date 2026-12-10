# minstant (TSC-based Instant)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Clocks and timers](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟡 stale

> Drop-in std::time::Instant that reads the TSC directly on Linux x86; 2.6x faster than std's Instant::now in a 2022 run, and no faster on other platforms.

| | |
|---|---|
| **Beats** | std::time::Instant::now on Linux x86-64 with the kernel's tsc clocksource (clock_gettime through the vDSO), on CentOS 7 in January 2022; also quanta 0.9 |
| **Claimed result** | Instant::now() on an Intel Xeon E5-2630 v4 under CentOS 7: minstant 10.514 ns vs std 26.924 ns (2.6x) and quanta 0.9 31.628 ns (3.0x); Instant::now plus as_unix_nanos 15.318 ns; Anchor::new 47.243 ns (ratios derived from page data). |
| **Workload** | Criterion microbenchmarks in benches/criterion.rs: one Instant::now() call per iteration for minstant, quanta and std; minstant's Instant::now().as_unix_nanos(&anchor); and Anchor::new(). |
| **Metric** | latency |
| **Hardware** | Intel Xeon E5-2630 v4 @ 2.20GHz |
| **OS** | CentOS 7 |
| **Toolchain** | cargo criterion; rustc not stated |
| **Measured** | 2022-01-06 |
| **Last commit** | 2024-03-01 |
| **Platforms** | TSC only on Linux x86 and x86-64 when the kernel lists tsc among its clocksources; elsewhere falls back to SystemTime (or coarsetime with the fallback-coarse feature); wasm through web-time |
| **Install** | cargo add minstant |
| **Links** | [repository](https://github.com/tikv/minstant) · [documentation](https://docs.rs/minstant) · [benchmark](https://github.com/tikv/minstant/blob/0c5b096db5832c57974e530d00fdde705b6db11d/README.md) |

## Verdict

On Linux x86 with the kernel's TSC clocksource, the only setup where minstant reads the TSC at all, its README measures Instant::now at 10.514 ns against 26.924 ns for std, 2.6x, on a Xeon E5-2630 v4 under CentOS 7, and even now plus conversion to Unix nanoseconds (15.318 ns) beats std. Both read the same counter and minstant skips the vDSO's bookkeeping, so a gain is plausible; an independent 2026 run on an AWS c7i.large found a smaller but real 1.8x (13.96 ns against 24.61 ns). Elsewhere minstant falls back to the system clock and is no faster, as the README says.

**Why tier B:** The author's January 2022 Criterion run (CPU and OS stated, no rustc version) is backed by an independent July 2026 Criterion run on an AWS c7i.large by the tach crate's author, which measured the same Instant::now comparison against std.

## Use it when

- Tracing and metrics on Linux x86-64 servers that take a timestamp on every span or event; it was written for TiKV's minitrace tracing library
- You want a drop-in std::time::Instant replacement with the same API

## Skip it when

- Any platform other than Linux on x86, or a host whose kernel has dropped tsc from its clocksources: minstant falls back to SystemTime, which is no faster and is the wall clock rather than a monotonic one
- Short-lived processes where startup time matters: calibration runs in a constructor before main in every process that links the crate, and takes at least two 10 ms windows

## How it is fast

Instant::now is a bare RDTSC minus a per-process offset; the count is converted to nanoseconds with a cycles-to-nanoseconds factor, calibrated at process start against std's clock, only when a duration is computed. std's Instant::now calls clock_gettime, which with the tsc clocksource runs in the vDSO and reads the same counter, but with an ordering fence, a sequence-lock retry loop and scaling on every call.

## What it costs

- Calibration at process start, in a constructor that runs before main
- The fallback reads SystemTime, the wall clock, so on unsupported platforms intervals can be distorted by clock changes (they saturate at zero instead of going negative)
- The cycle-to-nanosecond factor is fixed at startup and not adjusted by NTP, so long intervals can drift from the OS clock
- Unmaintained since 0.1.7 in February 2024

## Problems with the evidence

- The README's run is from January 2022 on a 2016 Broadwell Xeon under CentOS 7, whose kernel is far older than current vDSO code
- rustc version and flags are not stated
- quanta was measured at 0.9; quanta 0.11 (March 2023) removed a shared atomic from its Instant::now, so the quanta comparison is out of date
- Single-call microbenchmarks; converting to a time value costs extra (15.318 ns for now plus as_unix_nanos), still below std's figure
- Independent run (July 2026, by the author of the competing tach crate; AWS c7i.large Intel Linux, Criterion, minstant 0.1.7): minstant's Instant::now took 13.96 ns per call against 24.61 ns for std::time::Instant and 16.28 ns for quanta 0.12.6, so 1.8x faster than std (derived from page data), a smaller gap than the README's 2.6x on a 2016 Xeon.

## Evidence

<details>
<summary>20 quotes from the sources, checked 2026-12-10</summary>

> Benchmark platform is `Intel(R) Xeon(R) CPU E5-2630 v4 @ 2.20GHz` on CentOS 7.
>
> — [github.com/tikv/minstant/blob/0c5b096db5832c57974e530d00fdde705b6db…](https://github.com/tikv/minstant/blob/0c5b096db5832c57974e530d00fdde705b6db11d/README.md)

> > cargo criterion
>
> — [github.com/tikv/minstant/blob/0c5b096db5832c57974e530d00fdde705b6db…](https://github.com/tikv/minstant/blob/0c5b096db5832c57974e530d00fdde705b6db11d/README.md)

> Instant::now()/minstant             time:   [10.449 ns 10.514 ns 10.619 ns]
>
> — [github.com/tikv/minstant/blob/0c5b096db5832c57974e530d00fdde705b6db…](https://github.com/tikv/minstant/blob/0c5b096db5832c57974e530d00fdde705b6db11d/README.md)

> Instant::now()/quanta               time:   [31.467 ns 31.628 ns 31.822 ns]
>
> — [github.com/tikv/minstant/blob/0c5b096db5832c57974e530d00fdde705b6db…](https://github.com/tikv/minstant/blob/0c5b096db5832c57974e530d00fdde705b6db11d/README.md)

> Instant::now()/std                  time:   [26.831 ns 26.924 ns 27.016 ns]
>
> — [github.com/tikv/minstant/blob/0c5b096db5832c57974e530d00fdde705b6db…](https://github.com/tikv/minstant/blob/0c5b096db5832c57974e530d00fdde705b6db11d/README.md)

> minstant::Anchor::new()             time:   [46.987 ns 47.243 ns 47.498 ns]
>
> — [github.com/tikv/minstant/blob/0c5b096db5832c57974e530d00fdde705b6db…](https://github.com/tikv/minstant/blob/0c5b096db5832c57974e530d00fdde705b6db11d/README.md)

> minstant::Instant::as_unix_nanos()  time:   [15.287 ns 15.318 ns 15.350 ns]
>
> — [github.com/tikv/minstant/blob/0c5b096db5832c57974e530d00fdde705b6db…](https://github.com/tikv/minstant/blob/0c5b096db5832c57974e530d00fdde705b6db11d/README.md)

> quanta = "0.9"
>
> — [github.com/tikv/minstant/blob/0c5b096db5832c57974e530d00fdde705b6db…](https://github.com/tikv/minstant/blob/0c5b096db5832c57974e530d00fdde705b6db11d/Cargo.toml)

> Currently, only the Linux on `x86` or `x86_64` is backed by [TSC](https://en.wikipedia.org/wiki/Time_Stamp_Counter). On other platforms, `minstant` falls back to `std::time`. If TSC is unstable, it will also fall back to `std::time`.
>
> — [github.com/tikv/minstant/blob/0c5b096db5832c57974e530d00fdde705b6db…](https://github.com/tikv/minstant/blob/0c5b096db5832c57974e530d00fdde705b6db11d/README.md)

> read_to_string("/sys/devices/system/clocksource/clocksource0/available_clocksource");
>
> — [github.com/tikv/minstant/blob/0c5b096db5832c57974e530d00fdde705b6db…](https://github.com/tikv/minstant/blob/0c5b096db5832c57974e530d00fdde705b6db11d/src/tsc_now.rs)

> clock_source.map(|s| s.contains("tsc")).unwrap_or(false)
>
> — [github.com/tikv/minstant/blob/0c5b096db5832c57974e530d00fdde705b6db…](https://github.com/tikv/minstant/blob/0c5b096db5832c57974e530d00fdde705b6db11d/src/tsc_now.rs)

> #[ctor::ctor]
>
> — [github.com/tikv/minstant/blob/0c5b096db5832c57974e530d00fdde705b6db…](https://github.com/tikv/minstant/blob/0c5b096db5832c57974e530d00fdde705b6db11d/src/tsc_now.rs)

> if elapsed_nanos > 10_000_000 {
>
> — [github.com/tikv/minstant/blob/0c5b096db5832c57974e530d00fdde705b6db…](https://github.com/tikv/minstant/blob/0c5b096db5832c57974e530d00fdde705b6db11d/src/tsc_now.rs)

> unsafe { _rdtsc() }
>
> — [github.com/tikv/minstant/blob/0c5b096db5832c57974e530d00fdde705b6db…](https://github.com/tikv/minstant/blob/0c5b096db5832c57974e530d00fdde705b6db11d/src/tsc_now.rs)

> as to make sure that the time spent on `minstant` is constant, we link the calibration into application's
>
> — [github.com/tikv/minstant/blob/0c5b096db5832c57974e530d00fdde705b6db…](https://github.com/tikv/minstant/blob/0c5b096db5832c57974e530d00fdde705b6db11d/src/lib.rs)

> web_time::SystemTime::now()
>
> — [github.com/tikv/minstant/blob/0c5b096db5832c57974e530d00fdde705b6db…](https://github.com/tikv/minstant/blob/0c5b096db5832c57974e530d00fdde705b6db11d/src/lib.rs)

> The audited references are `quanta 0.12.6`, `fastant 0.1.11`, `minstant 0.1.7`, and `std::time::Instant`; eligibility is platform- and contract-specific.
>
> — [raw.githubusercontent.com/spence/tach/ff24381cd9936b0fc388188902b50…](https://raw.githubusercontent.com/spence/tach/ff24381cd9936b0fc388188902b50957f496b7cf/BENCHMARKS.md)

> | AWS Intel Linux | **13.94 / 28.78** | minstant 13.96, fastant 13.98 | 24.61 | material tie; beats quanta 16.28 |
>
> — [raw.githubusercontent.com/spence/tach/ff24381cd9936b0fc388188902b50…](https://raw.githubusercontent.com/spence/tach/ff24381cd9936b0fc388188902b50957f496b7cf/BENCHMARKS.md)

> Every value below is nanoseconds per call; lower is better.
>
> — [raw.githubusercontent.com/spence/tach/ff24381cd9936b0fc388188902b50…](https://raw.githubusercontent.com/spence/tach/ff24381cd9936b0fc388188902b50957f496b7cf/BENCHMARKS.md)

> | AWS Intel Linux | `c7i.large` | `x86_64-unknown-linux-gnu` | Criterion |
>
> — [raw.githubusercontent.com/spence/tach/ff24381cd9936b0fc388188902b50…](https://raw.githubusercontent.com/spence/tach/ff24381cd9936b0fc388188902b50957f496b7cf/BENCHMARKS.md)

</details>
