# Microsoft Quantum Development Kit (Q# compiler and language service, Rust rewrite)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Ships with Rust · `Rust (compiled to WebAssembly for VS Code and the browser, native for Python wheels), with TypeScript and Python front-ends` · `MIT` · 🟢 active

> Microsoft's Rust rewrite of the Q# toolchain; launch post claims 100x smaller (180MB to ~700KB) and 100x faster, backed only by anecdotes.

| | |
|---|---|
| **Beats** | The previous ('classic') .NET-based Quantum Development Kit: the C#/F# Q# compiler, its NuGet project SDK and C++ simulator |
| **Claimed result** | 'over 100x smaller, over 100x faster'; install size: existing QDK 'over 180MB of binaries' vs VSIX 'around 700KB' plus 'around another 1.3MB' for the pip packages; compile times from 'minutes' to 'milliseconds'; build pipelines from 'between 2 - 3 hours' to 'around 10 mins' |
| **Workload** | Unspecified Q# programs compiled in the old and new QDK; installed size after building a simple Q# project; the team's CI build-test-publish pipeline. |
| **Metric** | installed size, compile latency, CI pipeline duration |
| **Measured** | 2023-09-19 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Windows, macOS, Linux and the browser (VS Code for the Web) |
| **Install** | Install the 'Microsoft Quantum Development Kit' VS Code extension, or pip install qdk |
| **Links** | [repository](https://github.com/microsoft/qsharp) · [documentation](https://learn.microsoft.com/azure/quantum/) · [benchmark](https://devblogs.microsoft.com/qsharp/introducing-the-azure-quantum-development-kit-preview/) |

## Verdict

The September 2023 launch post's '100x faster, 100x smaller' rests on install size (over 180MB for the old QDK against a VSIX of around 700KB plus around 1.3MB of Python packages, roughly 250x (derived from page data)) and on anecdotes: unnamed programs that took 'minutes' to compile now take 'milliseconds', and CI fell from 2 - 3 hours to around 10 mins. No program, timing method or hardware is given, the CI figure measures a repository reorganisation as much as Rust and the comparison was never repeated with published methodology.

**Why tier D:** First-party launch blog with rounded, directional numbers; no benchmark programs, methodology, hardware or toolchain are published for the speed claim.

## Use it when

- You write Q# and want the toolchain Microsoft is actively developing (commits through 2026-12)
- You want Q# tooling that runs fully in the browser or installs in seconds

## Skip it when

- You need a quantum circuit transpiler for Qiskit or OpenQASM pipelines; this is a Q# language toolchain, not a drop-in for those

## How it is fast

The compiler, language service and simulator are one Rust codebase built to WebAssembly (via wasm-bindgen) for the editor and browser and to native code for Python, replacing a stack of .NET runtime, F# parser libraries, C++ simulator and NuGet SDK pieces that had to be downloaded and initialised. Without that start-up and interop overhead, language-service operations run on every keystroke.

## What it costs

- Not entirely backwards compatible with the classic QDK; older Q# projects and .NET host programs need migration

## Problems with the evidence

- The size and speed figures are rounded marketing numbers from the launch post with no named programs, hardware or timings
- The preview shipped without features of the existing QDK (multi-file programs among them) and was 'not entirely backwards compatible', so part of the size gap is scope
- The CI comparison mixes the language change with consolidating several repositories into one

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-09</summary>

> 100x faster, 100x smaller, and it runs in the browser!
>
> — [devblogs.microsoft.com/qsharp/introducing-the-azure-quantum-develop…](https://devblogs.microsoft.com/qsharp/introducing-the-azure-quantum-development-kit-preview/)

> The "TL;DR" is that we rewrote it (mostly) in Rust which compiles to WebAssembly for VS Code or the web, and to native binaries for Python. It's over 100x smaller, over 100x faster
>
> — [devblogs.microsoft.com/qsharp/introducing-the-azure-quantum-develop…](https://devblogs.microsoft.com/qsharp/introducing-the-azure-quantum-development-kit-preview/)

> the existing QDK results in over 180MB of binaries locally once a project is fully built and all dependencies installed. The VSIX package for our new VS Code extension is currently around 700KB and includes everything needed for Q# development in VS Code. (If you 'pip install' our Python packages to work with Q# via Python, that's around another 1.3MB).
>
> — [devblogs.microsoft.com/qsharp/introducing-the-azure-quantum-develop…](https://devblogs.microsoft.com/qsharp/introducing-the-azure-quantum-development-kit-preview/)

> We have examples of programs that would take minutes to compile in the existing QDK. Those same programs are now measured in milliseconds in the new QDK.
>
> — [devblogs.microsoft.com/qsharp/introducing-the-azure-quantum-develop…](https://devblogs.microsoft.com/qsharp/introducing-the-azure-quantum-development-kit-preview/)

> The build pipelines for the existing QDK take between 2 - 3 hours to complete, are fragile, and issues often require coordinated check-ins across multiple repos. For the new QDK, all code is in one repo, and we build, test, and push live to our online playground in around 10 mins on every commit to main.
>
> — [devblogs.microsoft.com/qsharp/introducing-the-azure-quantum-develop…](https://devblogs.microsoft.com/qsharp/introducing-the-azure-quantum-development-kit-preview/)

> besides the .NET runtime itself, there are some F# library dependencies in the parser, some C++ multi-threading library dependencies in the simulator, some NuGet dependencies for the Q# project SDK
>
> — [devblogs.microsoft.com/qsharp/introducing-the-azure-quantum-develop…](https://devblogs.microsoft.com/qsharp/introducing-the-azure-quantum-development-kit-preview/)

> build for WebAssembly (via wasm-bindgen) to run in the browser
>
> — [devblogs.microsoft.com/qsharp/introducing-the-azure-quantum-develop…](https://devblogs.microsoft.com/qsharp/introducing-the-azure-quantum-development-kit-preview/)

> The language service is so fast, most operations are done on every keystroke and feel instant.
>
> — [devblogs.microsoft.com/qsharp/introducing-the-azure-quantum-develop…](https://devblogs.microsoft.com/qsharp/introducing-the-azure-quantum-development-kit-preview/)

> license = "MIT"
>
> — [github.com/microsoft/qsharp/blob/33bd1cafc4b7c17ff914a4abe580d7f446…](https://github.com/microsoft/qsharp/blob/33bd1cafc4b7c17ff914a4abe580d7f446899920/Cargo.toml)

> it was clear some of the technologies and features would be a challenge to bring along
>
> — [devblogs.microsoft.com/qsharp/introducing-the-azure-quantum-develop…](https://devblogs.microsoft.com/qsharp/introducing-the-azure-quantum-development-kit-preview/)

> we still have several features to add before we get to our 'stable' release, some of the main ones being: Multi-file support
>
> — [devblogs.microsoft.com/qsharp/introducing-the-azure-quantum-develop…](https://devblogs.microsoft.com/qsharp/introducing-the-azure-quantum-development-kit-preview/)

> Being not entirely backwards compatible with the existing QDK
>
> — [devblogs.microsoft.com/qsharp/introducing-the-azure-quantum-develop…](https://devblogs.microsoft.com/qsharp/introducing-the-azure-quantum-development-kit-preview/)

</details>
