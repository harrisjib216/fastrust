# loxcraft (Lox bytecode VM)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Language interpreters and VMs](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Lox bytecode compiler and garbage-collected VM in Rust, with an LSP and a WebAssembly playground; roughly on par with the C reference VM clox on half its benchmarks, slower on the object-heavy ones.

| | |
|---|---|
| **Beats** | clox, the C bytecode VM from Crafting Interpreters (the reference Lox implementation); jlox, the book's Java tree-walking interpreter, also measured |
| **Claimed result** | loxcraft vs clox vs jlox (seconds, lower is better): binary_tree 8.29s vs 8.13s vs 26.41s; equality_1 7.17s vs 7.73s vs 10.01s; equality_2 8.39s vs 9.66s vs 14.30s; fib 10.90s vs 10.09s vs 21.89s; instantiation 10.83s vs 12.84s vs 14.24s; invocation 9.93s vs 8.93s vs 15.77s; method_call 11.01s vs 9.12s vs 62.03s; properties 10.05s vs 5.98s vs 69.77s; string_equality_1 7.76s vs 7.66s vs 34.08s; string_equality_2 10.78s vs 10.52s vs 36.25s; trees 9.97s vs 8.72s vs 72.87s; zoo 10.67s vs 6.18s vs 100.10s |
| **Workload** | The Crafting Interpreters Lox benchmark suite (12 programs: tree building, equality, fib, instantiation, invocation, method calls, field access, string equality, a zoo of objects) |
| **Metric** | wall time per benchmark program |
| **Hardware** | Apple MacBook Pro 16-inch (2021), M1 Pro, 16 GiB RAM |
| **OS** | macOS Ventura 13.2 |
| **Toolchain** | Rust 1.66.1 (loxcraft); Apple Clang 14.0.0 (clox); Oracle JDK 19.0.2 (jlox) |
| **Last commit** | 2026-07-04 |
| **Platforms** | Native CLI on Linux, macOS and Windows; WebAssembly playground in the browser |
| **Install** | cargo install loxcraft --locked |
| **Links** | [repository](https://github.com/ajeetdsouza/loxcraft) · [documentation](https://docs.rs/loxcraft) · [benchmark](https://github.com/ajeetdsouza/loxcraft/blob/cca3c84cff3f81a862852b1c186e26062d4521b6/README.md) |

## Verdict

Against clox, the reference VM it reimplements, loxcraft wins only 3 of 12 benchmarks (equality_1, equality_2, instantiation) and is up to 1.7x slower on property- and method-heavy ones (properties 10.05s vs 5.98s, zoo 10.67s vs 6.18s). It is faster than the Java tree-walker jlox on every benchmark, by 1.3x to 9.4x.

**Why tier A:** The benchmark scripts are in the repository and the README states the machine, OS, rustc version and the C and Java toolchains used for clox and jlox. First-party.

## Use it when

- You want a Lox implementation with editor tooling (LSP, tree-sitter highlighting) and a browser playground
- Learning how to write a bytecode VM in Rust; it tracks clox's design closely

## Skip it when

- You need the fastest Lox VM: clox is faster on 9 of the 12 suite programs and up to 1.7x faster on field and method access

## How it is fast

A single-pass bytecode compiler and stack VM in the style of clox, with a mark-sweep garbage collector, instead of jlox's AST-walking interpreter on the JVM.

## Problems with the evidence

- No benchmark date; Rust 1.66.1 and macOS Ventura 13.2 place the run in early 2023, and the numbers have not been updated since
- One run per benchmark is reported, with no spread
- Maintainer-run, on a single laptop

## Evidence

<details>
<summary>21 quotes from the sources, checked 2026-12-09</summary>

> Time taken to execute the [benchmark suite](https://github.com/ajeetdsouza/loxcraft/tree/main/res/benchmarks) (lower is better):
>
> — [github.com/ajeetdsouza/loxcraft/blob/cca3c84cff3f81a862852b1c186e26…](https://github.com/ajeetdsouza/loxcraft/blob/cca3c84cff3f81a862852b1c186e26062d4521b6/README.md)

> | Benchmark         | loxcraft | clox   | jlox    |
>
> — [github.com/ajeetdsouza/loxcraft/blob/cca3c84cff3f81a862852b1c186e26…](https://github.com/ajeetdsouza/loxcraft/blob/cca3c84cff3f81a862852b1c186e26062d4521b6/README.md)

> | binary_tree       | 8.29s    | 8.13s  | 26.41s  |
>
> — [github.com/ajeetdsouza/loxcraft/blob/cca3c84cff3f81a862852b1c186e26…](https://github.com/ajeetdsouza/loxcraft/blob/cca3c84cff3f81a862852b1c186e26062d4521b6/README.md)

> | equality_1        | 7.17s    | 7.73s  | 10.01s  |
>
> — [github.com/ajeetdsouza/loxcraft/blob/cca3c84cff3f81a862852b1c186e26…](https://github.com/ajeetdsouza/loxcraft/blob/cca3c84cff3f81a862852b1c186e26062d4521b6/README.md)

> | equality_2        | 8.39s    | 9.66s  | 14.30s  |
>
> — [github.com/ajeetdsouza/loxcraft/blob/cca3c84cff3f81a862852b1c186e26…](https://github.com/ajeetdsouza/loxcraft/blob/cca3c84cff3f81a862852b1c186e26062d4521b6/README.md)

> | fib               | 10.90s   | 10.09s | 21.89s  |
>
> — [github.com/ajeetdsouza/loxcraft/blob/cca3c84cff3f81a862852b1c186e26…](https://github.com/ajeetdsouza/loxcraft/blob/cca3c84cff3f81a862852b1c186e26062d4521b6/README.md)

> | instantiation     | 10.83s   | 12.84s | 14.24s  |
>
> — [github.com/ajeetdsouza/loxcraft/blob/cca3c84cff3f81a862852b1c186e26…](https://github.com/ajeetdsouza/loxcraft/blob/cca3c84cff3f81a862852b1c186e26062d4521b6/README.md)

> | invocation        | 9.93s    | 8.93s  | 15.77s  |
>
> — [github.com/ajeetdsouza/loxcraft/blob/cca3c84cff3f81a862852b1c186e26…](https://github.com/ajeetdsouza/loxcraft/blob/cca3c84cff3f81a862852b1c186e26062d4521b6/README.md)

> | method_call       | 11.01s   | 9.12s  | 62.03s  |
>
> — [github.com/ajeetdsouza/loxcraft/blob/cca3c84cff3f81a862852b1c186e26…](https://github.com/ajeetdsouza/loxcraft/blob/cca3c84cff3f81a862852b1c186e26062d4521b6/README.md)

> | properties        | 10.05s   | 5.98s  | 69.77s  |
>
> — [github.com/ajeetdsouza/loxcraft/blob/cca3c84cff3f81a862852b1c186e26…](https://github.com/ajeetdsouza/loxcraft/blob/cca3c84cff3f81a862852b1c186e26062d4521b6/README.md)

> | string_equality_1 | 7.76s    | 7.66s  | 34.08s  |
>
> — [github.com/ajeetdsouza/loxcraft/blob/cca3c84cff3f81a862852b1c186e26…](https://github.com/ajeetdsouza/loxcraft/blob/cca3c84cff3f81a862852b1c186e26062d4521b6/README.md)

> | string_equality_2 | 10.78s   | 10.52s | 36.25s  |
>
> — [github.com/ajeetdsouza/loxcraft/blob/cca3c84cff3f81a862852b1c186e26…](https://github.com/ajeetdsouza/loxcraft/blob/cca3c84cff3f81a862852b1c186e26062d4521b6/README.md)

> | trees             | 9.97s    | 8.72s  | 72.87s  |
>
> — [github.com/ajeetdsouza/loxcraft/blob/cca3c84cff3f81a862852b1c186e26…](https://github.com/ajeetdsouza/loxcraft/blob/cca3c84cff3f81a862852b1c186e26062d4521b6/README.md)

> | zoo               | 10.67s   | 6.18s  | 100.10s |
>
> — [github.com/ajeetdsouza/loxcraft/blob/cca3c84cff3f81a862852b1c186e26…](https://github.com/ajeetdsouza/loxcraft/blob/cca3c84cff3f81a862852b1c186e26062d4521b6/README.md)

> - Device: Apple MacBook Pro (16-inch, 2021)
>
> — [github.com/ajeetdsouza/loxcraft/blob/cca3c84cff3f81a862852b1c186e26…](https://github.com/ajeetdsouza/loxcraft/blob/cca3c84cff3f81a862852b1c186e26062d4521b6/README.md)

> - Processor: M1 Pro
>
> — [github.com/ajeetdsouza/loxcraft/blob/cca3c84cff3f81a862852b1c186e26…](https://github.com/ajeetdsouza/loxcraft/blob/cca3c84cff3f81a862852b1c186e26062d4521b6/README.md)

> - OS: macOS Ventura 13.2
>
> — [github.com/ajeetdsouza/loxcraft/blob/cca3c84cff3f81a862852b1c186e26…](https://github.com/ajeetdsouza/loxcraft/blob/cca3c84cff3f81a862852b1c186e26062d4521b6/README.md)

> - Rust: 1.66.1
>
> — [github.com/ajeetdsouza/loxcraft/blob/cca3c84cff3f81a862852b1c186e26…](https://github.com/ajeetdsouza/loxcraft/blob/cca3c84cff3f81a862852b1c186e26062d4521b6/README.md)

> - Apple Clang: 14.0.0
>
> — [github.com/ajeetdsouza/loxcraft/blob/cca3c84cff3f81a862852b1c186e26…](https://github.com/ajeetdsouza/loxcraft/blob/cca3c84cff3f81a862852b1c186e26062d4521b6/README.md)

> - Oracle JDK: 19.0.2
>
> — [github.com/ajeetdsouza/loxcraft/blob/cca3c84cff3f81a862852b1c186e26…](https://github.com/ajeetdsouza/loxcraft/blob/cca3c84cff3f81a862852b1c186e26062d4521b6/README.md)

> - [x] Bytecode compiler + garbage collected runtime
>
> — [github.com/ajeetdsouza/loxcraft/blob/cca3c84cff3f81a862852b1c186e26…](https://github.com/ajeetdsouza/loxcraft/blob/cca3c84cff3f81a862852b1c186e26062d4521b6/README.md)

</details>
