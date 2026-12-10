# sphinx-ultra (Sphinx reimplementation)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Static site generators and docs builders](README.md)</sub>

**Tier D** (directional only) · ❌ Doesn't hold up · No open-source license · `Rust` · `MIT` · 🟢 active

> A Rust reimplementation of sphinx-build whose early '16.7x faster than Sphinx' table was withdrawn: its HTML pages are still placeholders and no end-to-end numbers exist.

| | |
|---|---|
| **Beats** | sphinx-build (Sphinx, Python), the standard documentation builder for Python projects |
| **Claimed result** | Early README (releases 0.1.1 to 0.1.3), 10,000 RST files: full build Standard Sphinx 12m 30s vs Rust builder 45s ('16.7x faster'); incremental 2m 15s vs 8s ('16.9x faster'); memory 2.1 GB vs 450 MB. Current README: no end-to-end numbers published |
| **Workload** | Building HTML documentation from a project of 10,000 reStructuredText files (corpus not identified) |
| **Metric** | wall time per build; peak memory |
| **Measured** | 2025-09 |
| **Last commit** | 2026-11-24 |
| **Platforms** | Linux, macOS, Windows binaries |
| **Install** | cargo install sphinx-ultra --locked |
| **Links** | [repository](https://github.com/salioglu/sphinx-ultra) · [documentation](https://docs.rs/sphinx-ultra) · [benchmark](https://docs.rs/crate/sphinx-ultra/0.1.1/source/README.md) |

## Verdict

The September 2025 README claimed a full build of 10,000 RST files in 45s against 12m 30s for standard Sphinx (16.7x) and incremental builds 16.9x faster, with no method, versions or hardware. The current README withdraws performance claims ('No end-to-end numbers are published yet') because every HTML page is still a placeholder holding the escaped source text, and the repository's own status audit says the criterion benchmark panics on a missing file and otherwise times placeholder writes. The 16.7x figure therefore measured a builder that did not render Sphinx output.

**Why tier D:** The only published numbers are an early first-party table without method, hardware or corpus, since retracted by the project itself.

## Use it when

- You want to follow or contribute to a verified-parity Sphinx reimplementation
- You only need its Sphinx-compatible diagnostics, objects.inv or searchindex.js output

## Skip it when

- You need rendered HTML documentation: the page body is a placeholder of the escaped source
- You need themes, Markdown or Sphinx extensions

## How it is fast

Planned: a parallel read phase and persisted incremental build environment natively in Rust, against Sphinx's Python pipeline. Today only the parse, transform, environment and index stages are real; page rendering is a stub, so no build-time comparison is meaningful yet.

## What it costs

- Pre-1.0 and incomplete; extension and theme support is on the roadmap
- Parity is checked against Sphinx 9.1.0 and docutils 0.22.4 only

## Problems with the evidence

- The 16.7x and 16.9x figures came with no corpus, hardware, versions or method, and were removed from later READMEs
- The project states it is not yet a replacement for sphinx-build in production

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> Compared to standard Sphinx builder on a project with 10,000 RST files:
>
> — [docs.rs/crate/sphinx-ultra/0.1.1/source/README.md](https://docs.rs/crate/sphinx-ultra/0.1.1/source/README.md)

> | Full Build | 12m 30s | 45s | **16.7x faster** |
>
> — [docs.rs/crate/sphinx-ultra/0.1.1/source/README.md](https://docs.rs/crate/sphinx-ultra/0.1.1/source/README.md)

> | Incremental Build | 2m 15s | 8s | **16.9x faster** |
>
> — [docs.rs/crate/sphinx-ultra/0.1.1/source/README.md](https://docs.rs/crate/sphinx-ultra/0.1.1/source/README.md)

> | Memory Usage | 2.1 GB | 450 MB | **4.7x less** |
>
> — [docs.rs/crate/sphinx-ultra/0.1.1/source/README.md](https://docs.rs/crate/sphinx-ultra/0.1.1/source/README.md)

> No end-to-end numbers are published yet. The parallel read phase, the incremental environment and the search/inventory writers are real, but a benchmark that stops at a placeholder page would measure the wrong thing.
>
> — [github.com/salioglu/sphinx-ultra/blob/4aed0bac816d8d284a309ba856013…](https://github.com/salioglu/sphinx-ultra/blob/4aed0bac816d8d284a309ba856013dcf1d40e325/README.md)

> > **Pre-1.0. Not yet a replacement for `sphinx-build` in production.**
>
> — [github.com/salioglu/sphinx-ultra/blob/4aed0bac816d8d284a309ba856013…](https://github.com/salioglu/sphinx-ultra/blob/4aed0bac816d8d284a309ba856013dcf1d40e325/README.md)

> | **HTML pages** | 🔴 Placeholder | each page is `<html><body>` + the escaped source;
>
> — [github.com/salioglu/sphinx-ultra/blob/4aed0bac816d8d284a309ba856013…](https://github.com/salioglu/sphinx-ultra/blob/4aed0bac816d8d284a309ba856013dcf1d40e325/README.md)

> `benches/builder_benchmark.rs` panics at line 69 (`No such file or directory`)
>
> — [github.com/salioglu/sphinx-ultra/blob/4aed0bac816d8d284a309ba856013…](https://github.com/salioglu/sphinx-ultra/blob/4aed0bac816d8d284a309ba856013dcf1d40e325/docs/IMPLEMENTATION_STATUS.md)

</details>
