# quanta (TSC-based clock)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Clocks and timers](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> TSC-based clock with mockable time and a cached 'recent' time under 2 ns; its 100x lead over Instant::now was measured where the OS clock was unusually slow.

| | |
|---|---|
| **Beats** | std::time::Instant::now (clock_gettime(CLOCK_MONOTONIC) on Linux), measured on a machine where it cost about 1.1 µs per call, far above the 27 ns minstant's authors measured for it on Linux with the TSC clocksource |
| **Claimed result** | quanta's run on an AMD Ryzen 7 4800HS (OS not stated): std Instant::now 1110.8 ns vs quanta Instant::now 9.7 ns and Clock::now 9.1 ns (about 115x); start/end pair and delta 2.2 µs vs 18.4 ns with Clock::now and 18.2 ns with Clock::raw; Clock::recent 1.7 ns and Instant::recent 1.5 ns. With 12 threads calling now() at once: std 1395.2 ns vs quanta 22.7 ns (about 61x). The README claims only parity: Clock::now is on par with Instant::now, if not better. minstant's run (Intel Xeon E5-2630 v4, CentOS 7, quanta 0.9): quanta 31.628 ns vs std 26.924 ns (ratios derived from page data). |
| **Workload** | Criterion microbenchmarks in benches/timing.rs and benches/contention.rs: one call to std's Instant::now, quanta's Instant::now, Clock::now, Clock::raw or Clock::recent per iteration; a start/end pair with the delta computed; and 1 to 12 threads calling now() in a loop, timed by the slowest thread. |
| **Metric** | latency |
| **Hardware** | AMD Ryzen 7 4800HS (the notes link to the wikichip page for a Ryzen 9 3900) |
| **Toolchain** | cargo bench with criterion, compared with critcmp; rustc not stated (rust-toolchain.toml pins only stable) |
| **Measured** | 2023-03-22 |
| **Last commit** | 2026-09-27 |
| **Platforms** | Linux, Windows and macOS; reads the TSC on x86-64 CPUs with invariant TSC and RDTSCP and the system counter on AArch64 (not iOS), otherwise the OS monotonic clock; WASM supported |
| **Install** | cargo add quanta |
| **Links** | [repository](https://github.com/metrics-rs/quanta) · [documentation](https://docs.rs/quanta) · [benchmark](https://github.com/metrics-rs/quanta/blob/1e2505d0457ed394ab3c89187cee53b951536726/benches/README.md) |

## Verdict

quanta's benchmark notes put Instant::now at 9.7 ns against 1110.8 ns for std on a Ryzen 7 4800HS, over 100x, but a 1.1 µs std call means that machine's OS clock was not reading the TSC through the vDSO; the README itself claims only that Clock::now is on par with Instant::now, if not better. The one independent microbenchmark, by the authors of the competing minstant on Linux with a TSC clocksource, had quanta 0.9 slower than std (31.6 vs 26.9 ns); 0.11 later removed a shared atomic update from Instant::now, and nobody has published a like-for-like run since. The clear wins are hosts with a slow OS clock and the cached Clock::recent at under 2 ns.

**Why tier B:** quanta's own criterion results name the CPU but no OS or rustc version, and minstant's competing microbenchmark predates quanta 0.11. The porin rate limiter's author, who is not a competitor, has since timed quanta 0.12's Clock::now against std's Instant inside a limiter hit on a stated CPU.

## Use it when

- Hot paths that timestamp every event (metrics, tracing, rate limiting) on hosts or VMs where Instant::now is measurably slow; check it on your machine first
- Slightly stale timestamps are acceptable: Clock::recent with the upkeep thread took 1.5 to 1.7 ns in the author's run
- Tests need mocked, controllable time

## Skip it when

- Bare-metal Linux with the tsc clocksource, where std's vDSO path reads the same counter and the only independent run found quanta 0.9 slower than std
- Machines where the kernel has marked the TSC unstable (some multi-socket boards, VMs): quanta checks only CPUID for an invariant TSC, not the kernel's verdict, so it reads a counter the OS declined to trust
- Durations that must include time spent in system suspend

## How it is fast

Clock::now executes RDTSC (CNTVCT_EL0 on AArch64) and scales the count to nanoseconds with a multiply and a power-of-two shift calibrated once against the OS clock: no system call, no sequence lock, no ordering fence. On Linux with the tsc clocksource, std's Instant::now is served by clock_gettime in the vDSO, which reads the same counter, so the saving is a few nanoseconds of bookkeeping. Where the kernel has rejected the TSC and uses a slower clocksource, or a hypervisor makes the clock expensive, clock_gettime costs far more and quanta's lead is large. Clock::recent reads a global atomic that an upkeep thread refreshes on an interval.

## What it costs

- Creating the first Clock blocks for calibration: up to 200 ms, usually 10 to 20 ms per the docs
- TSC time can drift from the OS clock, raw values may time warp, and CPU hotplug behavior is undefined, per the docs
- Clock::recent needs an upkeep thread and returns 0 until it is started
- Does not count time spent in system suspend

## Problems with the evidence

- First-party numbers from March 2023 (quanta 0.11), with no OS or rustc version stated; the CPU link in the notes points at a different processor's page
- 1110.8 ns for std's Instant::now is about 40 times the 26.924 ns minstant's authors measured on Linux with the vDSO, which suggests the benchmark machine was not using the TSC clocksource; the 100x figure measures that machine's OS clock, not a typical Linux host
- The README's own claim is only parity with Instant::now
- The only independent microbenchmark is by minstant's authors (a competing crate) in January 2022, on quanta 0.9, before 0.11 removed a shared atomic max from Instant::now; it has not been rerun
- Single-call microbenchmarks
- The porin rate limiter's author, who ships both clocks and does not compete with quanta, measured one in-memory limiter hit in late 2026 on one core of an i7-13700H (OS and rustc not stated): 59 ns with quanta 0.12's Clock::now against 70 ns with std's Instant::elapsed at 1,000 keys, and 75 against 86 ns at 100,000 keys, about 11 ns saved per call rather than a 100x gap (derived from page data).

## Evidence

<details>
<summary>33 quotes from the sources, checked 2026-12-10</summary>

> `quanta` sits neck-and-neck with native OS time facilities: the cost of `Clock::now` is on par `Instant::now` from the stdlib, if not better.
>
> — [github.com/metrics-rs/quanta/blob/1e2505d0457ed394ab3c89187cee53b95…](https://github.com/metrics-rs/quanta/blob/1e2505d0457ed394ab3c89187cee53b951536726/README.md)

> Benchmarks were performed on an [AMD Ryzen 7 4800HS CPU](https://en.wikichip.org/wiki/amd/ryzen_9/3900).
>
> — [github.com/metrics-rs/quanta/blob/1e2505d0457ed394ab3c89187cee53b95…](https://github.com/metrics-rs/quanta/blob/1e2505d0457ed394ab3c89187cee53b951536726/benches/README.md)

> $ cargo bench --bench <name>
>
> — [github.com/metrics-rs/quanta/blob/1e2505d0457ed394ab3c89187cee53b95…](https://github.com/metrics-rs/quanta/blob/1e2505d0457ed394ab3c89187cee53b951536726/benches/README.md)

> quanta/quanta_instant_now       1.00      9.7±0.01ns
>
> — [github.com/metrics-rs/quanta/blob/1e2505d0457ed394ab3c89187cee53b95…](https://github.com/metrics-rs/quanta/blob/1e2505d0457ed394ab3c89187cee53b951536726/benches/README.md)

> quanta/quanta_instant_recent    1.00      1.5±0.10ns
>
> — [github.com/metrics-rs/quanta/blob/1e2505d0457ed394ab3c89187cee53b95…](https://github.com/metrics-rs/quanta/blob/1e2505d0457ed394ab3c89187cee53b951536726/benches/README.md)

> quanta/quanta_now               1.00      9.1±0.65ns
>
> — [github.com/metrics-rs/quanta/blob/1e2505d0457ed394ab3c89187cee53b95…](https://github.com/metrics-rs/quanta/blob/1e2505d0457ed394ab3c89187cee53b951536726/benches/README.md)

> quanta/quanta_now_delta         1.00     18.4±0.04ns
>
> — [github.com/metrics-rs/quanta/blob/1e2505d0457ed394ab3c89187cee53b95…](https://github.com/metrics-rs/quanta/blob/1e2505d0457ed394ab3c89187cee53b951536726/benches/README.md)

> quanta/quanta_raw_delta         1.00     18.2±0.03ns
>
> — [github.com/metrics-rs/quanta/blob/1e2505d0457ed394ab3c89187cee53b95…](https://github.com/metrics-rs/quanta/blob/1e2505d0457ed394ab3c89187cee53b951536726/benches/README.md)

> quanta/quanta_recent            1.00      1.7±0.00ns
>
> — [github.com/metrics-rs/quanta/blob/1e2505d0457ed394ab3c89187cee53b95…](https://github.com/metrics-rs/quanta/blob/1e2505d0457ed394ab3c89187cee53b951536726/benches/README.md)

> stdlib/instant_delta            1.00      2.2±0.09µs
>
> — [github.com/metrics-rs/quanta/blob/1e2505d0457ed394ab3c89187cee53b95…](https://github.com/metrics-rs/quanta/blob/1e2505d0457ed394ab3c89187cee53b951536726/benches/README.md)

> stdlib/instant_now              1.00  1110.8±48.42ns
>
> — [github.com/metrics-rs/quanta/blob/1e2505d0457ed394ab3c89187cee53b95…](https://github.com/metrics-rs/quanta/blob/1e2505d0457ed394ab3c89187cee53b951536726/benches/README.md)

> quanta/now/12                   1.00     22.7±4.48ns
>
> — [github.com/metrics-rs/quanta/blob/1e2505d0457ed394ab3c89187cee53b95…](https://github.com/metrics-rs/quanta/blob/1e2505d0457ed394ab3c89187cee53b951536726/benches/README.md)

> stdlib/now/12                   1.00  1395.2±60.53ns
>
> — [github.com/metrics-rs/quanta/blob/1e2505d0457ed394ab3c89187cee53b95…](https://github.com/metrics-rs/quanta/blob/1e2505d0457ed394ab3c89187cee53b951536726/benches/README.md)

> quanta/now/1                    1.00     10.6±3.50ns
>
> — [github.com/metrics-rs/quanta/blob/1e2505d0457ed394ab3c89187cee53b95…](https://github.com/metrics-rs/quanta/blob/1e2505d0457ed394ab3c89187cee53b951536726/benches/README.md)

> stdlib/now/1                    1.00  1187.1±138.65ns
>
> — [github.com/metrics-rs/quanta/blob/1e2505d0457ed394ab3c89187cee53b95…](https://github.com/metrics-rs/quanta/blob/1e2505d0457ed394ab3c89187cee53b951536726/benches/README.md)

> ## [0.11.0] - 2023-03-24
>
> — [github.com/metrics-rs/quanta/blob/1e2505d0457ed394ab3c89187cee53b95…](https://github.com/metrics-rs/quanta/blob/1e2505d0457ed394ab3c89187cee53b951536726/CHANGELOG.md)

> - Performance of `Instant::now` under high contention has been improved. ([#82])
>
> — [github.com/metrics-rs/quanta/blob/1e2505d0457ed394ab3c89187cee53b95…](https://github.com/metrics-rs/quanta/blob/1e2505d0457ed394ab3c89187cee53b951536726/CHANGELOG.md)

> `Clock::recent`. This interface can be 4-10x faster than directly calling `Clock::now`, even when TSC support is
>
> — [github.com/metrics-rs/quanta/blob/1e2505d0457ed394ab3c89187cee53b95…](https://github.com/metrics-rs/quanta/blob/1e2505d0457ed394ab3c89187cee53b951536726/src/lib.rs)

> to 200ms overall. In practice, `quanta` will reach a stable calibration quickly (usually 10-20ms, if not less) and
>
> — [github.com/metrics-rs/quanta/blob/1e2505d0457ed394ab3c89187cee53b95…](https://github.com/metrics-rs/quanta/blob/1e2505d0457ed394ab3c89187cee53b951536726/src/lib.rs)

> - raw values may time warp
>
> — [github.com/metrics-rs/quanta/blob/1e2505d0457ed394ab3c89187cee53b95…](https://github.com/metrics-rs/quanta/blob/1e2505d0457ed394ab3c89187cee53b951536726/src/lib.rs)

> Another important caveat is that `quanta` does not track time across system suspends.
>
> — [github.com/metrics-rs/quanta/blob/1e2505d0457ed394ab3c89187cee53b95…](https://github.com/metrics-rs/quanta/blob/1e2505d0457ed394ab3c89187cee53b951536726/src/lib.rs)

> If the upkeep thread has not been started, the return value will be `0`.
>
> — [github.com/metrics-rs/quanta/blob/1e2505d0457ed394ab3c89187cee53b95…](https://github.com/metrics-rs/quanta/blob/1e2505d0457ed394ab3c89187cee53b951536726/src/lib.rs)

> has_invariant_tsc && has_rdtscp
>
> — [github.com/metrics-rs/quanta/blob/1e2505d0457ed394ab3c89187cee53b95…](https://github.com/metrics-rs/quanta/blob/1e2505d0457ed394ab3c89187cee53b951536726/src/detection.rs)

> unsafe { ::core::arch::x86_64::_rdtsc() }
>
> — [github.com/metrics-rs/quanta/blob/1e2505d0457ed394ab3c89187cee53b95…](https://github.com/metrics-rs/quanta/blob/1e2505d0457ed394ab3c89187cee53b951536726/src/clocks/counter.rs)

> Benchmark platform is `Intel(R) Xeon(R) CPU E5-2630 v4 @ 2.20GHz` on CentOS 7.
>
> — [github.com/tikv/minstant/blob/0c5b096db5832c57974e530d00fdde705b6db…](https://github.com/tikv/minstant/blob/0c5b096db5832c57974e530d00fdde705b6db11d/README.md)

> Instant::now()/quanta               time:   [31.467 ns 31.628 ns 31.822 ns]
>
> — [github.com/tikv/minstant/blob/0c5b096db5832c57974e530d00fdde705b6db…](https://github.com/tikv/minstant/blob/0c5b096db5832c57974e530d00fdde705b6db11d/README.md)

> Instant::now()/std                  time:   [26.831 ns 26.924 ns 27.016 ns]
>
> — [github.com/tikv/minstant/blob/0c5b096db5832c57974e530d00fdde705b6db…](https://github.com/tikv/minstant/blob/0c5b096db5832c57974e530d00fdde705b6db11d/README.md)

> quanta = "0.9"
>
> — [github.com/tikv/minstant/blob/0c5b096db5832c57974e530d00fdde705b6db…](https://github.com/tikv/minstant/blob/0c5b096db5832c57974e530d00fdde705b6db11d/Cargo.toml)

> One `hit` on the memory store, on one core of an i7-13700H, from `cargo bench --bench compare --features memory,quanta`:
>
> — [github.com/YabetsZ/porin/blob/6a33e8e38de671165bbe47646cc50c4b1a654…](https://github.com/YabetsZ/porin/blob/6a33e8e38de671165bbe47646cc50c4b1a6545d7/README.md)

> | `QuantaClock` | 59 ns | 75 ns | | system clock | 70 ns | 86 ns |
>
> — [github.com/YabetsZ/porin/blob/6a33e8e38de671165bbe47646cc50c4b1a654…](https://github.com/YabetsZ/porin/blob/6a33e8e38de671165bbe47646cc50c4b1a6545d7/README.md)

> impl Clock for MonotonicClock {     fn now(&self) -> Timestamp {         Timestamp(saturating_nanos(self.origin.elapsed()))
>
> — [github.com/YabetsZ/porin/blob/6a33e8e38de671165bbe47646cc50c4b1a654…](https://github.com/YabetsZ/porin/blob/6a33e8e38de671165bbe47646cc50c4b1a6545d7/src/clock.rs)

> self.clock.now().saturating_duration_since(self.origin),
>
> — [github.com/YabetsZ/porin/blob/6a33e8e38de671165bbe47646cc50c4b1a654…](https://github.com/YabetsZ/porin/blob/6a33e8e38de671165bbe47646cc50c4b1a6545d7/src/clock.rs)

> quanta = { version = "0.12.6", optional = true }
>
> — [github.com/YabetsZ/porin/blob/6a33e8e38de671165bbe47646cc50c4b1a654…](https://github.com/YabetsZ/porin/blob/6a33e8e38de671165bbe47646cc50c4b1a6545d7/Cargo.toml)

</details>
