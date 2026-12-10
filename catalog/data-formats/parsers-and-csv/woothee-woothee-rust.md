# woothee (user-agent parser)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Parsers and CSV](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Rust port of Project Woothee's rule-based user-agent parser; its bench is about 185x faster than uaparser per parse, but woothee extracts far less.

| | |
|---|---|
| **Beats** | uaparser 0.6.4 (uap-rs), the Rust implementation of the uap-core regexes.yaml user-agent parser |
| **Claimed result** | cargo +nightly bench, three user-agent strings per iteration: parse_woothee 1,490.25 ns/iter vs parse_uaparser 276,041.65 ns/iter, about 185x (derived from page data); creating a parser: create_parser_uaparser 193,413,350.00 ns/iter vs create_parser_woothee 0.25 ns/iter (the same as the empty bench_stabilizer, so effectively free) |
| **Workload** | benches/benchmark.rs with the unstable test crate: each iteration parses three user agents (IE 8 on Windows 7, Twitterbot/1.0 and IE 9 on an Xbox) with woothee's Parser and with uaparser's UserAgentParser loaded from a vendored uap-core regexes.yaml; separate benches time constructing each parser. |
| **Metric** | time (ns per iteration) |
| **Toolchain** | cargo +nightly bench (nightly version not stated) |
| **Measured** | 2026-11-25 |
| **Last commit** | 2026-11-26 |
| **Platforms** | Any Rust target (pure Rust, rules compiled in) |
| **Install** | cargo add woothee |
| **Links** | [repository](https://github.com/woothee/woothee-rust) · [documentation](https://docs.rs/woothee) · [benchmark](https://github.com/woothee/woothee-rust/blob/9ebc35bbadadfbdc18f1eba911d0d28d382dd176/README.md) |

## Verdict

The README's nightly bench parses three user agents in 1,490.25 ns with woothee against 276,041.65 ns with uaparser, about 185x faster (derived from page data), and needs no 193 ms regexes.yaml load. But the two don't do the same job. woothee's small set of hand-written rules returns browser, OS, category and vendor, while uap-core's large regex list also identifies devices and covers far more agents. And three strings are too few to show throughput on real traffic.

**Why tier B:** Independent rerun. The author of the competing user-agent-classifier crate timed woothee 0.13 against user-agent-parser 0.5, a different Rust parser built on the same uap-core regex list, over 150 User-Agent strings and found woothee about 118x faster, close to the README's 185x. Hardware is not stated there either, and uaparser 0.6.4 itself was not rerun.

## Use it when

- You need coarse classification (browser name and version, OS, and a pc/smartphone/mobilephone/appliance/crawler category) at very high volume, such as log processing
- Start-up time or binary size matter and you don't want to ship and load regexes.yaml

## Skip it when

- You need device family, brand or model, or coverage of uncommon agents: uap-core's regexes recognise far more
- Your results must match other ua-parser implementations (uap-python, uap-java, uap-cpp)

## How it is fast

Instead of a list of hundreds of regexes tried in order, woothee runs a fixed sequence of hand-written checks for each browser and OS family, mostly plain substring tests (str::contains) plus about 50 small regexes, with its dataset compiled into the binary. The regexes are lazy statics compiled on first use, so constructing a parser costs nothing and there is no file to load.

## What it costs

- Detection quality depends on the Woothee dataset, which is updated less often than uap-core
- Fewer fields: no device model or brand

## Problems with the evidence

- The two parsers produce different, non-comparable results: woothee's rule set is much smaller and less detailed than uap-core's regexes.yaml
- Only three user-agent strings are timed, none of them a modern Chrome, Safari or mobile agent
- Hardware and nightly toolchain are not stated
- create_parser_woothee measures nothing: woothee's regexes are lazy statics compiled on the first parse, so their setup cost is hidden in the parse benchmark's warm-up rather than shown as zero
- uaparser 0.6.4 is the regex-list implementation; the ua-parser project's newer uap-rust crate prefilters regexes and is much faster than a linear scan, and it isn't compared
- The numbers were re-run in November 2026 on unreleased code: the latest crates.io release, 0.13.0, dates from October 2021
- In a 2026 divan run by the author of the competing user-agent-classifier crate (hardware not stated), woothee 0.13 parsed that project's 150 test User-Agent strings in 98 µs against 11.54 ms for user-agent-parser 0.5, another uap-core regexes.yaml parser, about 118x faster (derived from page data); the same project's comparison notes that woothee misses recent bots and email clients.

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-10</summary>

> test bench_stabilizer       ... bench:           0.25 ns/iter (+/- 0.01) test create_parser_uaparser ... bench: 193,413,350.00 ns/iter (+/- 2,899,137.53) test create_parser_woothee  ... bench:           0.25 ns/iter (+/- 0.02) test parse_uaparser         ... bench:     276,041.65 ns/iter (+/- 6,581.72) test parse_woothee          ... bench:       1,490.25 ns/iter (+/- 32.03)
>
> — [github.com/woothee/woothee-rust/blob/9ebc35bbadadfbdc18f1eba911d0d2…](https://github.com/woothee/woothee-rust/blob/9ebc35bbadadfbdc18f1eba911d0d28d382dd176/README.md)

> $ cargo +nightly bench
>
> — [github.com/woothee/woothee-rust/blob/9ebc35bbadadfbdc18f1eba911d0d2…](https://github.com/woothee/woothee-rust/blob/9ebc35bbadadfbdc18f1eba911d0d28d382dd176/README.md)

> The Rust implementation of [Project Woothee](https://github.com/woothee/woothee), which is multi-language user-agent strings parsers.
>
> — [github.com/woothee/woothee-rust/blob/9ebc35bbadadfbdc18f1eba911d0d2…](https://github.com/woothee/woothee-rust/blob/9ebc35bbadadfbdc18f1eba911d0d28d382dd176/README.md)

> black_box(UAPARSER.parse("Mozilla/4.0 (compatible; MSIE 8.0; Windows NT 6.1; Trident/4.0)"));     black_box(UAPARSER.parse("Twitterbot/1.0"));     black_box(UAPARSER.parse("Mozilla/5.0 (compatible; MSIE 9.0; Windows NT 6.1; Trident/5.0; Xbox)"));
>
> — [github.com/woothee/woothee-rust/blob/9ebc35bbadadfbdc18f1eba911d0d2…](https://github.com/woothee/woothee-rust/blob/9ebc35bbadadfbdc18f1eba911d0d28d382dd176/benches/benchmark.rs)

> static ref UAPARSER: UserAgentParser = UserAgentParser::from_yaml("benches/uap-core/regexes.yaml").unwrap();
>
> — [github.com/woothee/woothee-rust/blob/9ebc35bbadadfbdc18f1eba911d0d2…](https://github.com/woothee/woothee-rust/blob/9ebc35bbadadfbdc18f1eba911d0d28d382dd176/benches/benchmark.rs)

> uaparser = "0.6.4"
>
> — [github.com/woothee/woothee-rust/blob/9ebc35bbadadfbdc18f1eba911d0d2…](https://github.com/woothee/woothee-rust/blob/9ebc35bbadadfbdc18f1eba911d0d28d382dd176/Cargo.toml)

> `crates/benchmarks` compares `user-agent-classifier` against `woothee` and `user-agent-parser` over the `User-Agent` strings in `parsed_user_agent_test_cases.json`
>
> — [github.com/ccouzens/user-agent-classifier/blob/45cc25b29cc5b12759bf…](https://github.com/ccouzens/user-agent-classifier/blob/45cc25b29cc5b12759bfd2b395f50a6a37750d4c/crates/user-agent-classifier/README.md)

> | `woothee`               | 98 µs          | 979.5 Kitem/s | 443 allocs (13.55 KB) |
>
> — [github.com/ccouzens/user-agent-classifier/blob/45cc25b29cc5b12759bf…](https://github.com/ccouzens/user-agent-classifier/blob/45cc25b29cc5b12759bfd2b395f50a6a37750d4c/crates/user-agent-classifier/README.md)

> | `user-agent-parser`     | 11.54 ms       | 8.318 Kitem/s | 254 allocs (14.92 KB) |
>
> — [github.com/ccouzens/user-agent-classifier/blob/45cc25b29cc5b12759bf…](https://github.com/ccouzens/user-agent-classifier/blob/45cc25b29cc5b12759bfd2b395f50a6a37750d4c/crates/user-agent-classifier/README.md)

> | [`user-agent-parser`](https://github.com/magiclen/user-agent-parser)         | Rust             | MIT (`uap-core`: Apache-2.0) | `product`, `os`, `device` (requires `regexes.yaml` at runtime)                |
>
> — [github.com/ccouzens/user-agent-classifier/blob/45cc25b29cc5b12759bf…](https://github.com/ccouzens/user-agent-classifier/blob/45cc25b29cc5b12759bfd2b395f50a6a37750d4c/robot-comparison.md)

> user-agent-parser = "0.5"
>
> — [github.com/ccouzens/user-agent-classifier/blob/45cc25b29cc5b12759bf…](https://github.com/ccouzens/user-agent-classifier/blob/45cc25b29cc5b12759bfd2b395f50a6a37750d4c/crates/benchmarks/Cargo.toml)

> woothee = "0.13"
>
> — [github.com/ccouzens/user-agent-classifier/blob/45cc25b29cc5b12759bf…](https://github.com/ccouzens/user-agent-classifier/blob/45cc25b29cc5b12759bfd2b395f50a6a37750d4c/crates/benchmarks/Cargo.toml)

</details>
