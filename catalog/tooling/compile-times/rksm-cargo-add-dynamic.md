# cargo-add-dynamic (wrap a dependency as a dylib for faster incremental builds)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Compile times](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> A cargo subcommand that wraps a heavy dependency in a dylib crate; its author measured a polars rebuild going from 2.9 s to 0.49 s on an M1, almost all of it link time.

| | |
|---|---|
| **Beats** | cargo build (dev profile) with the dependency linked statically, the default, using the platform's default linker on macOS |
| **Claimed result** | Incremental rebuild after a one-line change to a polars hello-world: static real 0m2.896s vs dynamic real 0m0.485s, 'a 5x improvement over the static version'. -Z time-passes: run_linker 2.352 s vs 0.202 s, total 2.511 s vs 0.346 s; cargo reports 2.64s vs 0.47s. With zld the static rebuild was 'around 2 seconds' and the dynamic one 'around 0.5 seconds'. About 6x by the time output (derived from page data) |
| **Workload** | A new crate depending on polars 0.23.2 with the csv-file, lazy, list, describe, rows, fmt, strings and temporal features; after a full build (about 25 s), one string literal in main.rs is changed and `time cargo build` (dev profile) is run, once with polars linked statically and once through a polars-dynamic wrapper crate with crate-type = ["dylib"]. |
| **Metric** | build time (incremental dev rebuild) |
| **Hardware** | MacBook Pro M1 (MacBookPro18,3), 32 GB RAM |
| **OS** | macOS |
| **Toolchain** | Stable cargo dev profile for the timings (nightly only for -Z time-passes); rustc version not stated |
| **Measured** | 2022-09-09 |
| **Last commit** | 2022-10-02 |
| **Platforms** | Wherever rustc can build dylibs (Linux, macOS, Windows); the binary then needs the dylib at run time |
| **Install** | cargo install cargo-add-dynamic, then cargo add-dynamic <crate> --features ... |
| **Links** | [repository](https://github.com/rksm/cargo-add-dynamic) · [documentation](https://robert.kra.hn/posts/2022-09-09-speeding-up-incremental-rust-compilation-with-dylibs/) · [benchmark](https://robert.kra.hn/posts/2022-09-09-speeding-up-incremental-rust-compilation-with-dylibs/) |

## Verdict

The single measurement holds up as described: an incremental rebuild of a polars hello-world fell from 2.896 s to 0.485 s on an M1 MacBook Pro, and -Z time-passes shows the saving is almost all in linking (2.352 s vs 0.202 s). But it is one crate, one run, on macOS with the default ld64 in 2022; the author notes zld already cut the static build to about 2 s, current linkers (lld, mold, the new Apple linker) shrink the gap further, and the approach breaks when two dylibs share a static dependency.

**Why tier C:** First-party blog post with the exact commands, the machine and polars version stated, but a single timing with `time cargo build`, no rustc version and no repeated runs.

## Use it when

- Incremental debug builds of a binary are dominated by linking a large dependency such as polars or bevy
- You can keep a static build for releases, switching with a feature flag as the post shows

## Skip it when

- Two wrapped dependencies share a static dependency (for example serde and serde_json): the build fails with 'cannot satisfy dependencies so A only shows up once'
- You already use a fast linker (lld, mold, wild) and the link step is small
- For release builds: you would ship extra shared libraries and lose cross-crate optimization

## How it is fast

It generates a <crate>-dynamic sub-package that re-exports the dependency with crate-type = ["dylib"] and points your Cargo.toml at it. The dependency's code then lives in a shared library, so after an edit the linker only resolves your crate against the dylib's symbol table instead of statically relinking all of polars into the binary; the post's time-passes output shows the link step falling from 2.35 s to 0.20 s.

## What it costs

- The binary needs the dylib at run time (found through the library search path)
- Rust dylibs have no stable ABI: the dylib and the binary must be built by the same compiler
- Dependents of the wrapped crate cannot be made to use the dylib without forking them (the diamond dependency problem)

## Problems with the evidence

- One measurement on one machine in September 2022 (`time cargo build`, a single run each)
- Measured on macOS with the default linker of the time; on Linux, rustc now uses lld by default on x86_64, which narrows the static linking cost
- The tool has had no commits since October 2022 and the generated wrapper pins the dependency version you pass
- Bevy's dynamic_linking feature applies the same idea to one crate and is covered in its own entry

## Evidence

<details>
<summary>16 quotes from the sources, checked 2026-12-08</summary>

> # real 0m2.896s
>
> — [robert.kra.hn/posts/2022-09-09-speeding-up-incremental-rust-compila…](https://robert.kra.hn/posts/2022-09-09-speeding-up-incremental-rust-compilation-with-dylibs/)

> # real 0m0.485s
>
> — [robert.kra.hn/posts/2022-09-09-speeding-up-incremental-rust-compila…](https://robert.kra.hn/posts/2022-09-09-speeding-up-incremental-rust-compilation-with-dylibs/)

> This is a 5x improvement over the static version!
>
> — [robert.kra.hn/posts/2022-09-09-speeding-up-incremental-rust-compila…](https://robert.kra.hn/posts/2022-09-09-speeding-up-incremental-rust-compilation-with-dylibs/)

> time: 2.352; rss: 105MB -> 105MB ( +0MB) run_linker
>
> — [robert.kra.hn/posts/2022-09-09-speeding-up-incremental-rust-compila…](https://robert.kra.hn/posts/2022-09-09-speeding-up-incremental-rust-compilation-with-dylibs/)

> time: 2.511; rss: 20MB -> 59MB ( +39MB) total
>
> — [robert.kra.hn/posts/2022-09-09-speeding-up-incremental-rust-compila…](https://robert.kra.hn/posts/2022-09-09-speeding-up-incremental-rust-compilation-with-dylibs/)

> Finished dev [unoptimized + debuginfo] target(s) in 2.64s
>
> — [robert.kra.hn/posts/2022-09-09-speeding-up-incremental-rust-compila…](https://robert.kra.hn/posts/2022-09-09-speeding-up-incremental-rust-compilation-with-dylibs/)

> time: 0.202; rss: 103MB -> 103MB ( +0MB) run_linker
>
> — [robert.kra.hn/posts/2022-09-09-speeding-up-incremental-rust-compila…](https://robert.kra.hn/posts/2022-09-09-speeding-up-incremental-rust-compilation-with-dylibs/)

> time: 0.346; rss: 20MB -> 56MB ( +36MB) total
>
> — [robert.kra.hn/posts/2022-09-09-speeding-up-incremental-rust-compila…](https://robert.kra.hn/posts/2022-09-09-speeding-up-incremental-rust-compilation-with-dylibs/)

> Finished dev [unoptimized + debuginfo] target(s) in 0.47s
>
> — [robert.kra.hn/posts/2022-09-09-speeding-up-incremental-rust-compila…](https://robert.kra.hn/posts/2022-09-09-speeding-up-incremental-rust-compilation-with-dylibs/)

> Switching to zld on my machine brings down the static compilation time to around 2 seconds while the dynamic compilation time stays at around 0.5 seconds.
>
> — [robert.kra.hn/posts/2022-09-09-speeding-up-incremental-rust-compila…](https://robert.kra.hn/posts/2022-09-09-speeding-up-incremental-rust-compilation-with-dylibs/)

> MacBooPro M1 (MacBookPro18,3), 32GB RAM
>
> — [robert.kra.hn/posts/2022-09-09-speeding-up-incremental-rust-compila…](https://robert.kra.hn/posts/2022-09-09-speeding-up-incremental-rust-compilation-with-dylibs/)

> The initial build is expected to take a while (on my computer1 about 25 seconds).
>
> — [robert.kra.hn/posts/2022-09-09-speeding-up-incremental-rust-compila…](https://robert.kra.hn/posts/2022-09-09-speeding-up-incremental-rust-compilation-with-dylibs/)

> cargo add polars --features csv-file,lazy,list,describe,rows,fmt,strings,temporal
>
> — [robert.kra.hn/posts/2022-09-09-speeding-up-incremental-rust-compila…](https://robert.kra.hn/posts/2022-09-09-speeding-up-incremental-rust-compilation-with-dylibs/)

> error: cannot satisfy dependencies so A only shows up once
>
> — [robert.kra.hn/posts/2022-09-09-speeding-up-incremental-rust-compila…](https://robert.kra.hn/posts/2022-09-09-speeding-up-incremental-rust-compilation-with-dylibs/)

> This cargo command allows to wrap dependencies as dylibs.
>
> — [github.com/rksm/cargo-add-dynamic/blob/87ba348888a84db25ea9ac725255…](https://github.com/rksm/cargo-add-dynamic/blob/87ba348888a84db25ea9ac725255bc8e37f56867/README.md)

> polars = { version = "0.23.2", features = ["csv-file", "lazy", "list", "describe", "rows", "fmt", "strings", "temporal"] }  [lib] crate-type = ["dylib"]
>
> — [github.com/rksm/cargo-add-dynamic/blob/87ba348888a84db25ea9ac725255…](https://github.com/rksm/cargo-add-dynamic/blob/87ba348888a84db25ea9ac725255bc8e37f56867/README.md)

</details>
