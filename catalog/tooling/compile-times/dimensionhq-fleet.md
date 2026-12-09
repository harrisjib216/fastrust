# Fleet (cargo build wrapper)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Compile times](README.md)</sub>

**Tier D** (directional only) · ❌ Doesn't hold up · Open source · `Rust` · `Apache-2.0` · 🔴 abandoned

> A cargo wrapper that claims builds 'up-to 5x faster' by configuring sccache, lld/zld and share-generics for you; no benchmark backs the number and the project has been inactive since 2023.

| | |
|---|---|
| **Beats** | cargo build with default settings |
| **Claimed result** | README: 'Compiling with Fleet is up-to 5x faster than with `cargo`' (no measurements published) |
| **Workload** | Not stated. The tool generates a Cargo configuration (rustc wrapper sccache, lld or zld linker flags, -Zshare-generics=y, codegen-units 512 for dev and 256 for release, incremental on for dev) and then runs cargo. |
| **Metric** | build time |
| **Toolchain** | Nightly rustc required (per src/main.rs); version not stated |
| **Last commit** | 2023-04-14 |
| **Platforms** | Linux, macOS and Windows (nightly Rust) |
| **Install** | cargo install --git https://github.com/dimensionhq/fleet fleet-rs (the get.fleet.rs installer is the README's other route) |
| **Links** | [repository](https://github.com/dimensionhq/fleet) · [benchmark](https://github.com/dimensionhq/fleet/blob/97c5bd2d92021b7f06cd18cb3d7f5ce38d29b4ae/README.md) |

## Verdict

The README's 'up-to 5x faster than with cargo' has no benchmark behind it anywhere in the repository: no project, machine, timings or method. Fleet itself writes a .cargo/config.toml that turns on sccache, lld (or zld on macOS), the nightly-only -Zshare-generics and very high codegen-units, settings anyone can apply directly; the project has been inactive since April 2023 and requires nightly rustc.

**Why tier D:** A single first-party sentence with no published measurement.

## Use it when

- Never as a dependency today; read its generated config as a checklist of build-speed settings to apply yourself

## Skip it when

- Any current project: lld is already the default linker on x86_64 Linux in recent stable Rust, zld is deprecated, and -Zshare-generics needs nightly
- Release builds: codegen-units = 256 trades runtime performance for compile speed

## How it is fast

It does not change the compiler: it writes a .cargo/config.toml that caches compilation with sccache, links with lld (zld on macOS), shares generic instantiations across crates with -Zshare-generics=y on nightly, and raises codegen-units to 512 (dev) and 256 (release) for more parallel code generation.

## What it costs

- Release profile with codegen-units = 256 and incremental off generates slower code than Cargo's default of 16 units
- sccache and alternative linkers must be installed separately

## Problems with the evidence

- No published benchmark: the 5x figure has no workload, machine or method
- Inactive since April 2023; the settings it applies have since been absorbed into, or superseded by, the default toolchain
- Requires nightly rustc

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-08</summary>

> [Fleet](https://fleet.rs) is a blazing fast build tool for Rust. Compiling with Fleet is up-to 5x faster than with `cargo`.
>
> — [github.com/dimensionhq/fleet/blob/97c5bd2d92021b7f06cd18cb3d7f5ce38…](https://github.com/dimensionhq/fleet/blob/97c5bd2d92021b7f06cd18cb3d7f5ce38d29b4ae/README.md)

> Fleet works by optimizing your builds using existing tooling available in the Rust ecosystem, including seamlessly integrating sccache, lld, zld, ramdisks (for those using WSL or HDD's) et al.
>
> — [github.com/dimensionhq/fleet/blob/97c5bd2d92021b7f06cd18cb3d7f5ce38…](https://github.com/dimensionhq/fleet/blob/97c5bd2d92021b7f06cd18cb3d7f5ce38d29b4ae/README.md)

> String::from("-Clink-arg=-fuse-ld=lld"),                     String::from("-Zshare-generics=y"),
>
> — [github.com/dimensionhq/fleet/blob/97c5bd2d92021b7f06cd18cb3d7f5ce38…](https://github.com/dimensionhq/fleet/blob/97c5bd2d92021b7f06cd18cb3d7f5ce38d29b4ae/src/core/config/cargo.rs)

> codegen_units: 256,
>
> — [github.com/dimensionhq/fleet/blob/97c5bd2d92021b7f06cd18cb3d7f5ce38…](https://github.com/dimensionhq/fleet/blob/97c5bd2d92021b7f06cd18cb3d7f5ce38d29b4ae/src/core/config/cargo.rs)

> codegen_units: 512,
>
> — [github.com/dimensionhq/fleet/blob/97c5bd2d92021b7f06cd18cb3d7f5ce38…](https://github.com/dimensionhq/fleet/blob/97c5bd2d92021b7f06cd18cb3d7f5ce38d29b4ae/src/core/config/cargo.rs)

> //! Note: As of now fleet only supports rustc nightly
>
> — [github.com/dimensionhq/fleet/blob/97c5bd2d92021b7f06cd18cb3d7f5ce38…](https://github.com/dimensionhq/fleet/blob/97c5bd2d92021b7f06cd18cb3d7f5ce38d29b4ae/src/main.rs)

</details>
