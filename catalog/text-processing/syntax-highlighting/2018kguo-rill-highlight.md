# rill-highlight (Shiki-compatible TextMate highlighter in Rust and WebAssembly, against Shiki)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Syntax highlighting](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Shiki's TextMate tokenizer reimplemented in Rust/WebAssembly with byte-identical output, about 4.6x to 5.5x faster than Shiki's JavaScript engine in Node.

| | |
|---|---|
| **Beats** | Shiki 4.5.0 on its JavaScript regex engine (the configuration @streamdown/code uses), with two themes |
| **Claimed result** | Apple M5 Pro, 1.4 MB corpus in 31 languages, two themes: codeToTokens warm 378 ms against Shiki's 1,730 ms (4.6x), codeToHtml 386 ms against 1,878 ms (4.9x), first result 1,057 ms against 5,810 ms (5.5x); per language 0.8x (diff) to 12.8x (TypeScript); in Chromium with 4x CPU throttling 484 ms against 3,058 ms from a cold page (6.3x) |
| **Workload** | Highlighting a corpus of real files in 31 languages (1.4 MB) with github-light and github-dark, warm and from a fresh process; and 16 streamed 60-line code blocks through Streamdown plugins in Chromium |
| **Metric** | wall time (fastest of nine warm runs, summed over languages) |
| **Hardware** | Apple M5 Pro (18 cores), shared with other work |
| **OS** | macOS |
| **Toolchain** | Node.js (version not stated); WebAssembly build; Shiki 4.5.0 with the JavaScript regex engine |
| **Measured** | 2026-10-23 |
| **Last commit** | 2026-10-28 |
| **Platforms** | WebAssembly package for Node.js and browsers; also a Rust crate |
| **Install** | npm install @2018kguo/rill-highlight |
| **Links** | [repository](https://github.com/2018kguo/rill-highlight) · [documentation](https://www.npmjs.com/package/@2018kguo/rill-highlight) · [benchmark](https://github.com/2018kguo/rill-highlight/blob/73574772cc503a28f054183bab0bb8c6b397dfb0/README.md) |

## Verdict

On a 1.4 MB corpus in 31 languages the README's table gives 4.6x for warm codeToTokens (1,730 ms against 378 ms), 4.9x for codeToHtml and 5.5x to the first result, with byte-identical HTML on all 746 test calls. Per language the speedup ranges from 0.8x (diff) to 12.8x (TypeScript), and against Shiki's default Oniguruma engine 9 of 746 outputs differ.

**Why tier C:** First-party run with the bench scripts and pinned corpus in the repository and the machine stated (Apple M5 Pro), but on a machine shared with other work (about 20% variance per language) and without a Node.js version.

## Use it when

- You highlight a lot of code with Shiki, for example streamed LLM answers through Streamdown
- You use two themes (light and dark), where the single pass helps most

## Skip it when

- You need Shiki transformers, decorations, custom runtime grammars or the ansi language
- You rely on Shiki's default Oniguruma engine output exactly
- You need Shiki's 500 ms per-line time limit as a guard against pathological input

## How it is fast

Every grammar pattern is translated ahead of time (with oniguruma-to-es, as Shiki does at runtime) and run on its own Rust ECMAScript regex engine inside a port of vscode-textmate; all themes are styled in one tokenizing pass, where Shiki tokenizes once per theme.

## What it costs

- About 20 ms once per process to instantiate the wasm module
- The wasm module is 335 KB (135 KB gzipped)

## Problems with the evidence

- The comparison is against Shiki's JavaScript regex engine, not its default Oniguruma engine
- Shared machine, about 20% per-language variance; no Node.js version stated
- The native comparison text gives Shiki 1,703 ms where the table shows 1,730 ms
- Pre-1.0 (0.1.0) package

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-09</summary>

> rill-highlight implements Shiki's TextMate tokenizer in Rust and exposes familiar JavaScript APIs through WebAssembly.
>
> — [github.com/2018kguo/rill-highlight/blob/73574772cc503a28f054183bab0…](https://github.com/2018kguo/rill-highlight/blob/73574772cc503a28f054183bab0bb8c6b397dfb0/README.md)

> and all 746 `codeToHtml` calls are byte-identical
>
> — [github.com/2018kguo/rill-highlight/blob/73574772cc503a28f054183bab0…](https://github.com/2018kguo/rill-highlight/blob/73574772cc503a28f054183bab0bb8c6b397dfb0/README.md)

> Measured with `npm run bench` in `js/` on an Apple M5 Pro (18 cores, macOS) with Node, on the corpus (the files of each of the 31 languages concatenated, 1.4 MB in all), Shiki on its JavaScript regex engine, both with two themes (github-light and github-dark)
>
> — [github.com/2018kguo/rill-highlight/blob/73574772cc503a28f054183bab0…](https://github.com/2018kguo/rill-highlight/blob/73574772cc503a28f054183bab0bb8c6b397dfb0/README.md)

> The machine was shared with other work, so single languages vary by up to about 20% between runs.
>
> — [github.com/2018kguo/rill-highlight/blob/73574772cc503a28f054183bab0…](https://github.com/2018kguo/rill-highlight/blob/73574772cc503a28f054183bab0bb8c6b397dfb0/README.md)

> | `codeToTokens`, warm | 1,730 ms | 378 ms | 4.6x | | `codeToHtml`, warm | 1,878 ms | 386 ms | 4.9x | | First result | 5,810 ms | 1,057 ms | 5.5x |
>
> — [github.com/2018kguo/rill-highlight/blob/73574772cc503a28f054183bab0…](https://github.com/2018kguo/rill-highlight/blob/73574772cc503a28f054183bab0bb8c6b397dfb0/README.md)

> speedup runs from 0.8x (diff, 0.2 ms either way) and 1.3x (YAML) to 12.8x (TypeScript).
>
> — [github.com/2018kguo/rill-highlight/blob/73574772cc503a28f054183bab0…](https://github.com/2018kguo/rill-highlight/blob/73574772cc503a28f054183bab0bb8c6b397dfb0/README.md)

> Shiki warm (1,703 ms against 252 ms)
>
> — [github.com/2018kguo/rill-highlight/blob/73574772cc503a28f054183bab0…](https://github.com/2018kguo/rill-highlight/blob/73574772cc503a28f054183bab0bb8c6b397dfb0/README.md)

> with 4x CPU throttling: from a cold page 3,058 ms against 484 ms (6.3x)
>
> — [github.com/2018kguo/rill-highlight/blob/73574772cc503a28f054183bab0…](https://github.com/2018kguo/rill-highlight/blob/73574772cc503a28f054183bab0bb8c6b397dfb0/README.md)

> Shiki's default   engine is Oniguruma (wasm): against it, 737 of the 746 `codeToHtml` calls   are identical
>
> — [github.com/2018kguo/rill-highlight/blob/73574772cc503a28f054183bab0…](https://github.com/2018kguo/rill-highlight/blob/73574772cc503a28f054183bab0bb8c6b397dfb0/README.md)

> The caveats: no transformers, decorations or explanations, no custom grammars at runtime (grammars are precompiled by a build step), no `ansi` language, and no 500 ms per-line time limit.
>
> — [github.com/2018kguo/rill-highlight/blob/73574772cc503a28f054183bab0…](https://github.com/2018kguo/rill-highlight/blob/73574772cc503a28f054183bab0bb8c6b397dfb0/README.md)

> rill-highlight also spends about 20 ms once per process instantiating the wasm module
>
> — [github.com/2018kguo/rill-highlight/blob/73574772cc503a28f054183bab0…](https://github.com/2018kguo/rill-highlight/blob/73574772cc503a28f054183bab0bb8c6b397dfb0/README.md)

> The wasm module is 335 KB (135 KB gzipped).
>
> — [github.com/2018kguo/rill-highlight/blob/73574772cc503a28f054183bab0…](https://github.com/2018kguo/rill-highlight/blob/73574772cc503a28f054183bab0bb8c6b397dfb0/README.md)

> "shiki": "4.5.0",
>
> — [github.com/2018kguo/rill-highlight/blob/73574772cc503a28f054183bab0…](https://github.com/2018kguo/rill-highlight/blob/73574772cc503a28f054183bab0bb8c6b397dfb0/js/package.json)

> "license": "MIT",
>
> — [github.com/2018kguo/rill-highlight/blob/73574772cc503a28f054183bab0…](https://github.com/2018kguo/rill-highlight/blob/73574772cc503a28f054183bab0bb8c6b397dfb0/js/package.json)

</details>
