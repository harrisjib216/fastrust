# Koto (embedded scripting language)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Embedded scripting](README.md)</sub>

**Tier D** (directional only) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · 🟢 active

> Lua-influenced scripting language in pure Rust that claims performance similar to other Rust engines; it sorted Rust objects 3.2x slower than Lua 5.5 via mlua.

| | |
|---|---|
| **Beats** | Lua through mlua, in script-bench-rs, the comparison Koto's docs link: vendored Lua 5.5 and Luau with its JIT backend through mlua 0.12.2 in the October 2026 run, Lua 5.4 through mlua 0.10.5 in the June 2025 run |
| **Claimed result** | Koto docs: 'similar performance to other embedded scripting languages for Rust', citing script-bench-rs; the multi-threaded runtime costs ~5-10%. script-bench-rs chart (2026-10-03, koto 0.16.1, mlua 0.12.2, Apple M5 Max, rustc 1.99.0), time to build and quicksort 10,000 Rust objects read from the bar labels: koto 49.33 ms vs mlua Lua 5.5 15.47 ms (3.2x slower) and mlua Luau JIT 11.82 ms (4.2x slower), rquickjs 36.38 ms, boa 79.99 ms, rhai 112.02 ms (derived from page data); June 2025 chart (koto 0.15.3, mlua 0.10.5, Ubuntu 25.04 on m6i.16xlarge, rustc 1.87.0): koto 143.57 ms vs Lua 5.4 47.96 ms (3.0x slower) and Luau 24.55 ms (5.8x slower) (derived from page data) |
| **Workload** | script-bench-rs: a script creates 10,000 RustData objects (Rust strings of 8 to 23 random hex characters, built through a registered constructor), quicksorts them in script with every comparison calling into Rust through the object's less-than implementation, and returns the list; Criterion with 10 samples, the bar is cargo-criterion's typical estimate. Script compilation is outside the timed loop. |
| **Metric** | time |
| **Hardware** | Apple M5 Max (October 2026); AWS m6i.16xlarge (June 2025) |
| **OS** | macOS 27.0 (2026); Ubuntu 25.04 (2025) |
| **Toolchain** | rustc 1.99.0 (2026) and 1.87.0 (2025), cargo criterion with a bench profile of opt-level 3, fat LTO and codegen-units 1; Koto's default single-threaded runtime |
| **Measured** | 2026-10-03 |
| **Last commit** | 2026-08-06 |
| **Platforms** | Any Rust target; tested against the latest stable rustc |
| **Install** | cargo add koto |
| **Links** | [repository](https://github.com/koto-lang/koto) · [documentation](https://docs.rs/koto) · [benchmark](https://github.com/khvzak/script-bench-rs/blob/3ac743a27b8012857d2ad3d847005fc16aef8804/README.md) |

## Verdict

Koto's docs claim 'similar performance to other embedded scripting languages for Rust' and cite script-bench-rs. In that suite's October 2026 run Koto 0.16.1 took 49.33 ms to build and sort 10,000 Rust objects, 3.2x slower than Lua 5.5 through mlua (15.47 ms) and 4.2x slower than Luau (11.82 ms); it beat boa (1.6x) and Rhai (2.3x) and trailed rquickjs (1.36x). The June 2025 run gives the same picture, 3.0x slower than Lua 5.4. 'Similar' holds against the other pure-Rust interpreters, not against the default.

**Why tier D:** The numbers exist only as a chart image, in a suite written by mlua's author (the Koto benchmark was contributed by Koto's author); the code, rustc version, machine and bench profile are public, but no number is in text.

## Use it when

- You want a small, expressive pure-Rust language with iterator-centred syntax and no C toolchain
- Your alternative is Rhai or boa: Koto was 2.3x faster than Rhai and 1.6x faster than boa on script-bench-rs's sort

## Skip it when

- Script speed matters and Lua is acceptable: Lua 5.5 through mlua was 3.2x faster and Luau 4.2x faster on the same benchmark
- You need a stable language and API: Koto is pre-1.0 and tested only against the latest stable rustc

## How it is fast

Scripts compile to bytecode for a register-based virtual machine, and the default runtime is single-threaded, avoiding the synchronization that costs the multi-threaded runtime about 5-10%. Host objects are exposed through a derive-based object trait, so comparisons call straight into Rust.

## What it costs

- Slower than Lua or Luau through mlua on the one published workload
- The multi-threaded runtime, needed to share values across threads, costs about 5-10% by Koto's own estimate
- Small ecosystem and a pre-1.0 language that still changes between releases

## Problems with the evidence

- The only numbers are the printed labels of a PNG bar chart from a suite written by mlua's author, from 10 samples per engine
- One workload, dominated by object creation and comparisons that call into Rust; pure in-script computation is not measured
- The 2026 and 2025 runs used different machines (Apple M5 Max on macOS, an m6i.16xlarge on Ubuntu) and different Lua versions, so only ratios within a run compare
- Koto 0.16.1 was measured; the repository is at 0.17.0, unreleased, with no newer numbers

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-08</summary>

> Koto's runtime is fast enough for many applications, with similar performance to other embedded scripting languages for Rust (see [here][script-bench-rs] for a comparison).
>
> — [github.com/koto-lang/koto/blob/c579dcd02f015e0855d9495d10c7a4479fb8…](https://github.com/koto-lang/koto/blob/c579dcd02f015e0855d9495d10c7a4479fb82b0c/crates/cli/docs/about.md)

> The multi-threaded runtime is available via a [feature flag][api-multi-threaded], but comes with a runtime performance cost typically in the range of ~5-10%.
>
> — [github.com/koto-lang/koto/blob/c579dcd02f015e0855d9495d10c7a4479fb8…](https://github.com/koto-lang/koto/blob/c579dcd02f015e0855d9495d10c7a4479fb82b0c/crates/cli/docs/about.md)

> //! Contains Koto's compiler and its bytecode operations
>
> — [github.com/koto-lang/koto/blob/c579dcd02f015e0855d9495d10c7a4479fb8…](https://github.com/koto-lang/koto/blob/c579dcd02f015e0855d9495d10c7a4479fb82b0c/crates/bytecode/src/lib.rs)

> Koto is under active development, and tested against the latest stable release of Rust.
>
> — [github.com/koto-lang/koto/blob/c579dcd02f015e0855d9495d10c7a4479fb8…](https://github.com/koto-lang/koto/blob/c579dcd02f015e0855d9495d10c7a4479fb82b0c/README.md)

> | OS | macOS 27.0, Apple M5 Max | | rustc | v1.99.0 | | boa | v0.22.0 | | koto | v0.16.1 | | mlua | v0.12.2 |
>
> — [github.com/khvzak/script-bench-rs/blob/3ac743a27b8012857d2ad3d84700…](https://github.com/khvzak/script-bench-rs/blob/3ac743a27b8012857d2ad3d847005fc16aef8804/README.md)

> !Sort Rust objects
>
> — [github.com/khvzak/script-bench-rs/blob/3ac743a27b8012857d2ad3d84700…](https://github.com/khvzak/script-bench-rs/blob/3ac743a27b8012857d2ad3d847005fc16aef8804/README.md)

> mlua_lua55 = ["mlua/lua55", "mlua/vendored"] mlua_luau = ["mlua/luau-jit"]
>
> — [github.com/khvzak/script-bench-rs/blob/3ac743a27b8012857d2ad3d84700…](https://github.com/khvzak/script-bench-rs/blob/3ac743a27b8012857d2ad3d847005fc16aef8804/Cargo.toml)

> [profile.bench] opt-level = 3 lto = "fat" codegen-units = 1
>
> — [github.com/khvzak/script-bench-rs/blob/3ac743a27b8012857d2ad3d84700…](https://github.com/khvzak/script-bench-rs/blob/3ac743a27b8012857d2ad3d847005fc16aef8804/Cargo.toml)

> config = Criterion::default().sample_size(10);
>
> — [github.com/khvzak/script-bench-rs/blob/3ac743a27b8012857d2ad3d84700…](https://github.com/khvzak/script-bench-rs/blob/3ac743a27b8012857d2ad3d847005fc16aef8804/benches/koto.rs)

> for _ in 0..10000
>
> — [github.com/khvzak/script-bench-rs/blob/3ac743a27b8012857d2ad3d84700…](https://github.com/khvzak/script-bench-rs/blob/3ac743a27b8012857d2ad3d847005fc16aef8804/scripts/sort_userdata.koto)

> | OS       | Ubuntu 25.04, m6i.16xlarge    | | rustc    | v1.87.0                       |
>
> — [github.com/khvzak/script-bench-rs/blob/277e51fa9d21cb89c97de697b698…](https://github.com/khvzak/script-bench-rs/blob/277e51fa9d21cb89c97de697b6985595300f199f/README.md)

> | koto     | v0.15.3                       | | mlua     | v0.10.5                       |
>
> — [github.com/khvzak/script-bench-rs/blob/277e51fa9d21cb89c97de697b698…](https://github.com/khvzak/script-bench-rs/blob/277e51fa9d21cb89c97de697b6985595300f199f/README.md)

> [Benchmarks]: https://github.com/khvzak/script-bench-rs
>
> — [github.com/mlua-rs/mlua/blob/cbd45a79ffdcf424314eaf43b51dcb6807ef52…](https://github.com/mlua-rs/mlua/blob/cbd45a79ffdcf424314eaf43b51dcb6807ef5297/README.md)

> authors = ["Aleksandr Orlenko
>
> — [github.com/mlua-rs/mlua/blob/cbd45a79ffdcf424314eaf43b51dcb6807ef52…](https://github.com/mlua-rs/mlua/blob/cbd45a79ffdcf424314eaf43b51dcb6807ef5297/Cargo.toml)

</details>
