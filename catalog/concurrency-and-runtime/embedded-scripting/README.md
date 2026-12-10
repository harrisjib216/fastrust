# Embedded scripting

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md)</sub>

**The default:** mlua with Lua 5.4/5.5 (rlua is now a deprecated wrapper around mlua).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**nanoexpr (no_std math expression evaluator)**](alixanneraud-nanoexpr.md) | A zero-allocation no_std expression evaluator that parses and evaluates formulas 7.7x to 12.7x faster than evalexpr in its own benchmark. | A | ✅ Holds up |
| [**fasteval (algebraic expression evaluator)**](likebike-fasteval.md) | Expression evaluator 3x to 13x faster than meval and caldyn to parse and evaluate in 2019 tests; unmaintained since 2020, and evalexpr was never compared. | B | ✅ Holds up |
| [**Luau through mlua (luau and luau-jit features)**](luau-lang-luau.md) | Roblox's Lua 5.1 derivative, embedded through mlua; sorted Rust objects 1.3x faster than Lua 5.5 and 1.6x to 2x faster than Lua 5.4 in mlua author's benchmark. | B | ✅ Holds up |
| [**exmex (math expression parser and evaluator)**](bertiqwerty-exmex.md) | Math expression parser and evaluator that evaluates parsed expressions 12x to 30x faster than evalexpr, at the cost of slower parsing. | C | ✅ Holds up |
| [**crunch_eval (compiled arithmetic expression evaluator)**](redempt-crunch-eval.md) | Expression compiler for numeric formulas with variables, about 7x faster than evalexpr 8.1 at evaluating a small formula with a function call. | C | 🟡 Holds up in part |
| [**luars (pure-Rust Lua 5.5 runtime)**](cppcxy-lua-rs.md) | AI-assisted pure-Rust Lua 5.5 runtime and embedding toolkit; faster than C Lua 5.5 on Apple M4, but slower on 9 of 14 scripts on Windows and 20-40% slower on Linux by the authors' account. | C | 🟡 Holds up in part |
| [**Tsuki (Lua 5.4 ported to Rust, with a Cranelift JIT)**](ultimaweapon-tsuki.md) | Pure-Rust port of Lua 5.4: the interpreter is 22-40% slower than C Lua on Linux and macOS; a beta JIT is 38-63% faster on one small benchmark. | C | 🟡 Holds up in part |
| [**ulua (Luau reimplemented in Rust, against official C++ Luau through mlua)**](webc-site-ulua.md) | Pure-Rust port of Luau (compiler, VM, type checker and JIT) that ran about as fast as C++ Luau through mlua in its author's benchmarks, useful for avoiding a C++ build rather than for speed. | C | 🟡 Holds up in part |
| [**mexe (arithmetic expression evaluator)**](yds12-mexe.md) | Tiny LL(1) evaluator for + - * / expressions, said to be 4-10x faster than meval and about 2x faster than fasteval, with no published figures. | D | 🟡 Holds up in part |
| [**Mun (AOT-compiled, hot-reloadable scripting language)**](mun-lang-mun.md) | Statically typed, LLVM-compiled, hot-reloadable scripting language; a 2020 chart put it near Rust and about 2.2x faster than LuaJIT on a biased loop benchmark. | D | 🟡 Holds up in part |
| [**Neptune (embeddable scripting language)**](srinivasa314-neptune-lang.md) | Embeddable dynamically typed scripting language with async Rust interop; its CI charts show it about 2.5x faster than Lua 5.3 without a JIT, but it was abandoned at 0.1. | D | 🟡 Holds up in part |
| [**Roto (statically typed, Cranelift-JIT scripting language)**](codeberg-org-nlnetlabs-roto.md) | Statically typed scripting language JIT-compiled with Cranelift; sorted Rust objects 1.28x faster than Lua 5.5 via mlua but level with Luau's JIT (one chart-only run). | D | 🟡 Holds up in part |
| [**Rhai (embedded scripting, AST interpreter and Grain bytecode VM)**](rhaiscript-rhai.md) | Pure-Rust scripting engine built for easy Rust integration; its own book puts it 2-3x slower than Python 3, and it sorted Rust objects 7.2x slower than Lua 5.5 via mlua. | C | ❌ Doesn't hold up |
| [**Koto (embedded scripting language)**](koto-lang-koto.md) | Lua-influenced scripting language in pure Rust that claims performance similar to other Rust engines; it sorted Rust objects 3.2x slower than Lua 5.5 via mlua. | D | ❌ Doesn't hold up |
| [**Rune (embeddable dynamic language with a stack VM)**](rune-rs-rune.md) | Rust-like dynamic scripting language aiming to be 'comparable to Lua'; the last comparison had it 2.7x slower than Lua 5.4 via mlua, though 1.88x faster than Rhai on its own sieve. | D | ❌ Doesn't hold up |
