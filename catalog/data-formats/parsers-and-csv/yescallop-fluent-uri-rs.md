# fluent-uri (RFC 3986/3987 URI and IRI parser)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Parsers and CSV](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> A zero-copy RFC 3986/3987 URI parser that parses and normalizes the top-100 URL list 1.75x faster than the url crate in its author's benchmark, though slower than ada-url.

| | |
|---|---|
| **Beats** | url 2.5 (url::Url::parse, the servo/rust-url crate) |
| **Claimed result** | Parse and normalize the top-100 URL list: fluent-uri 22.695 ms, url 39.678 ms, ada-url 16.295 ms, iri-string 108.64 ms (1.75x faster than url, 1.39x slower than ada-url) (derived from page data). Parse only: fluent-uri 9.1317 ms, iri-string 19.147 ms, iref 21.942 ms. Single URI: 51.570 ns against 91.461 ns (iref) and 128.75 ns (iri-string). |
| **Workload** | Parse every line of url-various-datasets/top100/top100.txt (URLs collected from the 100 most popular websites), with fluent-uri's Uri::parse followed by normalize() and url::Url::parse, which normalizes as part of WHATWG parsing; plus micro-benchmarks on a single URI and IRI. |
| **Metric** | time |
| **Hardware** | Intel Core i5-11300H |
| **OS** | Arch Linux on WSL 2 |
| **Toolchain** | Rust 1.91.0 stable, cargo bench with criterion 0.7 (default release bench profile); url 2.5, ada-url 3.3 |
| **Measured** | 2025-11-09 |
| **Last commit** | 2026-05-20 |
| **Platforms** | Any target; no unsafe code, std optional (alloc required) |
| **Install** | cargo add fluent-uri |
| **Links** | [repository](https://github.com/yescallop/fluent-uri-rs) · [documentation](https://docs.rs/fluent-uri) · [benchmark](https://github.com/yescallop/fluent-uri-rs/blob/76e10ae842a11539c27b107f5e71269ddb7fcb46/bench/result.txt) |

## Verdict

In the author's Criterion run over the top-100-websites URL list, parsing and normalizing with fluent-uri took 22.695 ms against 39.678 ms for url::Url::parse, about 1.75x faster, and plain parsing was about twice as fast as the other RFC 3986 crates. It is not the fastest option: ada-url did the same list in 16.295 ms. The two sides follow different standards (RFC 3986 against WHATWG), so the comparison with url is close but not identical work.

**Why tier A:** The benchmark code is in the repository (bench/benches/bench.rs, on the public ada-url/url-various-datasets list) and the results file states CPU, OS and Rust version. First-party and a single run, with no independent reproduction.

## Use it when

- You need RFC 3986 or RFC 3987 URIs and IRIs (non-HTTP schemes, URNs, JSON Schema or RDF identifiers) rather than browser-style WHATWG URLs
- Parsing or normalizing many identifiers is a measurable cost and you want no unsafe code and no C++ build

## Skip it when

- You need WHATWG URL behaviour, as browsers, reqwest and hyper-util expect: url or ada-url implement that standard and fluent-uri does not
- Raw speed on web URLs is the goal: ada-url was faster in the same run (16.295 ms against 22.695 ms)

## How it is fast

Parsing is zero-copy: a parsed Uri keeps the input string and the offsets of each component instead of building separate strings. Character classes are checked against constant lookup tables per component, and normalization (case, percent-encoding, dot segments) writes each component into one output buffer, with a separate path for all-ASCII components.

## What it costs

- A different Uri type from url::Url, so values must be converted at boundaries with crates that expect url
- RFC 3986 rules accept and reject different inputs than the WHATWG parser that HTTP clients use

## Problems with the evidence

- First-party and a single run on a laptop CPU under WSL 2, with no independent reproduction
- url follows the WHATWG URL standard and fluent-uri follows RFC 3986, so the two do not normalize the same way (url also applies IDNA to hosts and fills in default paths); the comparison is close but not identical work
- The results file was last updated with commit 8009200 on 2025-11-09, after the optimizations made since release 0.4.1 (2025-11-04), so the released crate may be slower than the numbers show
- The bench manifest asks for url 2.5.0 and ada-url 3.3 with no lockfile, so the exact versions measured are not recorded

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-08</summary>

> - **Fast:** Zero-copy parsing. [Benchmarked] to be highly performant.
>
> — [github.com/yescallop/fluent-uri-rs/blob/76e10ae842a11539c27b107f5e7…](https://github.com/yescallop/fluent-uri-rs/blob/76e10ae842a11539c27b107f5e71269ddb7fcb46/README.md)

> Environment: Intel Core i5-11300H, Arch Linux on WSL 2, Rust 1.91.0 stable
>
> — [github.com/yescallop/fluent-uri-rs/blob/76e10ae842a11539c27b107f5e7…](https://github.com/yescallop/fluent-uri-rs/blob/76e10ae842a11539c27b107f5e71269ddb7fcb46/bench/result.txt)

> parse-normalize-top100/fluent-uri                         time:   [22.607 ms 22.695 ms 22.796 ms] parse-normalize-top100/iri-string                         time:   [107.72 ms 108.64 ms 109.78 ms] parse-normalize-top100/url                         time:   [39.512 ms 39.678 ms 39.891 ms] parse-normalize-top100/ada-url                         time:   [16.227 ms 16.295 ms 16.370 ms]
>
> — [github.com/yescallop/fluent-uri-rs/blob/76e10ae842a11539c27b107f5e7…](https://github.com/yescallop/fluent-uri-rs/blob/76e10ae842a11539c27b107f5e71269ddb7fcb46/bench/result.txt)

> parse-top100/fluent-uri time:   [9.0867 ms 9.1317 ms 9.1856 ms] parse-top100/iri-string time:   [19.064 ms 19.147 ms 19.240 ms] parse-top100/iref       time:   [21.865 ms 21.942 ms 22.029 ms]
>
> — [github.com/yescallop/fluent-uri-rs/blob/76e10ae842a11539c27b107f5e7…](https://github.com/yescallop/fluent-uri-rs/blob/76e10ae842a11539c27b107f5e71269ddb7fcb46/bench/result.txt)

> parse-uri/fluent-uri    time:   [51.379 ns 51.570 ns 51.798 ns] parse-uri/iref          time:   [90.805 ns 91.461 ns 92.172 ns] parse-uri/iri-string    time:   [127.68 ns 128.75 ns 129.78 ns]
>
> — [github.com/yescallop/fluent-uri-rs/blob/76e10ae842a11539c27b107f5e7…](https://github.com/yescallop/fluent-uri-rs/blob/76e10ae842a11539c27b107f5e71269ddb7fcb46/bench/result.txt)

> group.bench_function("url", |b| {         b.iter(|| {             for &line in &lines {                 let _ = black_box(url::Url::parse(line));
>
> — [github.com/yescallop/fluent-uri-rs/blob/76e10ae842a11539c27b107f5e7…](https://github.com/yescallop/fluent-uri-rs/blob/76e10ae842a11539c27b107f5e71269ddb7fcb46/bench/benches/bench.rs)

> "/url-various-datasets/top100/top100.txt"
>
> — [github.com/yescallop/fluent-uri-rs/blob/76e10ae842a11539c27b107f5e7…](https://github.com/yescallop/fluent-uri-rs/blob/76e10ae842a11539c27b107f5e71269ddb7fcb46/bench/benches/bench.rs)

> ada-url = "3.3" criterion = "0.7" iref = "3.1.3" iri-string = "0.7.0" oxiri = "0.2.2" url = "2.5.0"
>
> — [github.com/yescallop/fluent-uri-rs/blob/76e10ae842a11539c27b107f5e7…](https://github.com/yescallop/fluent-uri-rs/blob/76e10ae842a11539c27b107f5e71269ddb7fcb46/bench/Cargo.toml)

> description = "A generic URI/IRI handling library compliant with RFC 3986/3987."
>
> — [github.com/yescallop/fluent-uri-rs/blob/76e10ae842a11539c27b107f5e7…](https://github.com/yescallop/fluent-uri-rs/blob/76e10ae842a11539c27b107f5e71269ddb7fcb46/Cargo.toml)

</details>
