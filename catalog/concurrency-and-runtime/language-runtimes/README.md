# Language interpreters and VMs

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md)</sub>

**The default:** The reference implementation (CPython, CRuby, V8, PUC Lua).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**monoruby (Ruby VM and JIT compiler)**](sisshiki1969-monoruby.md) | Ruby implementation with its own JIT, written in Rust from scratch; on its own ruby-bench dashboard it averages 1.55x CRuby+YJIT, winning big on numeric kernels and trailing YJIT on Rails benchmarks. | C | ✅ Holds up |
