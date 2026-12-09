# blusher (Rust carmine backend for rouge syntax highlighting)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Ruby gems](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (carmine engine; Ruby extension through rb-sys/magnus)` · `MIT` · 🟢 active

> Drop-in rouge backend that lexes and formats HTML in Rust: 1.7x faster on rouge's own sample corpus with byte-identical output.

| | |
|---|---|
| **Beats** | rouge (pure-Ruby syntax highlighter) with Rouge::Formatters::HTML |
| **Claimed result** | Rouge's 126 routable sample files (690 KiB) to HTML: 187.1 vs 110.2 ms per pass (1.70×); 2.5–2.7× on individual files; lex alone ~1.0× |
| **Workload** | Highlighting rouge's own visual sample files to HTML with Rouge::Formatters::HTML, after three warm-up passes |
| **Metric** | ms per pass and MB/s |
| **Toolchain** | blusher with carmine 0.3 via magnus 0.7 |
| **Measured** | 2026-06 |
| **Last commit** | 2026-06-16 |
| **Platforms** | CRuby; precompiled for Linux (x86_64/aarch64, musl), macOS and Windows |
| **Install** | gem 'blusher' (require "blusher" after rouge) |
| **Links** | [repository](https://github.com/momiji-rs/blusher) · [documentation](https://rubygems.org/gems/blusher) · [benchmark](https://github.com/momiji-rs/blusher/blob/6496858bfa28980123b38b568e1f454644b3c3be/README.md) |

## Verdict

Highlighting rouge's 126 routable sample files to HTML took 110.2 ms per pass against rouge's 187.1 ms (1.70x), 2.5-2.7x on individual files, with byte-identical output. The README is clear that lexing alone is only about 1.0x, that 101 of 227 lexers fall back to rouge, and that the gain needs the plain HTML formatter.

**Why tier C:** First-party; the benchmark script is in the repository, but no hardware, Ruby or rouge version is given for the published numbers.

## Use it when

- Jekyll, kramdown or Rails apps that highlight lots of JSON, SQL, YAML, CSS or config files to HTML

## Skip it when

- Ruby- or Python-heavy code samples, whose lexers use callbacks and fall back to rouge
- Custom formatters or token-stream consumers, which get no speedup

## How it is fast

Lexing and HTML formatting are fused in Rust and return one String, crossing the Ruby boundary once per document instead of allocating a String and an Array per token; rule tables extracted from rouge's lexers are compiled once and cached per thread.

## What it costs

- Native extension; only the unadorned HTML formatter is accelerated

## Problems with the evidence

- First-party; no hardware or versions given
- Only 126 of 227 lexers take the fast path

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> Zero code change, zero divergence; **~1.7× faster** highlighting to HTML on a mixed corpus (more on large files), parity elsewhere.
>
> — [github.com/momiji-rs/blusher/blob/6496858bfa28980123b38b568e1f45464…](https://github.com/momiji-rs/blusher/blob/6496858bfa28980123b38b568e1f454644b3c3be/README.md)

> blusher is ~1.7× faster on a mixed real corpus and 2.5–2.7× on individual files**, with byte-identical output. Measured over rouge's own 126 routable visual sample files (690 KiB) rendered to HTML with `Rouge::Formatters::HTML`:
>
> — [github.com/momiji-rs/blusher/blob/6496858bfa28980123b38b568e1f45464…](https://github.com/momiji-rs/blusher/blob/6496858bfa28980123b38b568e1f454644b3c3be/README.md)

> rouge        187.1      3.8   blusher      110.2      6.4     → 1.70×
>
> — [github.com/momiji-rs/blusher/blob/6496858bfa28980123b38b568e1f45464…](https://github.com/momiji-rs/blusher/blob/6496858bfa28980123b38b568e1f454644b3c3be/README.md)

> so `lex` alone is only ~1.0× even though carmine's core is ~4.6× faster Rust-to-Rust.
>
> — [github.com/momiji-rs/blusher/blob/6496858bfa28980123b38b568e1f45464…](https://github.com/momiji-rs/blusher/blob/6496858bfa28980123b38b568e1f454644b3c3be/README.md)

> It applies to the **126 of 227 callback-free lexers**
>
> — [github.com/momiji-rs/blusher/blob/6496858bfa28980123b38b568e1f45464…](https://github.com/momiji-rs/blusher/blob/6496858bfa28980123b38b568e1f454644b3c3be/README.md)

</details>
