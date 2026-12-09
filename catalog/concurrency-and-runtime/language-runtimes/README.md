# Language interpreters and VMs

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md)</sub>

**The default:** The reference implementation (CPython, CRuby, V8, PUC Lua).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**jrsonnet (Jsonnet interpreter)**](certainlach-jrsonnet.md) | Rust Jsonnet interpreter that renders real-world configurations 17-25x faster than go-jsonnet in its author's hyperfine runs and beats it on every listed benchmark. | A | ✅ Holds up |
| [**quickjs-jit (JIT for QuickJS-NG with rquickjs bindings)**](longbridge-rquickjs.md) | Longbridge's JIT for rquickjs: up to 49x faster than the QuickJS-NG interpreter on scalar, numeric and call-heavy loops, level on strings, JSON and regexp, and slower than Bun throughout. | A | ✅ Holds up |
| [**rsjsonnet (Jsonnet interpreter)**](eduardosm-rsjsonnet.md) | Rust Jsonnet 0.22 interpreter with a go-jsonnet-like command line; a competitor's benchmark shows it 9-18x faster than go-jsonnet on real-world configurations. | B | ✅ Holds up |
| [**YJIT (CRuby's JIT compiler, written in Rust)**](ruby-ruby-yjit.md) | CRuby's Rust-written JIT: about 92% faster than the interpreter on Shopify's benchmarks and 15% faster on its production storefronts, at a memory cost. | B | ✅ Holds up |
| [**Bun 1.4 (the Rust port of Bun)**](oven-sh-bun.md) | Bun's JavaScript runtime and toolkit, ported from Zig to Rust in v1.4; 2-5% faster on HTTP and build benchmarks than the last Zig release, and no longer leaks memory across repeated builds. | C | ✅ Holds up |
| [**iets (Nix client and evaluator re-implemented in Rust)**](numtide-iets.md) | Rust re-implementation of the Nix client: evaluates NixOS configs 2x to 2.7x faster than Nix on one core, up to 6.3x on four. | C | ✅ Holds up |
| [**monoruby (Ruby VM and JIT compiler)**](sisshiki1969-monoruby.md) | Ruby implementation with its own JIT, written in Rust from scratch; on its own ruby-bench dashboard it averages 1.55x CRuby+YJIT, winning big on numeric kernels and trailing YJIT on Rails benchmarks. | C | ✅ Holds up |
| [**Raven (Uxn virtual machine, against the uxnemu reference)**](mkeeter-raven.md) | Uxn VM in safe Rust that beats the C reference emulator by 12-23%, with assembly backends 1.6-1.8x faster on AArch64. | C | ✅ Holds up |
| [**3va (security-first JavaScript/TypeScript runtime on V8)**](odinocano-3va.md) | Deny-by-default JS runtime on V8 in Rust; beats Node on HTTP microbenchmarks, far behind it on Postgres and WebSockets, 21% Node-test compatible. | A | 🟡 Holds up in part |
| [**loxcraft (Lox bytecode VM)**](ajeetdsouza-loxcraft.md) | Lox bytecode compiler and garbage-collected VM in Rust, with an LSP and a WebAssembly playground; roughly on par with the C reference VM clox on half its benchmarks, slower on the object-heavy ones. | A | 🟡 Holds up in part |
| [**MatLivre (MATLAB-language runtime and live script editor)**](campuslivre-matlivre.md) | Clean-room Rust implementation of MATLAB with a live script editor; 5.5x faster than MATLAB R2023b and 83x faster than Octave by geomean on a 12-case suite that favours its loops. | C | 🟡 Holds up in part |
| [**Perry (TypeScript-to-native ahead-of-time compiler)**](perryts-perry.md) | Rust-built TypeScript AOT compiler (SWC + LLVM) producing small native binaries; highlights show 3x-4x over Node, but its own full suite wins only 2 of 9 rows against Node and Bun. | C | 🟡 Holds up in part |
| [**pyre (Python in Rust with a PyPy-style tracing JIT)**](youknowone-pyre.md) | An experimental Python 3.15t in Rust with a PyPy-style meta-tracing JIT; 1.24x to 28.5x faster than CPython on ten synthetic loops, but most of Python is not implemented yet. | C | 🟡 Holds up in part |
| [**WinterJS (Service Workers JavaScript server)**](wasmerio-winterjs.md) | A Rust HTTP server running WinterCG Service Workers on SpiderMonkey; 150k req/s native vs workerd's 40k on hello-world, but 12.5k as WASIX and now deprecated. | C | 🟡 Holds up in part |
| [**HVM1 (Higher-order Virtual Machine, interaction-net runtime)**](higherorderco-hvm1.md) | Interaction-net runtime for functional programs: beats GHC only with 8 threads or on λ-encoded code; usually 3x slower on one core. | D | 🟡 Holds up in part |
| [**lulz (LOLCODE on LuaJIT, against lci and CPython)**](monlih-lulz.md) | LOLCODE 1.3 implementation that transpiles to Lua and runs on LuaJIT: 220x faster than lci on recursive Fibonacci. | D | 🟡 Holds up in part |
| [**Viper (matthart1983; Python interpreter written in Rust)**](matthart1983-viper.md) | From-scratch Python bytecode interpreter in Rust claiming 9/10 wins over CPython 3.12 on tiny microbenchmarks, four of them within 8% and recursive calls 0.60x. | D | 🟡 Holds up in part |
| [**Edge Python (Python 3.13 subset compiler/VM in Rust, now the interpreter crate)**](dylan-sutton-chavez-edge-python.md) | A small Rust Python VM whose 10,000x fib(45) win over CPython comes from caching function results; its loop benchmark ties CPython. | C | ❌ Doesn't hold up |
| [**pipa (ES2023 JavaScript runtime)**](restsend-pipa.md) | A from-scratch Rust JavaScript VM whose README claims to outperform QuickJS while its own V8-suite table shows it 2.4% slower overall. | C | ❌ Doesn't hold up |
| [**rphp (PHP runtime in Rust)**](jolicode-rphp.md) | An AI-built PHP runtime in Rust; its authors report it 5-15x slower than PHP on pure code, faster only via a fork-per-request mode against PHP's classic mode. | C | ❌ Doesn't hold up |
| [**RunMat (MATLAB-language runtime with a JIT, against GNU Octave)**](runmat-org-runmat.md) | MATLAB-syntax runtime in Rust; its launch '150-180x faster than Octave' timed whole processes, so every Octave figure is mostly Octave's ~0.9 s startup. | C | ❌ Doesn't hold up |
