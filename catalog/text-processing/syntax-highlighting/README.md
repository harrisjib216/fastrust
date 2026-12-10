# Syntax highlighting

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md)</sub>

**The default:** Pygments, TextMate grammars in the editor, or tree-sitter highlight.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**limn (lexical syntax highlighter, against syntect)**](ekesti-limn.md) | Lexical syntax highlighter with runtimes for Rust, Go, JS and Zig; its Rust side made HTML 66x-189x faster than syntect on small files, with less precise highlighting. | A | ✅ Holds up |
| [**rill-highlight (Shiki-compatible TextMate highlighter in Rust and WebAssembly, against Shiki)**](2018kguo-rill-highlight.md) | Shiki's TextMate tokenizer reimplemented in Rust/WebAssembly with byte-identical output, about 4.6x to 5.5x faster than Shiki's JavaScript engine in Node. | C | ✅ Holds up |
| [**Rsgments (Rust state-machine engine for Pygments lexers)**](memeviber-rsgments.md) | Compiles Pygments RegexLexer rules into native Rust state machines, producing the same token stream about 12x faster for the Python lexer. | C | ✅ Holds up |
| [**syntect (Sublime Text syntax highlighting)**](trishume-syntect.md) | Library that highlights code with Sublime Text grammars; in 2017 hand timings it was about 3x faster than VS Code's highlighter but about 6x slower than Sublime Text itself. | B | 🟡 Holds up in part |
