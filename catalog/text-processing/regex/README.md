# Regular expressions

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md)</sub>

**The default:** The regex crate.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**regex 1.9+ (regex-automata meta engine rewrite)**](rust-lang-regex-regex-1-9-meta-engine.md) | The regex crate's 1.9 rewrite onto regex-automata: the default Rust regex engine searches about 1.5x faster on average than 1.7. | C | ✅ Holds up |
| [**regex-lite (small, fast-building regex)**](rust-lang-regex-regex-lite.md) | Drop-in subset of the regex crate that builds in about 40% of the time and adds about a sixth of the binary size, at the cost of much slower searches. | C | ✅ Holds up |
| [**rusty_expressions (pure-Rust Oniguruma regex engine)**](remade-with-rust-rusty-expressions.md) | Safe-Rust reimplementation of the archived Oniguruma regex engine, match-equivalent on 5M differential cases and about 3x faster than libonig on its 23-case suite. | C | ✅ Holds up |
| [**resharp (RE#, derivative-based regex engine)**](ieviev-resharp.md) | Derivative-based regex engine with intersection, complement and lookarounds; the author measures it ahead of regex on many workloads, but it has no captures and compiles slower. | A | 🟡 Holds up in part |
| [**hyperscan (Rust bindings to Intel Hyperscan)**](flier-rust-hyperscan.md) | Rust bindings to Intel's Hyperscan; tops rebar's search ranking and wins big on multi-pattern scans, but with different match semantics and slow compiles. | B | 🟡 Holds up in part |
| [**@stll/regex-set (regex-automata multi-pattern matching for Node.js and Bun, against JS RegExp)**](stella-regex-set.md) | Rust regex-automata bindings that match many regexes in one pass, 2x to 6x faster than JavaScript RegExps on multi-pattern and backtracking-prone scans and slower on simple single patterns. | C | 🟡 Holds up in part |
| [**pidgin (grammar-generated regexes)**](dfhoughton-pidgin.md) | Grammar library whose trie-factored regexes are 7-9x faster than a naive anchored alternation but up to 330x slower unanchored, against regex 1.7. | C | 🟡 Holds up in part |
| [**proc-macro-regex (regex compiled to Rust code at build time)**](linkted-proc-macro-regex.md) | Macro that turns a fixed regex into a dependency-free matching function at compile time; 13% to 68% more throughput than regex 1.x in 2021 on three short anchored patterns. | C | 🟡 Holds up in part |
| [**regex-filtered (FilteredRE2-style prefiltering for regex)**](ua-parser-uap-rust-regex-filtered.md) | RE2's FilteredRE2 idea on top of the regex crate: about 13x faster than trying 633 regexes in turn and 1.25x faster than FilteredRE2 in its one published run. | C | 🟡 Holds up in part |
| [**ReXile (regex engine tuned for fast compilation, against the regex crate)**](ksd-co-rexile.md) | Small safe-Rust regex engine with lookaround and backreferences that claims 10-100x faster pattern compilation than regex, without published current measurements; matching is mixed. | C | 🟡 Holds up in part |
| [**rure-go (Go bindings to Rust's regex)**](burntsushi-rure-go.md) | cgo bindings that let Go programs use Rust's regex engine; 1.4x to 411x faster than Go's regexp on large haystacks in 2016, but slower on tiny inputs because of cgo call overhead. | C | 🟡 Holds up in part |
| [**wellformed-validate**](hariria-wellformed.md) | Hand-written TIN/SSN/ZIP format validators; the README's 94x win over regex compares against a scan of every built-in pattern, not one regex. | C | 🟡 Holds up in part |
| [**pcre2 (Rust bindings to PCRE2 with JIT)**](burntsushi-rust-pcre2.md) | Rust bindings to PCRE2; the JIT wins some rebar workloads but is about 2x slower than the regex crate overall. | C | ❌ Doesn't hold up |
