# Lightweight dependencies for faster builds

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md)</sub>

**The default:** syn (with quote and proc-macro2) for proc macros, clap for command-line parsing.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**myn (minimal proc-macro parser)**](parasyte-myn.md) | Tiny parser for #[derive] macros on structs and enums; a derive built on it compiles cold about 3.3x faster than the same derive on syn. | A | ✅ Holds up |
| [**argh (derive-based argument parser)**](google-argh.md) | Derive-based argument parser from Google that adds 38 KiB to a release binary against clap's 574-596 KiB, about 15x less; full debug builds are no faster than clap's. | B | ✅ Holds up |
| [**lexopt (minimal argument parser)**](blyxxyz-lexopt.md) | One-file, dependency-free argument lexer; a small app builds cold in 329ms against 3s with clap, at the cost of writing your own help and validation. | B | ✅ Holds up |
| [**pico-args (minimal argument parser)**](razrfalcon-pico-args.md) | A tiny, dependency-free argument parser; a small app builds cold in 300ms against 3s with clap and adds 24 KiB instead of 574 KiB. | B | ✅ Holds up |
| [**unsynn (combinator parser for proc macros)**](crates-io-crates-unsynn.md) | Parser-combinator library for proc macros that parses only what you declare; a test macro built cold 2.2x faster than on syn and rebuilt 1.46x faster. | B | ✅ Holds up |
| [**bpaf (combinatoric and derive argument parser)**](pacak-bpaf.md) | A clap alternative with generated help and completions; its combinatoric API builds a small app in 831ms against clap's 3s, but its derive API is no faster to build than clap_derive. | B | 🟡 Holds up in part |
| [**watt (proc macros precompiled to WebAssembly)**](dtolnay-watt.md) | Runtime for proc macros shipped as precompiled WebAssembly, so users skip compiling the macro and syn; one independent 2019 test cut a small clean build about 2-3x. | B | 🟡 Holds up in part |
| [**bon (builder derive macro, compile times)**](elastio-bon.md) | Typestate builder derive macro; its own compile benchmark shows it faster to build than typed-builder but 1.5-4x slower than derive_builder. | C | 🟡 Holds up in part |
| [**momo (de-monomorphizing proc macro, run on watt)**](llogiq-momo.md) | Proc macro that splits generic functions into a thin generic shell and a non-generic body; shipped on watt, which halved its clean build time in a tiny 2019 test. | C | 🟡 Holds up in part |
| [**venial (lightweight declaration parser for proc macros)**](poignardazur-venial.md) | Declaration-only parser for derive macros; cut a clean miniserde check by about 30% against syn, but its own author now recommends it only for niche cases. | C | 🟡 Holds up in part |
