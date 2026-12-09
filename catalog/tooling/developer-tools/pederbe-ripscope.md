# Ripscope (cscope replacement for C)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> cscope-compatible C code browser: hundreds of times faster than plain cscope on lookups, 6-73x faster than cscope -q on text and assignment searches.

| | |
|---|---|
| **Beats** | cscope 15.9, the classic C code browser, both plain and with its inverted index (cscope -q) |
| **Claimed result** | Linux kernel selection (3,579 files), later searches: symbol 0.104 ms vs cscope 61.4 ms (590×) and cscope -q 0.158 ms (1.52×); text 28.1 ms vs 163 ms and 164 ms (5.84× over -q); egrep 12.6 ms vs 128 ms (10.2×); assignments 2 ms vs 69.2 ms and 145 ms (72.7× over -q) |
| **Workload** | Interactive cscope-style queries (symbol, definition, callers, text, egrep, assignments and more) against a sparse Linux kernel selection, Redis and zlib, on warm tmpfs indexes; search time excludes session start-up. |
| **Metric** | search latency in milliseconds (median of 32 observations per repetition) |
| **Hardware** | Intel Core i7-8550U (Linux); 2-vCPU Windows 11 VM |
| **OS** | Ubuntu Linux; Windows 11 |
| **Toolchain** | release builds of Ripscope 0.1.0 rc (revision 2fdce59) |
| **Measured** | 2026-10-19 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Linux, macOS, Windows |
| **Install** | cargo install ripscope (or the install script) |
| **Links** | [repository](https://github.com/pederbe/ripscope) · [documentation](https://ripscope.com/docs/reference/benchmarks) · [benchmark](https://github.com/pederbe/ripscope/blob/605e6008650ab32fc0528020f4c68718cef5f41e/docs/reference/benchmarks.md) |

## Verdict

On a 3,579-file Linux kernel selection, symbol, definition and caller lookups took about 0.1 ms against 20-61 ms for plain cscope (155-590x). Against cscope -q, which most large-tree users run, those lookups are 1.5x or inside the noise, and the large wins are text (5.8x), egrep (10.2x) and assignment searches (72.7x). The README states both, so the claim holds as written.

**Why tier A:** Public measurement record with source revisions and every timing, a stated machine (Intel i7-8550U, Ubuntu cscope 15.9-2build1), 32 observations per repetition and a stated significance rule.

## Use it when

- Browsing large C trees from Vim or Emacs with cscope bindings
- Text, egrep and assignment searches, where cscope -q still scans

## Skip it when

- You only do symbol and definition lookups and already run cscope -q: the difference is a fraction of a millisecond

## How it is fast

Keeps a persistent, incrementally refreshed index in a long-lived session, so lookups are index probes instead of cscope's scan of its cross-reference file, and text searches run over indexed content.

## What it costs

- Needs a running session to watch sources; on Windows each search first checks a marker file (0.3-0.5 ms)

## Problems with the evidence

- First-party benchmark on a laptop CPU
- Against cscope -q, several lookups are timing-inconclusive and one symbol-pattern search is 4.47x slower
- Sparse kernel selection, not the whole kernel

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> caller lookups take about a tenth of a millisecond, hundreds of times faster than cscope. Text searches run about 6 times faster than `cscope -q` and assignment searches over 70 times.
>
> — [github.com/pederbe/ripscope/blob/605e6008650ab32fc0528020f4c68718ce…](https://github.com/pederbe/ripscope/blob/605e6008650ab32fc0528020f4c68718cef5f41e/README.md)

> Linux · repetition 1 · Linux kernel selection · 3,579 files · Later searches · updates skipped Search Ripscope cscope cscope -q Symbol 0.104 61.4 Ripscope 590× faster 0.158 Ripscope 1.52× faster
>
> — [github.com/pederbe/ripscope/blob/605e6008650ab32fc0528020f4c68718ce…](https://github.com/pederbe/ripscope/blob/605e6008650ab32fc0528020f4c68718cef5f41e/docs/reference/benchmarks.md)

> Text 28.1 163 Ripscope 5.79× faster 164 Ripscope 5.84× faster
>
> — [github.com/pederbe/ripscope/blob/605e6008650ab32fc0528020f4c68718ce…](https://github.com/pederbe/ripscope/blob/605e6008650ab32fc0528020f4c68718cef5f41e/docs/reference/benchmarks.md)

> Egrep 12.6 128 Ripscope 10.1× faster 128 Ripscope 10.2× faster
>
> — [github.com/pederbe/ripscope/blob/605e6008650ab32fc0528020f4c68718ce…](https://github.com/pederbe/ripscope/blob/605e6008650ab32fc0528020f4c68718cef5f41e/docs/reference/benchmarks.md)

> Assignments 2 69.2 Ripscope 34.6× faster · better answers 145 Ripscope 72.7× faster · better answers
>
> — [github.com/pederbe/ripscope/blob/605e6008650ab32fc0528020f4c68718ce…](https://github.com/pederbe/ripscope/blob/605e6008650ab32fc0528020f4c68718cef5f41e/docs/reference/benchmarks.md)

> Symbol pattern 1.18 134 Ripscope 114× faster · better answers 0.263 cscope -q 4.47× faster · Ripscope has better answers
>
> — [github.com/pederbe/ripscope/blob/605e6008650ab32fc0528020f4c68718ce…](https://github.com/pederbe/ripscope/blob/605e6008650ab32fc0528020f4c68718cef5f41e/docs/reference/benchmarks.md)

> **Linux** uses native executables on an Intel i7-8550U, warm tmpfs source and indexes, and Ubuntu cscope 15.9-2build1.
>
> — [github.com/pederbe/ripscope/blob/605e6008650ab32fc0528020f4c68718ce…](https://github.com/pederbe/ripscope/blob/605e6008650ab32fc0528020f4c68718cef5f41e/docs/reference/benchmarks.md)

> Each Session measurement has 32 observations per repetition.
>
> — [github.com/pederbe/ripscope/blob/605e6008650ab32fc0528020f4c68718ce…](https://github.com/pederbe/ripscope/blob/605e6008650ab32fc0528020f4c68718cef5f41e/docs/reference/benchmarks.md)

</details>
