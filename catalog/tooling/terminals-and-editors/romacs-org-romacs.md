# Romacs (Emacs in Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Terminals, editors and shells](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust (with Emacs Lisp)` · `GPL-3.0-or-later` · 🟢 active

> Emacs-compatible editor rewritten in Rust with a multi-threaded core; 1.2-180x faster than GNU Emacs on editing operations, slower on pure Elisp.

| | |
|---|---|
| **Beats** | GNU Emacs 32.0.50 (45b0f769) with byte-compiled .elc and native compilation; notmuch 0.40 and smtpmail for mail |
| **Claimed result** | Ryzen 9 5950X, median of 3, Romacs vs GNU Emacs: syntax-ppss on xdisp.c 594 µs vs 108 ms (181×); opening a 15 MB C header 12.9 ms vs 1.90 s (147×); typing a key in xdisp.c 1.04 ms vs 15.4 ms (15×); keep-lines on 23.4 MB 423 ms vs 5.22 s (12×). Slower: C-f in plain text 523 µs vs 80.7 µs (0.15×), startup -Q --batch 90.6 vs 62.1 ms (0.69×), undo flush-lines on 23.4 MB plain 312 vs 34.1 ms (0.11×); elisp-benchmarks geometric mean 1.96 s vs 1.81 s for GNU .elc |
| **Workload** | Interactive GUI operations under headless labwc (UI-freeze time and total wall time), large-file and bulk editing, syntax and font-lock, mail indexing and search, and GNU ELPA elisp-benchmarks 1.16, with pinned inputs and tree-sitter grammar. |
| **Metric** | time (wall clock, UI freeze), CPU instructions |
| **Hardware** | AMD Ryzen 9 5950X; also a ThinkPad X220 (Core i5-2520M) |
| **OS** | Linux x86_64 (headless labwc Wayland compositor for GUI tests) |
| **Toolchain** | Rust 1.96.1 (rust-toolchain.toml); release profile with LTO and codegen-units = 1 |
| **Measured** | 2026-12-06 |
| **Last commit** | 2026-12-07 |
| **Platforms** | x86_64 Linux with glibc 2.39+, Wayland or X11 with a Vulkan driver |
| **Install** | curl -fsSL https://thanosapollo.org/romacs/install.sh \| bash, or cargo build --release from the repository |
| **Links** | [repository](https://github.com/romacs-org/romacs) · [benchmark](https://github.com/romacs-org/romacs/blob/54196e41612647cecafc649d542969bf5eb39494/doc/benchmarks.md) |

## Verdict

The 180x headline is one syntax-ppss test (594 µs vs 108 ms); most interactive and batch operations are 1.2x to 35x faster and none of the tested GUI operations freeze past a frame, but some are slower (C-f in plain text 0.15x, batch startup 0.69x, undo of plain flush-lines 0.11x), and pure Elisp runs about as fast as GNU's .elc bytecode and roughly 3x slower than native compilation.

**Why tier A:** The harness and commands are published, with the CPU, the pinned GNU Emacs build, the median-of-3 rule, instruction counts and losses reported; the Rust toolchain and release profile are pinned in the repository. First-party.

## Use it when

- Large files, big tree-sitter buffers or bulk edits that freeze GNU Emacs
- Mail and search workflows where blocking SMTP or indexing stalls the UI

## Skip it when

- Your workload is CPU-heavy pure Elisp: GNU native compilation is about 3x faster
- You need full GNU Emacs package compatibility on platforms other than x86_64 Linux

## How it is fast

Editing primitives, syntax scanning and display run in Rust with tree-sitter-backed syntax state, and heavy Lisp work moves to worker threads so the UI loop keeps under a frame; Elisp itself runs on a bytecode VM without a JIT.

## What it costs

- Higher peak memory on large files (215 vs 153 MiB at 100 MB)
- A young reimplementation of a huge API surface; packages may hit missing functions

## Problems with the evidence

- First-party benchmarks, three runs per figure
- The 180x figure is the best single test; it is not typical
- Several sub-millisecond keys are slower in wall time, which the author attributes to headless Wayland frame submission

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> Every figure is the median of 3 runs on a quiet host
>
> — [github.com/romacs-org/romacs/blob/54196e41612647cecafc649d542969bf5…](https://github.com/romacs-org/romacs/blob/54196e41612647cecafc649d542969bf5eb39494/doc/benchmarks.md)

> ## AMD Ryzen 9 5950X (x86_64 Linux)
>
> — [github.com/romacs-org/romacs/blob/54196e41612647cecafc649d542969bf5…](https://github.com/romacs-org/romacs/blob/54196e41612647cecafc649d542969bf5eb39494/doc/benchmarks.md)

> | `syntax-ppss` `xdisp.c` (`c-ts-mode`, 10 edits) | **594 µs** | 108 ms | **181×** | `0.004×` |
>
> — [github.com/romacs-org/romacs/blob/54196e41612647cecafc649d542969bf5…](https://github.com/romacs-org/romacs/blob/54196e41612647cecafc649d542969bf5eb39494/doc/benchmarks.md)

> | Open 15 MB C header (`c-ts-mode`) — total wall | **12.9 ms** | 1.90 s | **147×** | `0.14×` |
>
> — [github.com/romacs-org/romacs/blob/54196e41612647cecafc649d542969bf5…](https://github.com/romacs-org/romacs/blob/54196e41612647cecafc649d542969bf5eb39494/doc/benchmarks.md)

> | Type a key in `xdisp.c` (`c-ts-mode`, GUI) | **1.04 ms** | 15.4 ms | **15×** | `0.29×` |
>
> — [github.com/romacs-org/romacs/blob/54196e41612647cecafc649d542969bf5…](https://github.com/romacs-org/romacs/blob/54196e41612647cecafc649d542969bf5eb39494/doc/benchmarks.md)

> | `keep-lines` 23.4 MB plain | **423 ms** | 5.22 s | **12×** | `0.07×` |
>
> — [github.com/romacs-org/romacs/blob/54196e41612647cecafc649d542969bf5…](https://github.com/romacs-org/romacs/blob/54196e41612647cecafc649d542969bf5eb39494/doc/benchmarks.md)

> | Key `C-f` in plain text¹ | 523 µs | **80.7 µs** | 0.15× | `0.17×` |
>
> — [github.com/romacs-org/romacs/blob/54196e41612647cecafc649d542969bf5…](https://github.com/romacs-org/romacs/blob/54196e41612647cecafc649d542969bf5eb39494/doc/benchmarks.md)

> | `startup -Q --batch` (process to exit) | 90.6 ms | **62.1 ms** | 0.69× | `0.87×` |
>
> — [github.com/romacs-org/romacs/blob/54196e41612647cecafc649d542969bf5…](https://github.com/romacs-org/romacs/blob/54196e41612647cecafc649d542969bf5eb39494/doc/benchmarks.md)

> | `undo flush-lines` 23.4 MB plain (no markers) | 312 ms | **34.1 ms** | 0.11× | `7.99×` |
>
> — [github.com/romacs-org/romacs/blob/54196e41612647cecafc649d542969bf5…](https://github.com/romacs-org/romacs/blob/54196e41612647cecafc649d542969bf5eb39494/doc/benchmarks.md)

> | **Geometric mean (20 members)** | 1.96 s | **1.81 s** | — | 1.08× (**0.92×** instr) | — |
>
> — [github.com/romacs-org/romacs/blob/54196e41612647cecafc649d542969bf5…](https://github.com/romacs-org/romacs/blob/54196e41612647cecafc649d542969bf5eb39494/doc/benchmarks.md)

> On tight pure-Elisp loops, GNU’s native-comp is still ~3x faster than Romacs
>
> — [thanosapollo.org/posts/romacs-intro/](https://thanosapollo.org/posts/romacs-intro/)

</details>
