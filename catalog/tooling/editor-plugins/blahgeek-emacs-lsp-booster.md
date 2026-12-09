# emacs-lsp-booster (LSP wrapper for lsp-mode and eglot)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered editor plugins (Neovim, Vim, Emacs)](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Rust wrapper that turns LSP JSON into Elisp bytecode so Emacs reads it faster; its ~4x parsing figure lives in a CI log and predates Emacs 30's new JSON parser.

| | |
|---|---|
| **Beats** | Emacs's built-in json-parse-buffer/json-parse-string as used by lsp-mode and eglot (libjansson-based through Emacs 29, a native parser since Emacs 30) |
| **Claimed result** | This improves the message parsing performance in Emacs by ~4x for large json objects |
| **Workload** | Parsing large LSP JSON messages inside Emacs: json-parse-string on the JSON text vs read plus eval of the booster's bytecode text, 100 iterations each |
| **Metric** | benchmark-run elapsed time (100 iterations) |
| **Last commit** | 2026-04-12 |
| **Platforms** | Linux and Windows release binaries (macOS binary unsigned); any platform via cargo install; local stdio LSP servers only |
| **Install** | cargo install emacs-lsp-booster, then wrap the server command and advise lsp-mode's or eglot's JSON parser |
| **Links** | [repository](https://github.com/blahgeek/emacs-lsp-booster) · [documentation](https://crates.io/crates/emacs-lsp-booster) · [benchmark](https://github.com/blahgeek/emacs-lsp-booster/blob/004bb508c9a2d2877b9145fcccd5437f23a0b669/README.md) |

## Verdict

The README's one number, that converting server JSON into Elisp bytecode 'improves the message parsing performance in Emacs by ~4x for large json objects', points to a GitHub Actions job log rather than a published table, so the figure cannot be checked from the repository. It was measured against json-parse-string as it was before Emacs 30, which dropped libjansson for a new built-in JSON parser; no comparison against that parser has been published. The repository does ship the benchmark script (tests/benchmark_and_compare.template.el, 100 runs of each with GC disabled), and the wrapper's other benefit, non-blocking I/O threads between Emacs and the server, is not a parsing-speed claim.

**Why tier D:** First-party README figure whose data lives only in a CI log; the benchmark script is public but no results, machine or Emacs version are published with it.

## Use it when

- lsp-mode or eglot stutters on servers that send very large responses (completion lists, diagnostics) on Emacs 29 or earlier
- The UI freezes while a busy server and Emacs block each other on stdio

## Skip it when

- Your LSP server talks over a network port: only stdio servers can be wrapped
- You are on Emacs 30 or later and have not measured a parsing bottleneck: the baseline it was measured against is gone
- You use the native-jsonrpc fork of Emacs, which the README says not to combine with it

## How it is fast

The wrapper sits between Emacs and the language server, parses each JSON message in Rust and re-emits it as a bytecode object that constructs the same plists, deduplicating repeated keys; Emacs's reader handles that text faster than its JSON parser handled the original. Separate reader and writer threads buffer messages so neither side blocks the other on a full pipe.

## What it costs

- An extra process and binary in the LSP pipeline
- Configuration differs between lsp-mode and eglot and must track their internals

## Problems with the evidence

- The ~4x figure's data is only in a linked GitHub Actions log
- Measured before Emacs 30 replaced libjansson; no newer comparison is published
- Requires advising lsp-mode's or eglot's JSON parsing function in your init file

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> It converts json messages from the server at high speed directly into **elisp bytecode** (in text representation) for Emacs to read.
>
> — [github.com/blahgeek/emacs-lsp-booster/blob/004bb508c9a2d2877b9145fc…](https://github.com/blahgeek/emacs-lsp-booster/blob/004bb508c9a2d2877b9145fcccd5437f23a0b669/README.md)

> This improves the message parsing performance in Emacs by ~4x for large json objects; see benchmark result [here](https://github.com/blahgeek/emacs-lsp-booster/actions/runs/7416840025/job/20182439682#step:5:142)
>
> — [github.com/blahgeek/emacs-lsp-booster/blob/004bb508c9a2d2877b9145fc…](https://github.com/blahgeek/emacs-lsp-booster/blob/004bb508c9a2d2877b9145fcccd5437f23a0b669/README.md)

> It separates reading and writing into different threads and keeps pending messages in internal buffers within each thread, to avoid blocking on IO.
>
> — [github.com/blahgeek/emacs-lsp-booster/blob/004bb508c9a2d2877b9145fc…](https://github.com/blahgeek/emacs-lsp-booster/blob/004bb508c9a2d2877b9145fcccd5437f23a0b669/README.md)

> At present only local lsp server programs which communicate by standard input/output can be wrapped, not servers communicating over network ports (local or remote).
>
> — [github.com/blahgeek/emacs-lsp-booster/blob/004bb508c9a2d2877b9145fc…](https://github.com/blahgeek/emacs-lsp-booster/blob/004bb508c9a2d2877b9145fcccd5437f23a0b669/README.md)

> (message "Benchmark json-parse-string 100 times: %s"
>
> — [github.com/blahgeek/emacs-lsp-booster/blob/004bb508c9a2d2877b9145fc…](https://github.com/blahgeek/emacs-lsp-booster/blob/004bb508c9a2d2877b9145fcccd5437f23a0b669/tests/benchmark_and_compare.template.el)

> (message "Benchmark read & eval bytecode 100 times: %s"
>
> — [github.com/blahgeek/emacs-lsp-booster/blob/004bb508c9a2d2877b9145fc…](https://github.com/blahgeek/emacs-lsp-booster/blob/004bb508c9a2d2877b9145fcccd5437f23a0b669/tests/benchmark_and_compare.template.el)

> ** Native JSON support is now always available; libjansson is no longer used.
>
> — [github.com/emacs-mirror/emacs/blob/3e3f6544507d27b9595b5778e4d318ae…](https://github.com/emacs-mirror/emacs/blob/3e3f6544507d27b9595b5778e4d318ae8c965107/etc/NEWS.30)

</details>
