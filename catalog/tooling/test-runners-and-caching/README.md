# Test runners and build caching

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md)</sub>

**The default:** cargo test, and no shared build cache.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**cargo-nextest (test runner)**](nextest-rs-nextest.md) | Test runner that runs every test in its own process from one global pool; 1.4x-3.4x faster than cargo test on nine real projects. | A | ✅ Holds up |
| [**cargo-chef (Docker layer caching for dependencies)**](lukemathwalker-cargo-chef.md) | Cargo subcommand that builds only your dependencies from a recipe file so Docker caches them in their own layer; measured 5x faster Docker builds when only your code changes. | B | ✅ Holds up |
| [**Merged doctests in the Rust 2024 edition (Rust 1.85)**](rustc-rustdoc-merged-doctests.md) | Since Rust 1.85, rustdoc builds a 2024-edition crate's doctests into one executable instead of one per example, cutting doctest time 3x to 39x in its author's runs. | B | ✅ Holds up |
| [**Mitts (Rust build system with a shared build cache)**](alex09x-mitts.md) | Cargo-compatible Rust build system with a machine-wide content-addressed cache; 12 worktrees of the median project build in 3.8 s vs 32 s with cargo, though cold builds are slower. | C | ✅ Holds up |
| [**zccache (daemon-based compiler cache for C/C++, Emscripten and rustc)**](forge-ci-zccache.md) | Compiler cache with a persistent daemon, file watcher and in-memory hash cache; cache hits 4.7x-6.0x faster than sccache 0.21 in its own CI benchmark, cold misses 1.3x-1.7x faster. | C | ✅ Holds up |
| [**sccache (shared compilation cache)**](mozilla-sccache.md) | Compiler-output cache that wraps rustc; helps clean CI builds of dependencies but cannot cache binaries, proc macros or incremental crates. | B | 🟡 Holds up in part |
