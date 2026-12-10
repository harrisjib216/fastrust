# ada-url (Rust bindings to the Ada C++ URL parser)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Parsers and CSV](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust + C++` · `MIT OR Apache-2.0` · 🟢 active

> Rust bindings to Ada, the WHATWG URL parser in Node.js; its own benchmarks parse URLs 3.7x to 5.9x faster than the url crate.

| | |
|---|---|
| **Beats** | url 2.5.9 (the servo/rust-url crate) |
| **Claimed result** | 3.70 times faster URL parsing than url in the crate's own benchmark: parse plus href in 2.8386 µs vs 10.491 µs per batch (271.46 vs 73.451 MiB/s). In the C++ library's benchmark: 156 ns/URL for Ada vs 927 ns/URL for servo url (5.9x, derived from page data). IDNA is slower than the idna crate: ToASCII 8.7932 µs vs 8.3420 µs, ToUnicode 10.438 µs vs 7.8360 µs. |
| **Workload** | Parse each URL in a fixed list of real-world URLs (Google, Wikipedia, TikTok, Reddit, a postgresql:// URL, IPv4 and IPv6 hosts) and read back the serialized href; the C++ benchmark does the same over URLs collected from the top 100 websites. |
| **Metric** | time and throughput |
| **Hardware** | Intel Xeon Gold 6122 for the C++ library benchmark; not stated for the Rust crate's run |
| **OS** | Linux (C++ library benchmark) |
| **Toolchain** | Rust crate: rust-toolchain.toml pins 1.96.1, cargo bench with criterion. C++ benchmark: GCC 14.2 and Rust 1.100, with url built as a cdylib at opt-level 3 with LTO |
| **Measured** | 2026-11-29 |
| **Last commit** | 2026-12-04 |
| **Platforms** | Targets with a C++20 compiler reachable from the cc crate, including wasm32 through a WASI sysroot; no_std when the std feature is off |
| **Install** | cargo add ada-url |
| **Links** | [repository](https://github.com/ada-url/rust) · [documentation](https://docs.rs/ada-url) · [benchmark](https://github.com/ada-url/rust/blob/d8cade56363e1532f897d2e609d725c6d4cc2f78/README.md) |

## Verdict

Both of the Ada team's benchmarks have Ada parsing URLs several times faster than the url crate: 3.70x in the Rust crate's criterion run and about 5.9x in the C++ library's run on URLs from popular websites. Nothing independent contradicts it, but the Rust run uses one small set of URLs and the same README shows Ada slower than the idna crate on IDNA conversion.

**Why tier B:** The headline runs are first-party (the Rust crate's states no CPU or OS; the C++ one calls url through FFI with an extra allocation per href), but the author of the competing fluent-uri crate independently benchmarked ada-url against url on Ada's top100 URL list with the CPU, OS and Rust version stated and found ada-url about 2.4x faster.

## Use it when

- URL parsing is a measurable share of the work, as in proxies, crawlers, log processors and HTTP routers
- You want the same WHATWG parsing behaviour as Node.js, which ships Ada

## Skip it when

- You need a pure-Rust build with no C++ compiler, or a crate that the rest of the ecosystem (reqwest, hyper-util and others) already accepts as its URL type
- IDNA-heavy input: the same README has Ada slower than the idna crate, 10.438 µs vs 7.8360 µs for ToUnicode

## How it is fast

Ada parses into a single normalized href buffer with component offsets (its url_aggregator) instead of separate strings, uses lookup tables and SIMD-friendly scans for character classes, and has fast paths for the common case of ASCII URLs with no percent-encoding or IDNA work. The Rust crate calls the bundled C++ library through a C ABI.

## What it costs

- Builds a C++20 library with the cc crate, which adds a C++ toolchain to the build and to cross-compiling
- unsafe FFI between Rust and C++
- A different Url type from the url crate, so values have to be converted at boundaries with crates that use url

## Problems with the evidence

- The headline numbers are from the Ada authors; the one independent comparison found (fluent-uri's) shows a smaller gap
- The Rust run repeats one small fixed list of URLs and states no CPU or OS
- In the C++ benchmark, url is called through FFI and copies each href into a freshly allocated C string, which adds cost to the url side only
- The README numbers were refreshed for ada 4.1.1, which is in the repository but not yet on crates.io (latest 4.0.0 when checked)
- Independently, the author of the competing fluent-uri crate parsed Ada's top100 URL dataset with ada-url 3.3 and url 2.5 in November 2025 (criterion, Intel Core i5-11300H, Arch Linux on WSL 2, Rust 1.91.0): 16.295 ms for ada-url against 39.678 ms for url, about 2.4x faster (derived from page data), a smaller margin than the Ada team's 3.70x and 5.9x.

## Evidence

<details>
<summary>19 quotes from the sources, checked 2026-12-10</summary>

> Ada is fast. The benchmark below shows **3.70 times** faster URL parsing compared to `url` (`cargo bench --bench parse`):
>
> — [github.com/ada-url/rust/blob/d8cade56363e1532f897d2e609d725c6d4cc2f…](https://github.com/ada-url/rust/blob/d8cade56363e1532f897d2e609d725c6d4cc2f78/README.md)

> BasicBench_AdaURL_href/ada_url                         time:   [2.7933 µs 2.8386 µs 2.8920 µs]                         thrpt:  [266.45 MiB/s 271.46 MiB/s 275.86 MiB/s]
>
> — [github.com/ada-url/rust/blob/d8cade56363e1532f897d2e609d725c6d4cc2f…](https://github.com/ada-url/rust/blob/d8cade56363e1532f897d2e609d725c6d4cc2f78/README.md)

> BasicBench_AdaURL_href/url                         time:   [10.265 µs 10.491 µs 10.751 µs]                         thrpt:  [71.675 MiB/s 73.451 MiB/s 75.068 MiB/s]
>
> — [github.com/ada-url/rust/blob/d8cade56363e1532f897d2e609d725c6d4cc2f…](https://github.com/ada-url/rust/blob/d8cade56363e1532f897d2e609d725c6d4cc2f78/README.md)

> IdnaBench_ToASCII/ada_url                         time:   [8.6471 µs 8.7932 µs 8.9471 µs]
>
> — [github.com/ada-url/rust/blob/d8cade56363e1532f897d2e609d725c6d4cc2f…](https://github.com/ada-url/rust/blob/d8cade56363e1532f897d2e609d725c6d4cc2f78/README.md)

> IdnaBench_ToASCII/idna  time:   [8.1852 µs 8.3420 µs 8.5088 µs]
>
> — [github.com/ada-url/rust/blob/d8cade56363e1532f897d2e609d725c6d4cc2f…](https://github.com/ada-url/rust/blob/d8cade56363e1532f897d2e609d725c6d4cc2f78/README.md)

> IdnaBench_ToUnicode/ada_url                         time:   [10.202 µs 10.438 µs 10.700 µs]
>
> — [github.com/ada-url/rust/blob/d8cade56363e1532f897d2e609d725c6d4cc2f…](https://github.com/ada-url/rust/blob/d8cade56363e1532f897d2e609d725c6d4cc2f78/README.md)

> IdnaBench_ToUnicode/idna                         time:   [7.5930 µs 7.8360 µs 8.0856 µs]
>
> — [github.com/ada-url/rust/blob/d8cade56363e1532f897d2e609d725c6d4cc2f…](https://github.com/ada-url/rust/blob/d8cade56363e1532f897d2e609d725c6d4cc2f78/README.md)

> channel = "1.96.1"
>
> — [github.com/ada-url/rust/blob/d8cade56363e1532f897d2e609d725c6d4cc2f…](https://github.com/ada-url/rust/blob/d8cade56363e1532f897d2e609d725c6d4cc2f78/rust-toolchain.toml)

> name = "url" version = "2.5.9"
>
> — [github.com/ada-url/rust/blob/d8cade56363e1532f897d2e609d725c6d4cc2f…](https://github.com/ada-url/rust/blob/d8cade56363e1532f897d2e609d725c6d4cc2f78/Cargo.lock)

> we find that ada can be several times faster than popular competitors (system: Intel Xeon Gold 6122 on Linux with GCC 14.2, Rust 1.100 and curl 8.23).
>
> — [github.com/ada-url/ada/blob/e18f20a2d661a1bfc82944ce3f88cbc4f3da6b9…](https://github.com/ada-url/ada/blob/e18f20a2d661a1bfc82944ce3f88cbc4f3da6b90/README.md)

> ada ▏  156 ns/URL
>
> — [github.com/ada-url/ada/blob/e18f20a2d661a1bfc82944ce3f88cbc4f3da6b9…](https://github.com/ada-url/ada/blob/e18f20a2d661a1bfc82944ce3f88cbc4f3da6b90/README.md)

> servo url ▏  927 ns/URL
>
> — [github.com/ada-url/ada/blob/e18f20a2d661a1bfc82944ce3f88cbc4f3da6b9…](https://github.com/ada-url/ada/blob/e18f20a2d661a1bfc82944ce3f88cbc4f3da6b90/README.md)

> Ok(result) => std::ffi::CString::new(result.as_str()).unwrap().into_raw(),
>
> — [github.com/ada-url/ada/blob/e18f20a2d661a1bfc82944ce3f88cbc4f3da6b9…](https://github.com/ada-url/ada/blob/e18f20a2d661a1bfc82944ce3f88cbc4f3da6b90/benchmarks/competitors/servo-url/lib.rs)

> Environment: Intel Core i5-11300H, Arch Linux on WSL 2, Rust 1.91.0 stable
>
> — [github.com/yescallop/fluent-uri-rs/blob/76e10ae842a11539c27b107f5e7…](https://github.com/yescallop/fluent-uri-rs/blob/76e10ae842a11539c27b107f5e71269ddb7fcb46/bench/result.txt)

> parse-normalize-top100/url                         time:   [39.512 ms 39.678 ms 39.891 ms] parse-normalize-top100/ada-url                         time:   [16.227 ms 16.295 ms 16.370 ms]
>
> — [github.com/yescallop/fluent-uri-rs/blob/76e10ae842a11539c27b107f5e7…](https://github.com/yescallop/fluent-uri-rs/blob/76e10ae842a11539c27b107f5e71269ddb7fcb46/bench/result.txt)

> "/url-various-datasets/top100/top100.txt"
>
> — [github.com/yescallop/fluent-uri-rs/blob/76e10ae842a11539c27b107f5e7…](https://github.com/yescallop/fluent-uri-rs/blob/76e10ae842a11539c27b107f5e71269ddb7fcb46/bench/benches/bench.rs)

> let _ = black_box(url::Url::parse(line));
>
> — [github.com/yescallop/fluent-uri-rs/blob/76e10ae842a11539c27b107f5e7…](https://github.com/yescallop/fluent-uri-rs/blob/76e10ae842a11539c27b107f5e71269ddb7fcb46/bench/benches/bench.rs)

> let _ = black_box(ada_url::Url::parse(line, None));
>
> — [github.com/yescallop/fluent-uri-rs/blob/76e10ae842a11539c27b107f5e7…](https://github.com/yescallop/fluent-uri-rs/blob/76e10ae842a11539c27b107f5e71269ddb7fcb46/bench/benches/bench.rs)

> ada-url = "3.3"
>
> — [github.com/yescallop/fluent-uri-rs/blob/76e10ae842a11539c27b107f5e7…](https://github.com/yescallop/fluent-uri-rs/blob/76e10ae842a11539c27b107f5e71269ddb7fcb46/bench/Cargo.toml)

</details>
