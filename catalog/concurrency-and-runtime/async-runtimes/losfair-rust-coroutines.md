# rust-coroutines (coroutines crate: stackful coroutines with libc syscall hooks)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Async runtimes](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust with a C runtime library` · `LGPL-3.0` · 🔴 abandoned

> Stackful coroutines that hook blocking libc calls so std::net code runs as green threads; in its own 2018 benchmark it matched futures/tokio, 1.6x faster than a thread per connection.

| | |
|---|---|
| **Beats** | futures 0.1 on tokio-core, and one OS thread per connection (std::thread), in corona's TCP echo benchmark (2018); may and corona in the same run |
| **Claimed result** | ns/iter: coroutines 26,673,276; coroutines_many 26,744,986; futures 30,695,434; futures_many 24,750,719; async_many 24,347,067; may 27,553,510; corona 38,565,408; threads 42,440,270. coroutines vs futures 1.15x faster, vs threads 1.59x faster, vs may 1.03x faster; coroutines_many vs futures_many 1.08x slower (derived from page data) |
| **Workload** | corona's compare_methods benchmark: 32 client threads open 128 TCP connections to a local echo server and each connection exchanges a 512-byte buffer 4 times; the server is written once per method (thread per connection, futures/tokio-core, futures-await, corona, may, coroutines), and *_many variants run the listener in several threads (SERVER_THREADS, default 2) |
| **Metric** | time (ns/iter) |
| **OS** | Linux x86-64 (only supported platform) |
| **Toolchain** | nightly Rust 2018 (conservative_impl_trait and generators features); version not stated |
| **Measured** | 2018-03 |
| **Last commit** | 2018-03-04 |
| **Platforms** | x86-64 Linux only |
| **Install** | Build core_impl/unblock_hook (make unblock_hook) and link it, then cargo add coroutines |
| **Links** | [repository](https://github.com/losfair/rust-coroutines) · [documentation](https://docs.rs/coroutines) · [benchmark](https://github.com/losfair/rust-coroutines/blob/91f0f29eee04719134f47c02065fb599dfa46056/README.md) |

## Verdict

Its README itself says performance is similar to may and futures with tokio, and its table agrees: on the single-listener echo benchmark coroutines took 26.7 ms against 30.7 ms for futures (1.15x) and 42.4 ms for a thread per connection (1.59x), but with multiple listener threads futures (24.8 ms) and futures-await on tokio-core (24.3 ms) beat it (derived from page data). The gain over Tokio-style code is within the run's noise, the crate is x86-64 Linux only, and it has been untouched since March 2018.

**Why tier C:** First-party libtest run of a public fork of corona's benchmark; no CPU, OS version or rustc version is given, several rows have error bars larger than the mean, and the run is from early 2018.

## Use it when

- Historical interest: porting thread-per-connection std::net code to green threads without rewriting it, on x86-64 Linux

## Skip it when

- Any production use: it is unmaintained since 2018, and Tokio was as fast or faster in its own table
- You use locks, condition variables or thread-locals inside coroutines, which the README lists as not patched
- You are not on x86-64 Linux

## How it is fast

A C runtime library hooks the libc entry points of blocking system calls; inside a coroutine those calls yield to a scheduler instead of blocking the OS thread, so ordinary blocking std code multiplexes thousands of connections over a few threads, avoiding a kernel thread and its context switches per connection.

## What it costs

- Needs a separately built C library (libunblock_hook) at link and run time
- Blocking calls are only hooked for objects created inside a coroutine; others still block the OS thread
- LGPL-3.0

## Problems with the evidence

- Error bars dwarf several means (async_cpus +/- 204,811,182 ns, threads_many +/- 864,916,488 ns), so differences of 10-20% are not significant
- Compared with futures 0.1 and tokio-core from 2018, not with today's Tokio
- In the corona fork, coroutines_cpus runs the same configuration as coroutines_many

## Evidence

<details>
<summary>17 quotes from the sources, checked 2026-12-09</summary>

> The performance of rust-coroutines is similar to most other (stackful/stackless) coroutine libraries in Rust, including [may](https://github.com/Xudong-Huang/may) and [futures](https://github.com/rust-lang-nursery/futures-rs) (with tokio).
>
> — [github.com/losfair/rust-coroutines/blob/91f0f29eee04719134f47c02065…](https://github.com/losfair/rust-coroutines/blob/91f0f29eee04719134f47c02065fb599dfa46056/README.md)

> test async_many                   ... bench:  24,347,067 ns/iter (+/- 1,980,457) test corona                       ... bench:  38,565,408 ns/iter (+/- 1,717,367)
>
> — [github.com/losfair/rust-coroutines/blob/91f0f29eee04719134f47c02065…](https://github.com/losfair/rust-coroutines/blob/91f0f29eee04719134f47c02065fb599dfa46056/README.md)

> test coroutines                   ... bench:  26,673,276 ns/iter (+/- 3,232,604) test coroutines_cpus              ... bench:  27,194,849 ns/iter (+/- 2,787,879) test coroutines_many              ... bench:  26,744,986 ns/iter (+/- 3,161,595) test futures                      ... bench:  30,695,434 ns/iter (+/- 2,447,777)
>
> — [github.com/losfair/rust-coroutines/blob/91f0f29eee04719134f47c02065…](https://github.com/losfair/rust-coroutines/blob/91f0f29eee04719134f47c02065fb599dfa46056/README.md)

> test futures_many                 ... bench:  24,750,719 ns/iter (+/- 1,875,699) test may                          ... bench:  27,553,510 ns/iter (+/- 3,164,095)
>
> — [github.com/losfair/rust-coroutines/blob/91f0f29eee04719134f47c02065…](https://github.com/losfair/rust-coroutines/blob/91f0f29eee04719134f47c02065fb599dfa46056/README.md)

> test threads                      ... bench:  42,440,270 ns/iter (+/- 4,181,660)
>
> — [github.com/losfair/rust-coroutines/blob/91f0f29eee04719134f47c02065…](https://github.com/losfair/rust-coroutines/blob/91f0f29eee04719134f47c02065fb599dfa46056/README.md)

> test async_cpus                   ... bench:  25,660,063 ns/iter (+/- 204,811,182)
>
> — [github.com/losfair/rust-coroutines/blob/91f0f29eee04719134f47c02065…](https://github.com/losfair/rust-coroutines/blob/91f0f29eee04719134f47c02065fb599dfa46056/README.md)

> test threads_many                 ... bench:  40,259,324 ns/iter (+/- 864,916,488)
>
> — [github.com/losfair/rust-coroutines/blob/91f0f29eee04719134f47c02065…](https://github.com/losfair/rust-coroutines/blob/91f0f29eee04719134f47c02065fb599dfa46056/README.md)

> rust-coroutines includes a separate runtime library which provides coroutine scheduling and patches the runtime environment, hooking the entries to blocking system calls in libc.
>
> — [github.com/losfair/rust-coroutines/blob/91f0f29eee04719134f47c02065…](https://github.com/losfair/rust-coroutines/blob/91f0f29eee04719134f47c02065fb599dfa46056/README.md)

> Only x86-64 Linux is supported at the moment.
>
> — [github.com/losfair/rust-coroutines/blob/91f0f29eee04719134f47c02065…](https://github.com/losfair/rust-coroutines/blob/91f0f29eee04719134f47c02065fb599dfa46056/README.md)

> Synchronization primitives are not patched yet and will block the current execution unit while waiting for something to be available
>
> — [github.com/losfair/rust-coroutines/blob/91f0f29eee04719134f47c02065…](https://github.com/losfair/rust-coroutines/blob/91f0f29eee04719134f47c02065fb599dfa46056/README.md)

> The client opens `PARALLEL` connections to the server, then `EXCHANGES` times sends a buffer of //! data through each of the connection and expects an answer back.
>
> — [github.com/losfair/corona/blob/9fdfd9aa4bae345897d60574fb01ec0f1dea…](https://github.com/losfair/corona/blob/9fdfd9aa4bae345897d60574fb01ec0f1dead286/benchmarks/benches/compare_methods.rs)

> static ref PARALLEL: usize = get_var("PARALLEL", 128);
>
> — [github.com/losfair/corona/blob/9fdfd9aa4bae345897d60574fb01ec0f1dea…](https://github.com/losfair/corona/blob/9fdfd9aa4bae345897d60574fb01ec0f1dead286/benchmarks/benches/compare_methods.rs)

> static ref EXCHANGES: usize = get_var("EXCHANGES", 4);
>
> — [github.com/losfair/corona/blob/9fdfd9aa4bae345897d60574fb01ec0f1dea…](https://github.com/losfair/corona/blob/9fdfd9aa4bae345897d60574fb01ec0f1dead286/benchmarks/benches/compare_methods.rs)

> static ref CLIENT_THREADS: usize = get_var("CLIENT_THREADS", 32);
>
> — [github.com/losfair/corona/blob/9fdfd9aa4bae345897d60574fb01ec0f1dea…](https://github.com/losfair/corona/blob/9fdfd9aa4bae345897d60574fb01ec0f1dead286/benchmarks/benches/compare_methods.rs)

> static ref SERVER_THREADS: usize = get_var("SERVER_THREADS", 2);
>
> — [github.com/losfair/corona/blob/9fdfd9aa4bae345897d60574fb01ec0f1dea…](https://github.com/losfair/corona/blob/9fdfd9aa4bae345897d60574fb01ec0f1dead286/benchmarks/benches/compare_methods.rs)

> const BUF_SIZE: usize = 512;
>
> — [github.com/losfair/corona/blob/9fdfd9aa4bae345897d60574fb01ec0f1dea…](https://github.com/losfair/corona/blob/9fdfd9aa4bae345897d60574fb01ec0f1dead286/benchmarks/benches/compare_methods.rs)

> fn coroutines_cpus(b: &mut Bencher) {     bench(b, *SERVER_THREADS, run_coroutines);
>
> — [github.com/losfair/corona/blob/9fdfd9aa4bae345897d60574fb01ec0f1dea…](https://github.com/losfair/corona/blob/9fdfd9aa4bae345897d60574fb01ec0f1dead286/benchmarks/benches/compare_methods.rs)

</details>
