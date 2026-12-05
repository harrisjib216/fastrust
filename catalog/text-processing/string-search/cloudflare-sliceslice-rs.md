# sliceslice (SIMD single-substring search)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [String and byte search](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> SIMD yes/no substring search; about 3.8x faster than current std across rebar's benchmarks, but memchr::memmem is as fast or faster and also returns offsets.

| | |
|---|---|
| **Beats** | std str::find / String::find (Two-Way plus the SSE2 short-needle path) on rustc 1.99.0-nightly; the README measured Rust 1.46.0 |
| **Claimed result** | README (sliceslice 0.2.0 against std 1.46.0 String::find, Intel Core i7-6700): short haystack 79.416 ms vs 335.56 ms, long haystack 35.181 ms vs 345.01 ms. memchr's rebar record (prebuilt searchers, sliceslice 0.4.3, std 1.99.0-nightly, memchr 2.8.3): rust-library-never-fn-strength 18.17us vs 758.33us for std; defeat-simple-vector-freq-alphabet 202.52us vs 12.91us for std (slower); sliceslice/short 16.13ms vs 6.20ms and sliceslice/i386 10.33ms vs 8.57ms for memchr::memmem (slower). About 4.2x and 9.8x faster than std 1.46 in the README; geometric mean about 3.8x faster than current std over the 38 rebar benchmarks both ran, and about 1.1x slower than memchr::memmem over 42 (derived from page data) |
| **Workload** | README: the i386 benchmark, searching for each of a list of English words in a short and a long haystack. rebar: memchr's memmem suite (code, subtitles in English, Russian and Chinese, pathological inputs, and the benchmarks lifted from sliceslice), restricted to those sliceslice can run because it only reports whether a match exists. |
| **Metric** | time (median per iteration) |
| **Hardware** | x86_64, CPU model not stated (rebar record); Intel Core i7-6700 @ 3.40GHz, 16GB RAM (README run) |
| **OS** | Ubuntu 20.04.1 LTS (README run); not stated for the rebar record |
| **Toolchain** | rebar: std side rustc 1.99.0-nightly (1a833e165); sliceslice engine built with lto = "fat", codegen-units = 1. README: Rust 1.46.0, gcc 9.3.0 |
| **Measured** | 2026-07-30 |
| **Last commit** | 2024-09-19 |
| **Platforms** | x86/x86_64 with AVX2 (the caller must check), aarch64 NEON, wasm32 simd128; a portable_simd version behind the nightly stdsimd feature |
| **Install** | cargo add sliceslice |
| **Links** | [repository](https://github.com/cloudflare/sliceslice-rs) · [documentation](https://docs.rs/sliceslice) · [benchmark](https://github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b047d07597/benchmarks/record/x86_64/2026-07-30.csv) |

## Verdict

It still beats std: in memchr's 2026 rebar record sliceslice is faster than a current nightly std on 34 of 38 benchmarks, about 3.8x by geometric mean, though up to 15.7x slower on 3 pathological inputs. But the README's 4.2x-9.8x numbers date from Rust 1.46 in 2020, and memchr::memmem, which most projects already depend on, is slightly faster overall (about 1.1x by geometric mean, 2.6x on sliceslice's own short-haystack benchmark) and returns match offsets, which sliceslice cannot.

**Why tier B:** Independent rebar record from memchr's suite with public engine code and the std toolchain stated, but no CPU model; the first-party README run states hardware and toolchain but dates from sliceslice 0.2.0 and Rust 1.46.0.

## Use it when

- You only need a yes/no containment test for one needle against many haystacks, on CPUs with AVX2 or NEON, and a benchmark on your own data puts it ahead of memchr::memmem; it was 4.6x faster on one rebar input (rust-library-rare-fn-from-str: 4.73us vs 21.94us).

## Skip it when

- You need the match position: sliceslice only answers whether the haystack contains the needle.
- You already depend on memchr directly or through regex: memchr::memmem has a safe API, reports offsets, and is slightly faster by geometric mean.
- Input can be adversarial or highly repetitive: on defeat-simple-vector-freq-alphabet sliceslice took 202.52us against 25.31us for memchr and 12.91us for std.

## How it is fast

It implements Wojciech Muła's 'generic SIMD' substring search: broadcast the needle's first and last bytes, compare both against 16 or 32 haystack positions at once with SSE2/AVX2 (or NEON), AND the two masks, and run a full comparison only where both bytes match. Searchers can be specialized for needle lengths known at compile time. memchr::memmem uses a refinement of the same prefilter that picks the two bytes by rarity and falls back to Two-Way on adversarial input, which is why the two are close on ordinary text and far apart on pathological cases.

## What it costs

- Every constructor and search method is unsafe: the caller must ensure the CPU supports the instructions, as the rebar engine does with is_x86_feature_detected!("avx2").
- Boolean result only; no find-all or position API.
- No release since 0.4.3 in June 2024.

## Problems with the evidence

- The README table dates from 2020 (sliceslice 0.2.0, Rust 1.46.0), before std's SSE2 short-needle path in Rust 1.67; its 'memmem' row is the unrelated memmem 0.1.1 crate, not memchr::memmem.
- The rebar record was produced by memchr's author, a competing implementation, and does not state the CPU; the geometric means and win counts here were computed from the record's medians and are not published by either project.
- rebar only runs sliceslice on benchmarks where each search needs a yes/no answer (at most one match per search), so workloads that iterate over all matches are not represented.
- Many rebar inputs are tiny (20 ns per search), where differences are at the timer's resolution.

## Evidence

<details>
<summary>22 quotes from the sources, checked 2026-12-05</summary>

> A fast implementation of single-pattern substring search using SIMD acceleration, based on the work [presented by Wojciech Muła](http://0x80.pl/articles/simd-strfind.html).
>
> — [github.com/cloudflare/sliceslice-rs/blob/f8d93752d2933496e69a2a291d…](https://github.com/cloudflare/sliceslice-rs/blob/f8d93752d2933496e69a2a291de85b3257cbe809/README.md)

> **Intel Core i7-6700 Processor @ 3.40GHz**, **16GB of RAM**
>
> — [github.com/cloudflare/sliceslice-rs/blob/f8d93752d2933496e69a2a291d…](https://github.com/cloudflare/sliceslice-rs/blob/f8d93752d2933496e69a2a291de85b3257cbe809/README.md)

> running **Ubuntu 20.04.1 LTS**, **gcc 9.3.0** and **Rust 1.46.0**
>
> — [github.com/cloudflare/sliceslice-rs/blob/f8d93752d2933496e69a2a291d…](https://github.com/cloudflare/sliceslice-rs/blob/f8d93752d2933496e69a2a291de85b3257cbe809/README.md)

> | [std](https://doc.rust-lang.org/std/) | 1.46.0 | [`String::find`](https://doc.rust-lang.org/1.46.0/std/string/struct.String.html#method.find) | [335.32 ms 335.56 ms 335.83 ms] | [344.62 ms 345.01 ms 345.52 ms] |
>
> — [github.com/cloudflare/sliceslice-rs/blob/f8d93752d2933496e69a2a291d…](https://github.com/cloudflare/sliceslice-rs/blob/f8d93752d2933496e69a2a291de85b3257cbe809/README.md)

> | **[79.283 ms 79.416 ms 79.596 ms]** | **[35.135 ms 35.181 ms 35.247 ms]** |
>
> — [github.com/cloudflare/sliceslice-rs/blob/f8d93752d2933496e69a2a291d…](https://github.com/cloudflare/sliceslice-rs/blob/f8d93752d2933496e69a2a291de85b3257cbe809/README.md)

> | [memmem](https://github.com/jneem/memmem) | 0.1.1 |
>
> — [github.com/cloudflare/sliceslice-rs/blob/f8d93752d2933496e69a2a291d…](https://github.com/cloudflare/sliceslice-rs/blob/f8d93752d2933496e69a2a291de85b3257cbe809/README.md)

> let searcher = unsafe { DynamicAvx2Searcher::new(b"ipsum".to_owned().into()) };
>
> — [github.com/cloudflare/sliceslice-rs/blob/f8d93752d2933496e69a2a291d…](https://github.com/cloudflare/sliceslice-rs/blob/f8d93752d2933496e69a2a291de85b3257cbe809/README.md)

> Note that this crate only supports "does the haystack match or not." It does
>
> — [github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b04…](https://github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b047d07597/benchmarks/engines.toml)

> sliceslice = "0.4.3"
>
> — [github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b04…](https://github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b047d07597/benchmarks/engines/rust-sliceslice/Cargo.toml)

> lto = "fat"
>
> — [github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b04…](https://github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b047d07597/benchmarks/engines/rust-sliceslice/Cargo.toml)

> is_x86_feature_detected!("avx2"),
>
> — [github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b04…](https://github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b047d07597/benchmarks/engines/rust-sliceslice/main.rs)

> memmem/code/rust-library-never-fn-strength,count,0.1.0 (rev 463d00f318),rust/sliceslice/memmem/prebuilt,0.4.3,,1648109,162545,4.56s,18.17us,60.00ns,18.41us,1.53us,17.39us,539.66us
>
> — [github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b04…](https://github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b047d07597/benchmarks/record/x86_64/2026-07-30.csv)

> memmem/code/rust-library-never-fn-strength,count,0.1.0 (rev 463d00f318),rust/std/memmem/prebuilt,1.99.0-nightly 1a833e165,,1648109,3950,4.50s,758.33us,4.58us,759.45us,6.23us,747.78us,797.48us
>
> — [github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b04…](https://github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b047d07597/benchmarks/record/x86_64/2026-07-30.csv)

> memmem/pathological/defeat-simple-vector-freq-alphabet,count,0.1.0 (rev 463d00f318),rust/memchr/memmem/prebuilt,2.8.3,,720057,117589,4.56s,25.31us,2.35us,25.47us,2.47us,22.62us,47.18us
>
> — [github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b04…](https://github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b047d07597/benchmarks/record/x86_64/2026-07-30.csv)

> memmem/pathological/defeat-simple-vector-freq-alphabet,count,0.1.0 (rev 463d00f318),rust/sliceslice/memmem/prebuilt,0.4.3,,720057,14783,4.50s,202.52us,150.00ns,202.90us,1.11us,197.60us,258.85us
>
> — [github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b04…](https://github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b047d07597/benchmarks/record/x86_64/2026-07-30.csv)

> memmem/pathological/defeat-simple-vector-freq-alphabet,count,0.1.0 (rev 463d00f318),rust/std/memmem/prebuilt,1.99.0-nightly 1a833e165,,720057,231163,4.56s,12.91us,10.00ns,12.94us,270.00ns,12.79us,28.28us
>
> — [github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b04…](https://github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b047d07597/benchmarks/record/x86_64/2026-07-30.csv)

> memmem/sliceslice/short,needles-in-needles,0.1.0 (rev 463d00f318),rust/memchr/memmem/prebuilt,2.8.3,,,484,4.56s,6.20ms,24.23us,6.21ms,46.43us,6.11ms,6.84ms
>
> — [github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b04…](https://github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b047d07597/benchmarks/record/x86_64/2026-07-30.csv)

> memmem/sliceslice/short,needles-in-needles,0.1.0 (rev 463d00f318),rust/sliceslice/memmem/prebuilt,0.4.3,,,186,4.56s,16.13ms,12.28us,16.14ms,70.79us,15.81ms,16.93ms
>
> — [github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b04…](https://github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b047d07597/benchmarks/record/x86_64/2026-07-30.csv)

> memmem/sliceslice/i386,needles-in-haystack,0.1.0 (rev 463d00f318),rust/memchr/memmem/prebuilt,2.8.3,,806771,339,4.56s,8.57ms,86.25us,8.86ms,531.68us,8.47ms,10.31ms
>
> — [github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b04…](https://github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b047d07597/benchmarks/record/x86_64/2026-07-30.csv)

> memmem/sliceslice/i386,needles-in-haystack,0.1.0 (rev 463d00f318),rust/sliceslice/memmem/prebuilt,0.4.3,,806771,290,4.56s,10.33ms,8.50us,10.37ms,72.50us,10.31ms,10.67ms
>
> — [github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b04…](https://github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b047d07597/benchmarks/record/x86_64/2026-07-30.csv)

> memmem/code/rust-library-rare-fn-from-str,count,0.1.0 (rev 463d00f318),rust/memchr/memmem/prebuilt,2.8.3,,1648109,136063,4.56s,21.94us,100.00ns,22.00us,1.67us,21.21us,625.61us
>
> — [github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b04…](https://github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b047d07597/benchmarks/record/x86_64/2026-07-30.csv)

> memmem/code/rust-library-rare-fn-from-str,count,0.1.0 (rev 463d00f318),rust/sliceslice/memmem/prebuilt,0.4.3,,1648109,602988,4.62s,4.73us,10.00ns,4.94us,453.00ns,4.67us,21.75us
>
> — [github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b04…](https://github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b047d07597/benchmarks/record/x86_64/2026-07-30.csv)

</details>
