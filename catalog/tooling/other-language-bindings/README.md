# Rust cores for Go, JVM and .NET

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md)</sub>

**The default:** the language's standard or de-facto library (the pure-Go port, pure-Java implementation, or .NET SDK tool).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**RuAnnoy (Annoy index reader for the JVM over JNI)**](hanabi1224-ruannoy.md) | A Rust port of Annoy's index reader with a JNI binding; about 6x faster per query than spotify's pure-Java annoy-java in the author's sample. | C | ✅ Holds up |
| [**dotnet-fast (Rust formatter, linter and affected-project tool for .NET)**](rdalziel-dotnet-fast.md) | A closed-source Rust replacement for dotnet format's whitespace and style fixers and dotnet-affected; 6-10x faster on whole solutions, far more on small or already-clean projects. | C | 🟡 Holds up in part |
| [**go-aho-corasick (BurntSushi's aho-corasick for Go via wazero)**](wasilibs-go-aho-corasick.md) | BurntSushi's aho-corasick wrapped for Go through WebAssembly; faster than the pure-Go port with 4+ patterns, slower with 1-3, and a wash in a real WAF. | C | 🟡 Holds up in part |
