# LexerKit (Rust DFA lexer toolkit for Ruby)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Ruby gems](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust native extension (through the vendored Nupur bindings) with a Ruby DSL` · `MIT` · 🟢 active

> A Ruby lexer DSL compiled to a DFA and run in Rust, 20x faster than a naive StringScanner lexer in the project's own JSON benchmark.

| | |
|---|---|
| **Beats** | A hand-written lexer on Ruby's StringScanner (strscan), the standard way to tokenize in Ruby |
| **Claimed result** | JSON, 600KB input: LexerKit 95.2 i/s vs StringScanner 4.8 i/s (about 20x) |
| **Workload** | Tokenizing a generated JSON object with 10,000 key/value groups (about 600 KB) |
| **Metric** | iterations per second (benchmark-ips) |
| **Hardware** | not stated |
| **Toolchain** | benchmark-ips; Ruby version not stated |
| **Last commit** | 2026-12-09 |
| **Platforms** | Precompiled gems for x86_64 and arm64 Linux and macOS, Ruby 3.3-4.0 |
| **Install** | gem "lexer_kit" |
| **Links** | [repository](https://github.com/takahashim/lexer_kit) · [documentation](https://rubygems.org/gems/lexer_kit) · [benchmark](https://github.com/takahashim/lexer_kit/blob/d4d14ad9ac0e4b25a0e60ffdc78f4f08de4c7e8d/README.md) |

## Verdict

The 20x (95.2 vs 4.8 i/s) comes from a script in which the StringScanner lexer tries twelve regexes in turn for every token and builds an array of [type, string] pairs, while LexerKit's side only advances its stream without creating token objects; the gap is real but overstates what a single-alternation StringScanner lexer that also skips token allocation would show.

**Why tier C:** First-party; the benchmark-ips script is in the repository, but the README gives only the two numbers, with no hardware, Ruby version or date.

## Use it when

- Ruby parsers, template engines or linters whose lexer shows up in profiles
- Large inputs where per-token Ruby allocation matters

## Skip it when

- Small inputs or one-off scripts where StringScanner is simpler
- You need regex features a DFA cannot express, such as backreferences or lookaround

## How it is fast

Token patterns are compiled into one DFA, so each token is found in a single left-to-right pass in Rust; the stream API reports token kinds and positions and only creates Ruby strings or token objects when asked.

## What it costs

- A native extension (precompiled for common platforms only)
- DFA-compatible patterns only

## Problems with the evidence

- The baseline lexer tries 12 regexes sequentially per token and allocates a token array, while the LexerKit side allocates no tokens
- One benchmark, with no hardware or Ruby version

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> A high-performance lexer toolkit for Ruby. Define tokenizers with a Ruby DSL and run them through a Rust native extension.
>
> — [github.com/takahashim/lexer_kit/blob/d4d14ad9ac0e4b25a0e60ffdc78f4f…](https://github.com/takahashim/lexer_kit/blob/d4d14ad9ac0e4b25a0e60ffdc78f4f08de4c7e8d/README.md)

> JSON benchmark (600KB input, project benchmark script):  - LexerKit: `95.2 i/s` - StringScanner: `4.8 i/s` (about `20x` slower)
>
> — [github.com/takahashim/lexer_kit/blob/d4d14ad9ac0e4b25a0e60ffdc78f4f…](https://github.com/takahashim/lexer_kit/blob/d4d14ad9ac0e4b25a0e60ffdc78f4f08de4c7e8d/README.md)

>       TOKENS.each do |pattern, type|         next unless @scanner.scan(pattern)          tokens << [type, @scanner.matched] unless type == :WHITESPACE
>
> — [github.com/takahashim/lexer_kit/blob/d4d14ad9ac0e4b25a0e60ffdc78f4f…](https://github.com/takahashim/lexer_kit/blob/d4d14ad9ac0e4b25a0e60ffdc78f4f08de4c7e8d/benchmark/vs_strscan.rb)

>     x.report("LexerKit (stream)") do       stream = LEXER_KIT_JSON.stream(input)       stream.advance until stream.eof?     end      x.report("StringScanner") do       StringScannerJsonLexer.new(input).tokenize     end
>
> — [github.com/takahashim/lexer_kit/blob/d4d14ad9ac0e4b25a0e60ffdc78f4f…](https://github.com/takahashim/lexer_kit/blob/d4d14ad9ac0e4b25a0e60ffdc78f4f08de4c7e8d/benchmark/vs_strscan.rb)

</details>
