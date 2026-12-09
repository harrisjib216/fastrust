# Memory allocators

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md)</sub>

**The default:** The system allocator (glibc malloc, musl malloc, or the macOS allocator).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**mimalloc (global allocator)**](purpleprotocol-mimalloc-rust.md) | Rust global allocator for Microsoft's mimalloc: 25x faster than musl's malloc in a 48-core test, 4-54% faster than glibc on most real programs. | A | ✅ Holds up |
| [**smalloc (global allocator)**](zooko-smalloc.md) | A 406-line Rust memory allocator that cut simd-json and rebar benchmark time 18-27% versus the system allocator, in the same band as mimalloc and rpmalloc. | A | ✅ Holds up |
| [**snmalloc-rs (snmalloc global allocator)**](microsoft-snmalloc.md) | Rust bindings for Microsoft's message-passing allocator; 7.2x faster than glibc on cross-thread frees and 4-18% faster on real programs. | A | ✅ Holds up |
| [**stumpalo (bump allocator)**](codeberg-org-414owen-stumpalo.md) | A bump allocator with a six-instruction fast path; about 3.3x faster than bumpalo on fixed-size allocations, at parity on runtime-length slices and strings. | A | ✅ Holds up |
| [**Columnation (columnar arena for owned Rust types, against cloning into a Vec)**](frankmcsherry-columnation.md) | Arena that stores owned Strings and Vecs in a few big regions; refilling it is 7-23x faster than cloning nested records into a Vec. | C | ✅ Holds up |
| [**stackalloc (runtime-sized stack buffers via alloca)**](notflan-stackalloc-rs.md) | Safe closure API for runtime-sized stack buffers through a C alloca trampoline; 3 vs 13 ns to get a 1 KiB uninitialised buffer compared with Vec. | C | ✅ Holds up |
| [**talc (no_std and WebAssembly allocator)**](sfbdragon-talc.md) | no_std and WebAssembly allocator; 2.4x the allocation throughput of Rust's default wasm allocator, dlmalloc, in its own benchmark, at about a quarter of the code size. | C | ✅ Holds up |
| [**bump-scope (bump arena with scopes)**](bluurryy-bump-scope.md) | Bump arena with scopes and checkpoints; matches bumpalo or saves a few instructions per allocation, up to 3.4x fewer when the layout isn't known at compile time. | A | 🟡 Holds up in part |
| [**rpmalloc (rpmalloc-rs global allocator)**](embarkstudios-rpmalloc-rs.md) | Rust wrapper for rpmalloc, a thread-caching allocator; upstream beats glibc on most 2026 benchmarks, but the crate bundles a 2022-era snapshot. | A | 🟡 Holds up in part |
| [**rusty_alloc (pure-Rust mimalloc remake)**](remade-with-rust-rusty-alloc.md) | Pure-Rust remake of mimalloc v2.4.5; 0.81x glibc malloc's instructions on lua and perl, and 1.4x to 3.9x faster than esp-alloc on an ESP32-S3. | A | 🟡 Holds up in part |
| [**tikv-jemallocator (jemalloc global allocator)**](tikv-jemallocator.md) | Maintained jemalloc bindings that rustc itself uses; 13-14% faster rustc builds on macOS, mixed results against modern glibc. | B | 🟡 Holds up in part |
| [**blink-alloc (bump arena allocator)**](zakarumych-blink-alloc.md) | Bump arena allocator with drop support and a shared multi-threaded variant; claims 3.8x faster allocation than bumpalo, which bumpalo's rerun didn't reproduce. | C | 🟡 Holds up in part |
| [**bumpalo (bump arena allocator)**](fitzgen-bumpalo.md) | Bump arena for phase-oriented allocation; 2.5x faster than the system allocator for Vec push in its own suite, with a 28-55x headline inflated by the baseline's bookkeeping. | C | 🟡 Holds up in part |
| [**ring-alloc (ring-buffer allocator for short-lived allocations)**](zakarumych-ring-alloc.md) | Ring-of-chunks allocator for short-lived objects: 4.65x faster than Global on small allocations, but up to 31x slower when a Vec grows by reserve_exact(1). | C | 🟡 Holds up in part |
| [**RingAl (ring buffer allocator, against Vec<u8> on the system allocator)**](bmuddha-ringal.md) | Ring-buffer allocator for short-lived byte buffers; 1.3-2.8x faster than Vec<u8> in unpublished, pre-0.3 benchmarks on macOS. | C | 🟡 Holds up in part |
| [**obstack (stack-like arena allocator, against Box per node)**](petertodd-rust-obstack.md) | A stack-like arena allocator for values of any type that its README says builds and frees a linked list about 10x faster than Box. | D | 🟡 Holds up in part |
| [**elfmalloc (allocators-rs)**](ezrosent-allocators-rs.md) | A 2017 pure-Rust multi-threaded malloc charted against jemalloc and ptmalloc2 under WSL; chart-only results, and it no longer builds on any current compiler. | D | ❌ Doesn't hold up |
