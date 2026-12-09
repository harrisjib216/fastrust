# Error handling and error context

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md)</sub>

**The default:** anyhow or eyre with std::backtrace::Backtrace captured under RUST_BACKTRACE=1, or the backtrace crate.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**whereat (error location tracking)**](lilith-whereat.md) | Error wrapper that records #[track_caller] locations as errors propagate; about 100x cheaper than capturing a backtrace per error, but it records call sites, not a stack trace. | C | 🟡 Holds up in part |
