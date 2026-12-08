# Bitcode-only rlibs for LTO builds, no bitcode otherwise (Rust 1.45-1.46)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Compile times](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Ships with Rust · `Rust` · 🟢 active

> Since Rust 1.45-1.46, Cargo skips codegen for libraries used only by LTO and skips bitcode otherwise: LTO builds 4-20% faster, smaller target dirs.

| | |
|---|---|
| **Beats** | Cargo and rustc before Rust 1.45-1.46, which put both object code and compressed LLVM bitcode in every rlib whatever the profile's LTO setting |
| **Claimed result** | LTO builds 4% to 20% faster; debug builds 0% to 4.7% faster; at -j2 a project can be 20% faster but only 1% at -j32; target directory 20% to 30% smaller for debug builds and 11% to 19% smaller for LTO builds |
| **Workload** | Clean builds of a small number of real-world small and medium-sized projects, debug and LTO profiles, with 2 to 32 parallel jobs |
| **Metric** | build time; target directory size |
| **OS** | Linux |
| **Toolchain** | nightly 2020-06-21 |
| **Measured** | 2020-06 |
| **Platforms** | All targets |
| **Install** | Built into Cargo and rustc since Rust 1.45-1.46; no configuration (rustc flags -C embed-bitcode=no and -C linker-plugin-lto, which Cargo passes itself) |
| **Links** | [documentation](https://blog.rust-lang.org/inside-rust/2020/06/29/lto-improvements/) · [benchmark](https://blog.rust-lang.org/inside-rust/2020/06/29/lto-improvements/) |

## Verdict

The Cargo team measured LTO builds 4-20% faster and debug builds 0-4.7% faster on a handful of real projects, with target directories 20-30% smaller for debug builds. Cargo's half shipped in 1.45 and the post says the bulk of the gains arrived with 1.46 (2020), so every current toolchain already has it.

**Why tier B:** The rust-lang project (Cargo team) measuring its own change on a small number of real-world projects, reported as ranges without a published benchmark list or hardware.

## Use it when

- Always on; nothing to enable

## Skip it when

- Builds at high parallelism see little change (1% at -j32 in the post)
- Passing -C embed-bitcode=no by hand breaks LTO; let Cargo choose the flags

## How it is fast

rlibs used to carry both machine code (for normal linking) and compressed LLVM bitcode (for LTO), so every build paid for whichever half it didn't use. Cargo now tells rustc which one the profile needs: with LTO, dependencies are emitted as bitcode only (-C linker-plugin-lto), skipping their expensive code generation; without LTO, bitcode is not embedded at all (-C embed-bitcode=no), saving the time to write it and the disk space.

## What it costs

- None for users; bitcode is now stored uncompressed inside object files, which the post says is sometimes slightly faster and sometimes slower

## Problems with the evidence

- Ranges from a small number of projects measured in June 2020 on an unnamed Linux machine; no per-project table is published
- The gain shrinks as parallel jobs increase, because code generation was a smaller share of wall time at high core counts

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-08</summary>

> These were recorded with the 2020-06-21 nightly release on Linux with parallel job settings between 2 and 32.
>
> — [blog.rust-lang.org/inside-rust/2020/06/29/lto-improvements/](https://blog.rust-lang.org/inside-rust/2020/06/29/lto-improvements/)

> The performance wins for debug builds were anywhere from 0% to 4.7% faster.
>
> — [blog.rust-lang.org/inside-rust/2020/06/29/lto-improvements/](https://blog.rust-lang.org/inside-rust/2020/06/29/lto-improvements/)

> LTO builds were recorded anywhere from 4% to 20% faster.
>
> — [blog.rust-lang.org/inside-rust/2020/06/29/lto-improvements/](https://blog.rust-lang.org/inside-rust/2020/06/29/lto-improvements/)

> A project built with -j2 can be 20% faster, whereas the same project at -j32 would only be 1% faster.
>
> — [blog.rust-lang.org/inside-rust/2020/06/29/lto-improvements/](https://blog.rust-lang.org/inside-rust/2020/06/29/lto-improvements/)

> The overall target directory size is typically 20% to 30% smaller for debug builds. LTO builds did not see as much of an improvement, ranging from 11% to 19% smaller.
>
> — [blog.rust-lang.org/inside-rust/2020/06/29/lto-improvements/](https://blog.rust-lang.org/inside-rust/2020/06/29/lto-improvements/)

> If the project is using LTO, then Cargo will instruct rustc to not place object code in the rlib files, avoiding the expensive code generation step.
>
> — [blog.rust-lang.org/inside-rust/2020/06/29/lto-improvements/](https://blog.rust-lang.org/inside-rust/2020/06/29/lto-improvements/)

> The bulk of the improvements will be found in the 1.46 stable release
>
> — [blog.rust-lang.org/inside-rust/2020/06/29/lto-improvements/](https://blog.rust-lang.org/inside-rust/2020/06/29/lto-improvements/)

> When doing an LTO build, Cargo will now instruct rustc not to perform codegen when possible. This may result in a faster build and use less disk space.
>
> — [doc.rust-lang.org/cargo/CHANGELOG.html](https://doc.rust-lang.org/cargo/CHANGELOG.html)

</details>
