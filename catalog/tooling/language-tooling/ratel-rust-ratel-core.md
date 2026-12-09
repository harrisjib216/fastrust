# Ratel (JavaScript parser, measured through its Node.js FFI)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🔴 abandoned

> Early Rust JavaScript parser and transformer; a 2018 chart shows its parser, called from Node.js, out-running Esprima and other JavaScript parsers on one small file.

| | |
|---|---|
| **Beats** | Esprima (esprima.parseScript), the JavaScript parser the README names; the benchmark also runs acorn, babylon, espree, typescript, flow-parser and others |
| **Claimed result** | No numbers in text. The README's chart (operations per second parsing one small source file) shows Ratel ahead of Esprima, acorn, espree, Babel, shift and TypeScript; README: 'can run circles around even the fastest parsers built in JavaScript'. |
| **Workload** | Parse one short CommonJS module of colour helper functions with each parser in a bench-runner suite, Ratel through its neon FFI with minified AST output |
| **Metric** | operations per second (chart only) |
| **Toolchain** | neon build --release, run with npm run benches; rustc and Node.js versions not stated |
| **Measured** | 2018-10 |
| **Last commit** | 2019-12-17 |
| **Platforms** | Any Rust target for the crate; Node.js through neon for the FFI; a WebAssembly build in ratel-wasm |
| **Install** | Git dependency on ratel-rust/ratel-core (crates.io has only ratel 0.7.0 from 2016) |
| **Links** | [repository](https://github.com/ratel-rust/ratel-core) · [documentation](https://docs.rs/ratel) · [benchmark](https://github.com/ratel-rust/ratel-core/blob/e55a1310ba69a3f5ce2a9a6eef643feced02ac08/README.md) |

## Verdict

The only evidence is a 2018 bar chart in which Ratel's parser beats Esprima and the other JavaScript parsers on one small file, and the comparison is uneven: Ratel's ast() returns the AST serialized as a JSON string while the JavaScript parsers build object trees. The parser was incomplete by the README's own account and the project stopped in December 2019.

**Why tier D:** Numbers only in a chart image with no hardware, Node.js or rustc version; the bench-runner script that produced it is public (ffi/benches/colors.js).

## Use it when

- Reading an early design of an arena-allocated JavaScript parser in Rust; for real parsing the category's maintained Rust parsers are the comparison point

## Skip it when

- You need modern JavaScript or TypeScript syntax coverage: the README calls the parser incomplete and it has not changed since 2019
- You need an AST as JavaScript objects: the FFI returns a JSON string you would still have to parse

## How it is fast

The tokenizer and parser are native code that builds the AST in an arena, and the FFI hands back the whole tree as one serialized string rather than creating a JavaScript object per node.

## What it costs

- Incomplete grammar coverage
- Crossing the Node.js FFI and re-parsing the JSON output costs time the chart does not show

## Problems with the evidence

- Ratel's ast() returns a JSON string while the JavaScript parsers return object trees, so the chart does not compare like with like
- A single short input; no throughput on large files
- The chart dates from October 2018 and lists no hardware or versions
- The crates.io release (0.7.0, 2016) is older than the code measured

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> While still incomplete, the Parser part of **Ratel** can run circles around even the fastest parsers built in JavaScript, here it is compared to [Esprima](http://esprima.org/) using the ratel FFI.
>
> — [github.com/ratel-rust/ratel-core/blob/e55a1310ba69a3f5ce2a9a6eef643…](https://github.com/ratel-rust/ratel-core/blob/e55a1310ba69a3f5ce2a9a6eef643feced02ac08/README.md)

> The benchmarks visualized above can be executed in the `ffi` folder using the `npm run benches` command.
>
> — [github.com/ratel-rust/ratel-core/blob/e55a1310ba69a3f5ce2a9a6eef643…](https://github.com/ratel-rust/ratel-core/blob/e55a1310ba69a3f5ce2a9a6eef643feced02ac08/README.md)

> ['ratel', '../', (module) => module.ast(SOURCE, true)],
>
> — [github.com/ratel-rust/ratel-core/blob/e55a1310ba69a3f5ce2a9a6eef643…](https://github.com/ratel-rust/ratel-core/blob/e55a1310ba69a3f5ce2a9a6eef643feced02ac08/ffi/benches/colors.js)

> ['esprima', 'esprima', (module) => module.parseScript(SOURCE)],
>
> — [github.com/ratel-rust/ratel-core/blob/e55a1310ba69a3f5ce2a9a6eef643…](https://github.com/ratel-rust/ratel-core/blob/e55a1310ba69a3f5ce2a9a6eef643feced02ac08/ffi/benches/colors.js)

> fn ast(mut cx: FunctionContext) -> JsResult<JsString> {
>
> — [github.com/ratel-rust/ratel-core/blob/e55a1310ba69a3f5ce2a9a6eef643…](https://github.com/ratel-rust/ratel-core/blob/e55a1310ba69a3f5ce2a9a6eef643feced02ac08/ffi/native/src/lib.rs)

> Ok(cx.string(&result))
>
> — [github.com/ratel-rust/ratel-core/blob/e55a1310ba69a3f5ce2a9a6eef643…](https://github.com/ratel-rust/ratel-core/blob/e55a1310ba69a3f5ce2a9a6eef643feced02ac08/ffi/native/src/lib.rs)

</details>
