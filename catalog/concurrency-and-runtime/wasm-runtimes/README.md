# WebAssembly runtimes

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md)</sub>

**The default:** Wasmtime (Cranelift compiler).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**PolkaVM (RISC-V based sandboxed VM with a recompiler)**](paritytech-polkavm.md) | Sandboxed RISC-V VM built for Polkadot smart contracts whose single-pass recompiler started and ran guests 2.1x to 8.7x faster than Wasmtime end to end, while matching Cranelift on execution alone. | A | ✅ Holds up |
| [**Wasmi (WebAssembly interpreter, 2.0)**](wasmi-labs-wasmi.md) | WebAssembly interpreter with a Wasmtime-like API; starts modules about 45x faster than Wasmtime's Cranelift JIT (850x+ lazily) but runs code 5.6x to 9.2x slower. | A | ✅ Holds up |
| [**Winch (Wasmtime's baseline compiler, Strategy::Winch)**](bytecodealliance-wasmtime-winch.md) | Wasmtime's single-pass baseline compiler: compiles and instantiates modules 5.5x to 6.5x faster than Cranelift, and its code runs 2x to 2.4x slower. | A | ✅ Holds up |
| [**regalloc2 (Cranelift's register allocator)**](bytecodealliance-regalloc2.md) | Backtracking register allocator, ported from IonMonkey, that replaced regalloc.rs in Cranelift in 2022: about 20% faster compiles and up to 10-20% faster generated code. | C | ✅ Holds up |
| [**Stitch (makepad-stitch, threaded-code Wasm interpreter)**](makepad-stitch.md) | Experimental threaded-code Wasm interpreter; starts modules over 100x faster than Wasmtime but runs 8x to 17x slower, and Wasmi 2.0 now outruns it on both counts. | A | 🟡 Holds up in part |
| [**Wasmer (Cranelift, Singlepass and LLVM backends)**](wasmerio-wasmer.md) | Wasm runtime with three backends: ties Wasmtime when both use Cranelift, while Singlepass compiles 10x faster but runs 2.3x to 3.6x slower. | A | 🟡 Holds up in part |
| [**DLR wasm-interpreter (in-place WebAssembly interpreter, on microcontrollers)**](dlr-ft-wasm-interpreter.md) | Minimal no_std in-place Wasm interpreter from DLR; on four MCUs it ran CoreMark 9-13x slower than WAMR's C interpreter, though with a small footprint. | B | 🟡 Holds up in part |
| [**Pulley (Wasmtime's portable bytecode interpreter)**](bytecodealliance-wasmtime-pulley.md) | Wasmtime's portable interpreter: runs where Cranelift has no backend, but executes 16x-21x slower than Cranelift and 2.2x-2.9x slower than Wasmi, and starts up as slowly as Cranelift. | B | 🟡 Holds up in part |
| [**Wizer (WebAssembly pre-initializer)**](bytecodealliance-wizer.md) | Snapshots a Wasm module after its initialization function runs, so startup skips that work; 1.35x to 6x faster instantiation in its two 2020 benchmarks. | B | 🟡 Holds up in part |
| [**aWsm (LLVM-based ahead-of-time WebAssembly compiler and runtime, formerly Silverfish)**](gwsystems-awsm.md) | LLVM-based AOT Wasm compiler that averaged 13.4% over native C on PolyBench/C x86-64 in May 2020, against 28-150% for WAVM, Node.js, Lucet and Wasmer; Wasmtime was not compared. | C | 🟡 Holds up in part |
| [**pa'i (Olin WebAssembly runtime)**](xe-pahi.md) | Rust runtime for the Olin WebAssembly ABI that ran the author's tasks about 54x faster than the Go interpreter it replaced, mostly by compiling with Cranelift. | C | 🟡 Holds up in part |
| [**s1vm (safe-Rust WebAssembly interpreter)**](neopallium-s1vm.md) | Proof-of-concept closure-compiling Wasm interpreter in safe Rust; 2.6x faster than 2021 wasmi on recursive fib, a version of wasmi long since replaced. | C | 🟡 Holds up in part |
| [**Lucet (Fastly's ahead-of-time WebAssembly compiler and runtime)**](bytecodealliance-lucet.md) | Fastly's AOT WebAssembly runtime claimed under 50 µs instantiation versus about 5 ms for V8; it is end-of-life and its tricks now live in Wasmtime. | D | ❌ Doesn't hold up |
