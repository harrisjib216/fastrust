# graphql_query (arena-allocated GraphQL query-language parser, printer and validator)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [GraphQL servers, parsers and federation routers](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> A GraphQL query-language parser for gateways and proxies that parses about 8.7x faster than graphql-parser on the kitchen-sink query, from first-party M1 numbers.

| | |
|---|---|
| **Beats** | graphql-parser 0.4 (parse_query::<&str>) and apollo-parser 0.7 (lossless CST), parsing the same kitchen-sink query in the same bench binary |
| **Claimed result** | Parsing the kitchen-sink query: graphql_query 2,886 ns/iter vs graphql-parser 25,122 ns/iter (8.7x) and apollo-parser 36,242 ns/iter (12.6x). Printing: 1,082 ns/iter vs 1,137 ns/iter for graphql-parser (1.05x) and 20,861 ns/iter for apollo-parser (19.3x) (ratios derived from page data) |
| **Workload** | cargo bench (bencher crate) parsing and printing fixture/kitchen_sink.graphql, a kitchen-sink query document exercising most query-language syntax, with each library in the same binary. |
| **Metric** | time |
| **Hardware** | Apple M1 MacBook Pro |
| **Toolchain** | Bench profile with lto = true; rustc version not stated |
| **Last commit** | 2026-03-22 |
| **Platforms** | Any Rust target, including wasm32-unknown-unknown |
| **Install** | cargo add graphql-query |
| **Links** | [repository](https://github.com/StellateHQ/graphql-query) · [documentation](https://docs.rs/graphql-query) · [benchmark](https://github.com/StellateHQ/graphql-query/blob/842f47a82935487a75186a2ad8272b4e082a7c1f/README.md) |

## Verdict

On the bench's kitchen-sink query graphql_query parsed in 2,886 ns against 25,122 ns for graphql-parser and 36,242 ns for apollo-parser, roughly 8.7x and 12.6x. Printing is on par with graphql-parser. The numbers are old, from an M1 with no compiler version, and apollo-parser builds a lossless syntax tree that keeps whitespace and comments, so it does more work than the other two.

**Why tier B:** The README's numbers are first-party (an M1 with no rustc version or date), but an independent Criterion comparison on GitHub CI with pinned crate versions and eleven query files measured the same parse-time claim against graphql-parser and confirmed the direction with a smaller margin.

## Use it when

- An intermediary layer (a GraphQL CDN, proxy or gateway) parses, validates, rewrites and prints many client queries per second
- You compile query handling to WebAssembly

## Skip it when

- You need the schema definition language (SDL) or full server-side execution: the README says it supports neither
- You need a lossless syntax tree that keeps comments and whitespace for tooling, which is what apollo-parser is built for
- You run a GraphQL server: async-graphql and juniper bring their own parsers, and parsing is rarely the bottleneck there

## How it is fast

The AST lives in a bumpalo arena owned by an ASTContext, so a parse makes bump allocations instead of one heap allocation per node and frees everything at once; the lexer is generated with logos and numbers are parsed with lexical-core.

## What it costs

- Every AST node borrows from the ASTContext arena, so the tree cannot outlive the context
- Query language only, without schema-language or execution support

## Problems with the evidence

- First-party numbers on an Apple M1 with no rustc version; they were in the README of the repository's first commit (May 2024) and have not been rerun since
- The benchmark depends on apollo-parser ^0.7 and graphql-parser ^0.4; apollo-parser has moved on to 0.8 and 0.9 previews, and nothing was rerun against them
- The bench file also times async-graphql-parser, but the README leaves that result out
- apollo-parser builds a lossless concrete syntax tree, and its 'print' is CST.source_string(), so those rows compare different work
- Yassin Eldeeb's independent Criterion comparison (October 2024, GitHub CI runner, graphql-query 1.0.0, graphql-parser 0.4.0 and async-graphql-parser 7.0.11, eleven query files, times in microseconds) also found graphql_query fastest on every file, but by 1.3x to 5.5x over graphql-parser (for example 9.95 vs 39.07 on directive.graphql and 585 vs 1,018 on huge.graphql, derived from page data) rather than the README's 8.7x, and 1.3x to 12.9x over async-graphql-parser.

## Evidence

<details>
<summary>18 quotes from the sources, checked 2026-12-10</summary>

> > Benchmarks performed on an M1 Macbook Pro
>
> — [github.com/StellateHQ/graphql-query/blob/842f47a82935487a75186a2ad8…](https://github.com/StellateHQ/graphql-query/blob/842f47a82935487a75186a2ad8272b4e082a7c1f/README.md)

> test graphql_ast_parse_graphql_query   ... bench:       2,886 ns/iter (+/- 130) test graphql_ast_parse_graphql_parser  ... bench:      25,122 ns/iter (+/- 1,711) test graphql_ast_parse_apollo_parser   ... bench:      36,242 ns/iter (+/- 1,062)
>
> — [github.com/StellateHQ/graphql-query/blob/842f47a82935487a75186a2ad8…](https://github.com/StellateHQ/graphql-query/blob/842f47a82935487a75186a2ad8272b4e082a7c1f/README.md)

> test graphql_ast_print_graphql_query  ... bench:       1,082 ns/iter (+/- 79) test graphql_ast_print_gql_parser     ... bench:       1,137 ns/iter (+/- 48) test graphql_ast_print_apollo_parser  ... bench:      20,861 ns/iter (+/- 518)
>
> — [github.com/StellateHQ/graphql-query/blob/842f47a82935487a75186a2ad8…](https://github.com/StellateHQ/graphql-query/blob/842f47a82935487a75186a2ad8272b4e082a7c1f/README.md)

> The **graphql_query** library follows two goals:
>
> — [github.com/StellateHQ/graphql-query/blob/842f47a82935487a75186a2ad8…](https://github.com/StellateHQ/graphql-query/blob/842f47a82935487a75186a2ad8272b4e082a7c1f/README.md)

> - An SDL implementation
>
> — [github.com/StellateHQ/graphql-query/blob/842f47a82935487a75186a2ad8…](https://github.com/StellateHQ/graphql-query/blob/842f47a82935487a75186a2ad8272b4e082a7c1f/README.md)

> static QUERY: &str = include_str!("../fixture/kitchen_sink.graphql");
>
> — [github.com/StellateHQ/graphql-query/blob/842f47a82935487a75186a2ad8…](https://github.com/StellateHQ/graphql-query/blob/842f47a82935487a75186a2ad8272b4e082a7c1f/benches/parser.rs)

> fn graphql_ast_parse_async_graphql_parser(bench: &mut Bencher) {
>
> — [github.com/StellateHQ/graphql-query/blob/842f47a82935487a75186a2ad8…](https://github.com/StellateHQ/graphql-query/blob/842f47a82935487a75186a2ad8272b4e082a7c1f/benches/parser.rs)

> bench.iter(|| doc.source_string());
>
> — [github.com/StellateHQ/graphql-query/blob/842f47a82935487a75186a2ad8…](https://github.com/StellateHQ/graphql-query/blob/842f47a82935487a75186a2ad8272b4e082a7c1f/benches/parser.rs)

> apollo-parser = "^0.7.0"
>
> — [github.com/StellateHQ/graphql-query/blob/842f47a82935487a75186a2ad8…](https://github.com/StellateHQ/graphql-query/blob/842f47a82935487a75186a2ad8272b4e082a7c1f/Cargo.toml)

> [profile.bench] lto = true
>
> — [github.com/StellateHQ/graphql-query/blob/842f47a82935487a75186a2ad8…](https://github.com/StellateHQ/graphql-query/blob/842f47a82935487a75186a2ad8272b4e082a7c1f/Cargo.toml)

> > Note: benchmarks are ran within GitHub CI which might introduce a bit of noise.
>
> — [github.com/YassinEldeeb/rust-graphql-parsers/blob/134593f403caabab6…](https://github.com/YassinEldeeb/rust-graphql-parsers/blob/134593f403caabab6c9a99fb6477d127d288d930/README.md)

> | Case | asyync-graphql-parser | graphql_query (Stellate) | graphql-parser |
>
> — [github.com/YassinEldeeb/rust-graphql-parsers/blob/134593f403caabab6…](https://github.com/YassinEldeeb/rust-graphql-parsers/blob/134593f403caabab6c9a99fb6477d127d288d930/README.md)

> | directive.graphql | 37.179 | 9.9479 | 39.072 |
>
> — [github.com/YassinEldeeb/rust-graphql-parsers/blob/134593f403caabab6…](https://github.com/YassinEldeeb/rust-graphql-parsers/blob/134593f403caabab6c9a99fb6477d127d288d930/README.md)

> | huge.graphql | 7531.799999999999 | 584.98 | 1017.8000000000001 |
>
> — [github.com/YassinEldeeb/rust-graphql-parsers/blob/134593f403caabab6…](https://github.com/YassinEldeeb/rust-graphql-parsers/blob/134593f403caabab6c9a99fb6477d127d288d930/README.md)

> | input.graphql | 59.565 | 11.213 | 46.371 |
>
> — [github.com/YassinEldeeb/rust-graphql-parsers/blob/134593f403caabab6…](https://github.com/YassinEldeeb/rust-graphql-parsers/blob/134593f403caabab6c9a99fb6477d127d288d930/README.md)

> | simple-hello.graphql | 10.68 | 8.013 | 10.264 |
>
> — [github.com/YassinEldeeb/rust-graphql-parsers/blob/134593f403caabab6…](https://github.com/YassinEldeeb/rust-graphql-parsers/blob/134593f403caabab6c9a99fb6477d127d288d930/README.md)

> | introspection.graphql | 107.64 | 14.451 | 54.08 |
>
> — [github.com/YassinEldeeb/rust-graphql-parsers/blob/134593f403caabab6…](https://github.com/YassinEldeeb/rust-graphql-parsers/blob/134593f403caabab6c9a99fb6477d127d288d930/README.md)

> graphql-query = "1.0.0"
>
> — [github.com/YassinEldeeb/rust-graphql-parsers/blob/134593f403caabab6…](https://github.com/YassinEldeeb/rust-graphql-parsers/blob/134593f403caabab6c9a99fb6477d127d288d930/Cargo.toml)

</details>
