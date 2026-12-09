# Bevy dynamic_linking feature

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Compile times](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Cargo feature that links Bevy as a shared library during development so a rebuild doesn't relink the engine; Bevy calls it its biggest compile-time win but has no current numbers.

| | |
|---|---|
| **Beats** | Bevy statically linked into the game binary (the default), so every rebuild relinks the whole engine |
| **Claimed result** | Release notes of the version that added the feature: "significantly reduces iterative compile times" for a change to the 3d_scene example, shown only in a chart. Earlier, before the feature existed: iterative compile times from ~6 seconds to ~0.6 seconds by dynamically linking app plugins on a 2013 MacBook Pro without LLD |
| **Workload** | Rebuild after a small change to an example (3d_scene in the 0.4 chart), with the fast-compiles configuration (LLD, nightly, generic sharing) in both cases. |
| **Metric** | build time (iterative rebuild) |
| **Hardware** | 2013 MacBook Pro for the 0.1 anecdote; not stated for the 0.4 chart |
| **OS** | macOS for the 0.1 anecdote |
| **Toolchain** | Nightly rustc with LLD and share-generics (the 2020 "fast compiles" config) for the 0.4 chart; no LLD for the 0.1 anecdote |
| **Measured** | 2020-12 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux, macOS and Windows desktop development builds; not for web or release builds |
| **Install** | cargo run --features bevy/dynamic_linking, or cargo add bevy -F dynamic_linking |
| **Links** | [repository](https://github.com/bevyengine/bevy) · [documentation](https://bevy.org/learn/quick-start/getting-started/setup/) · [benchmark](https://bevy.org/news/bevy-0-4/) |

## Verdict

Bevy's setup guide calls it "the most impactful compilation time decrease", but the only published measurements are from 2020: a release-notes chart with no values printed and a drop from ~6 seconds to ~0.6 seconds that came from dynamically linking app plugins on macOS without LLD, before the feature existed. The mechanism is sound; the size of the win on current Bevy, linkers and toolchains is unmeasured.

**Why tier D:** First-party; the Bevy 0.4 comparison is a chart without printed values, and the only number in text is a 2020 anecdote for a related mechanism.

## Use it when

- Iterating on a Bevy game in debug builds on Linux, macOS or Windows
- Your platform's linker is slow, so relinking the engine dominates rebuilds

## Skip it when

- Release builds: you would have to ship libbevy_dylib alongside the game, some optimizations are lost and the game can get bigger
- Web (wasm) targets
- Already using a fast linker such as mold; Bevy's guide notes, unsourced, that disabling dynamic_linking may improve mold's performance

## How it is fast

With the feature on, the bevy_dylib crate builds the engine as a dylib once. A rebuild after editing game code then links the small game binary against that library instead of statically linking all of Bevy and its dependencies into the executable again, which is most of the work in an iterative rebuild of a small game.

## What it costs

- Must be turned off for shipped builds
- On Windows it needs the recommended dependency optimizations or the build fails with "too many exported symbols"; cargo test --doc needs rustc's target libdir on PATH
- Generic code is still monomorphized into the game crate

## Problems with the evidence

- No published numbers for any Bevy release after 0.4 (December 2020); linkers have since become much faster (lld is the default on x86_64 Linux, mold and wild exist)
- The ~6 s to ~0.6 s figure predates the feature and measured dynamically linked app plugins, not the engine as a dylib
- Only iterative rebuilds benefit; clean builds are not faster

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-08</summary>

> This is the most impactful compilation time decrease! You can compile bevy as dynamic library, preventing it from having to be statically linked each time you rebuild your project.
>
> — [bevy.org/learn/quick-start/getting-started/setup/](https://bevy.org/learn/quick-start/getting-started/setup/)

> Shipping your game with dynamic linking enabled is not recommended because it requires you to include libbevy_dylib alongside your game, it prevents certain optimizations, and can increase the size of your game.
>
> — [bevy.org/learn/quick-start/getting-started/setup/](https://bevy.org/learn/quick-start/getting-started/setup/)

> Disabling bevy/dynamic_linking may improve Mold's performance.
>
> — [bevy.org/learn/quick-start/getting-started/setup/](https://bevy.org/learn/quick-start/getting-started/setup/)

> discovered that you can force Bevy to dynamically link.
>
> — [bevy.org/news/bevy-0-4/](https://bevy.org/news/bevy-0-4/)

> This significantly reduces iterative compile times. Check out how long it takes to compile a change made to the 3d_scene.rs example with the Fast Compiles Config and dynamic linking:
>
> — [bevy.org/news/bevy-0-4/](https://bevy.org/news/bevy-0-4/)

> On my 2013 MacBook Pro running MacOS (with no LLD), I was able to drop iterative Bevy compile times from ~6 seconds to ~0.6 seconds by dynamically linking app plugins.
>
> — [bevy.org/news/introducing-bevy/](https://bevy.org/news/introducing-bevy/)

</details>
