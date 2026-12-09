# Language interpreters and VMs

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md)</sub>

**The default:** The reference implementation (CPython, CRuby, V8, PUC Lua).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**quickjs-jit (JIT for QuickJS-NG with rquickjs bindings)**](longbridge-rquickjs.md) | Longbridge's JIT for rquickjs: up to 49x faster than the QuickJS-NG interpreter on scalar, numeric and call-heavy loops, level on strings, JSON and regexp, and slower than Bun throughout. | A | ✅ Holds up |
| [**monoruby (Ruby VM and JIT compiler)**](sisshiki1969-monoruby.md) | Ruby implementation with its own JIT, written in Rust from scratch; on its own ruby-bench dashboard it averages 1.55x CRuby+YJIT, winning big on numeric kernels and trailing YJIT on Rails benchmarks. | C | ✅ Holds up |
| [**rphp (PHP runtime in Rust)**](jolicode-rphp.md) | An AI-built PHP runtime in Rust; its authors report it 5-15x slower than PHP on pure code, faster only via a fork-per-request mode against PHP's classic mode. | C | ❌ Doesn't hold up |
