# Deferred codegen for mostly-unused dependencies (-Zhint-mostly-unused, nightly)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Compile times](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Ships with Rust · `Rust` · 🟢 active

> Nightly hint that makes rustc skip code generation for a dependency's unused functions; clean release builds 23-51% faster with windows, rustix, x11rb or aws-sdk-ec2.

| | |
|---|---|
| **Beats** | cargo build --release with default rustc behaviour, which generates code for every non-generic, non-#[inline] item of a dependency whether or not the program calls it |
| **Claimed result** | Clean release builds with the hint on one dependency: windows with all Graphics/UI features 18.3s to 10.7s (-42%); windows with all features 3m 48s to 2m 55s (-23%); rustix with all-apis 5.9s to 4.3s (-27%); x11rb and x11rb-protocol 5.3s to 2.6s (-51%); aws-sdk-ec2 4m 07s to 2m 04s (-50%). The windows crate itself goes from 15.1s, 49% of it codegen, to 7.5s, 1% codegen |
| **Workload** | Clean release builds (cargo build -r) of a crate that depends on one large API crate, with and without the hint on that dependency: windows with two feature sets, rustix with all-apis, x11rb with x11rb-protocol, and aws-sdk-ec2 |
| **Metric** | build time |
| **Toolchain** | nightly rustc and Cargo of July 2025 with -Zprofile-hint-mostly-unused and hint-mostly-unused = true set on the dependency's release profile |
| **Measured** | 2025-07 |
| **Platforms** | All targets, nightly only |
| **Install** | [profile.release.package.<dependency>] hint-mostly-unused = true, then cargo +nightly -Zprofile-hint-mostly-unused build -r; or [hints] mostly-unused = true in the dependency's own Cargo.toml |
| **Links** | [documentation](https://doc.rust-lang.org/nightly/cargo/reference/unstable.html#profile-hint-mostly-unused-option) · [benchmark](https://blog.rust-lang.org/inside-rust/2025/07/15/call-for-testing-hint-mostly-unused/) |

## Verdict

The Rust project's call for testing shows clean release builds 23-51% faster for crates that use a small part of windows, rustix, x11rb or aws-sdk-ec2. The gain is limited to builds that compile the dependency, the hint makes builds slower when applied to crates whose API is mostly used, and it is still nightly-only in December 2026, 17 months after the call for testing.

**Why tier B:** The Rust project measuring its own toolchain change on five named dependency setups; one table of single timings, with no hardware or OS stated.

## Use it when

- Nightly builds that depend on a huge API crate (windows, aws-sdk-*, x11rb, rustix with all-apis) and call only a small part of it
- Clean and CI builds, where the dependency is compiled every time
- You maintain such a crate: [hints] mostly-unused = true is ignored by older and stable Cargo, so it costs no MSRV

## Skip it when

- Stable toolchains: Cargo ignores the profile option with a warning unless -Zprofile-hint-mostly-unused is passed
- Crates whose API is mostly used, or used by several crates or test binaries: deferred code is generated again in each, which the post says can make builds much slower
- As a blanket setting for all dependencies or through RUSTFLAGS; Cargo has a blanket_hint_mostly_unused lint against it
- Incremental rebuilds of only your own crate: the win comes from building the dependency

## How it is fast

rustc normally generates machine code for every non-generic, non-inline function of a library crate when it compiles that crate, and the linker later throws away the functions nothing calls. With the hint, rustc defers code generation for the crate's functions until a dependent crate calls them, using the same mechanism as cross-crate inlining, so functions that are never called are never compiled. For API crates with thousands of bindings, such as windows or an AWS SDK, codegen was about half the crate's build time.

## What it costs

- Misapplied, it slows builds down, because deferred functions are compiled again in every crate that uses them
- Needs nightly rustc and Cargo
- Profile settings only take effect in the top-level crate, so each application has to set them for each profile it builds

## Problems with the evidence

- One table of single timings from a call for testing; hardware, OS and core count are not stated
- Every setup is a hand-picked best case: a crate that uses a small part of one huge dependency
- Still nightly-only in December 2026: Cargo's changelog lists hint-mostly-unused work under unstable features through the 1.101 cycle, with no stabilization

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-05</summary>

> Some build timings for clean release builds of a crate depending on various specific large API crates:
>
> — [blog.rust-lang.org/inside-rust/2025/07/15/call-for-testing-hint-mos…](https://blog.rust-lang.org/inside-rust/2025/07/15/call-for-testing-hint-mostly-unused/)

> all Graphics/UI features 18.3s 10.7s -42%
>
> — [blog.rust-lang.org/inside-rust/2025/07/15/call-for-testing-hint-mos…](https://blog.rust-lang.org/inside-rust/2025/07/15/call-for-testing-hint-mostly-unused/)

> all features 3m 48s 2m 55s -23%
>
> — [blog.rust-lang.org/inside-rust/2025/07/15/call-for-testing-hint-mos…](https://blog.rust-lang.org/inside-rust/2025/07/15/call-for-testing-hint-mostly-unused/)

> all-apis feature 5.9s 4.3s -27%
>
> — [blog.rust-lang.org/inside-rust/2025/07/15/call-for-testing-hint-mos…](https://blog.rust-lang.org/inside-rust/2025/07/15/call-for-testing-hint-mostly-unused/)

> x11rb-protocol 5.3s 2.6s -51%
>
> — [blog.rust-lang.org/inside-rust/2025/07/15/call-for-testing-hint-mos…](https://blog.rust-lang.org/inside-rust/2025/07/15/call-for-testing-hint-mostly-unused/)

> aws-sdk-ec2 4m 07s 2m 04s -50%
>
> — [blog.rust-lang.org/inside-rust/2025/07/15/call-for-testing-hint-mos…](https://blog.rust-lang.org/inside-rust/2025/07/15/call-for-testing-hint-mostly-unused/)

> goes from building in 15.1s of which 49% is codegen, to building in 7.5s of which 1% is codegen.
>
> — [blog.rust-lang.org/inside-rust/2025/07/15/call-for-testing-hint-mos…](https://blog.rust-lang.org/inside-rust/2025/07/15/call-for-testing-hint-mostly-unused/)

> Note that this option does not provide a universal performance improvement for every crate; if used when not applicable, this option can make builds much slower.
>
> — [blog.rust-lang.org/inside-rust/2025/07/15/call-for-testing-hint-mos…](https://blog.rust-lang.org/inside-rust/2025/07/15/call-for-testing-hint-mostly-unused/)

> In particular, this hint will probably regress compile time if applied to crates whose API surface is mostly used, and/or used in multiple different crates or binaries
>
> — [blog.rust-lang.org/inside-rust/2025/07/15/call-for-testing-hint-mos…](https://blog.rust-lang.org/inside-rust/2025/07/15/call-for-testing-hint-mostly-unused/)

> Also note that this only provides a performance win if you are building the dependency. If you're only rebuilding the top-level crate, this won't help.
>
> — [blog.rust-lang.org/inside-rust/2025/07/15/call-for-testing-hint-mos…](https://blog.rust-lang.org/inside-rust/2025/07/15/call-for-testing-hint-mostly-unused/)

> This option can substantially speed up compilation if applied to a large dependency where the majority of the dependency does not get used. This flag may slow down compilation in other cases.
>
> — [doc.rust-lang.org/nightly/unstable-book/compiler-flags/hint-mostly-…](https://doc.rust-lang.org/nightly/unstable-book/compiler-flags/hint-mostly-unused.html)

> To enable this feature, pass -Zprofile-hint-mostly-unused. However, since this option is a hint, using it without passing -Zprofile-hint-mostly-unused will only warn and ignore the profile option.
>
> — [doc.rust-lang.org/nightly/cargo/reference/unstable.html](https://doc.rust-lang.org/nightly/cargo/reference/unstable.html)

> The blanket_hint_mostly_unused lint warns when this setting is applied to all dependencies.
>
> — [doc.rust-lang.org/nightly/cargo/reference/unstable.html](https://doc.rust-lang.org/nightly/cargo/reference/unstable.html)

> -Zprofile-hint-mostly-unused: write docs as end-user documentation.
>
> — [doc.rust-lang.org/nightly/cargo/CHANGELOG.html](https://doc.rust-lang.org/nightly/cargo/CHANGELOG.html)

</details>
