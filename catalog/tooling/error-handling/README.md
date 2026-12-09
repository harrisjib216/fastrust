# Error handling and error context

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md)</sub>

**The default:** anyhow or eyre with std::backtrace::Backtrace captured under RUST_BACKTRACE=1, or the backtrace crate.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**Lithium (lightweight exceptions)**](iex-rs-lithium.md) | Typed exceptions thrown through Rust's unwinder without panic machinery; the author's prototype was 4.3x faster than panic plus catch_unwind, and the README claims over 2x on nightly. | C | 🟡 Holds up in part |
| [**unchecked_unwrap**](daxpedda-unchecked-unwrap.md) | Unsafe unwrap without the None/Err check; about 0.4 ns saved per call in a microbenchmark, and in std as unwrap_unchecked since Rust 1.58. | C | 🟡 Holds up in part |
| [**unsafe_unwrap (unchecked unwrap for Option and Result)**](nvzqz-unsafe-unwrap-rs.md) | An unsafe unwrap without the None/Err check, measured 3x faster than unwrap() in a 2017 microbenchmark and since replaced by std's unwrap_unchecked. | C | 🟡 Holds up in part |
| [**whereat (error location tracking)**](lilith-whereat.md) | Error wrapper that records #[track_caller] locations as errors propagate; about 100x cheaper than capturing a backtrace per error, but it records call sites, not a stack trace. | C | 🟡 Holds up in part |
