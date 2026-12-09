# rd (replace/delete text in files)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier D** (directional only) · ❌ Doesn't hold up · Open source · `Rust` · `GPL-3.0` · 🔴 abandoned

> Small regex replace/delete CLI claiming '2x' over GNU sed with no benchmark, and by its own README half the speed of sd.

| | |
|---|---|
| **Beats** | GNU sed (and sd alongside) |
| **Claimed result** | README: 'Much faster than GNU sed (2x), but slower than sd (2x) for large files' |
| **Workload** | Not stated (regex replacement in large files) |
| **Metric** | Not stated |
| **Last commit** | 2022-01-19 |
| **Platforms** | Any (CLI) |
| **Install** | cargo install rd |
| **Links** | [repository](https://github.com/leoliu0/red) · [documentation](https://docs.rs/crate/rd/latest) · [benchmark](https://github.com/leoliu0/red/blob/115e61643ad746367347bb76d0a8623bec84697b/README.md) |

## Verdict

The README's whole performance section is one sentence, 'Much faster than GNU sed (2x), but slower than sd (2x) for large files', with no file sizes, patterns, sed invocation, machine or timings anywhere in the repository. By the same sentence sd, a maintained tool already in this catalog, is twice as fast as rd.

**Why tier D:** A bare first-party ratio with no benchmark behind it.

## Skip it when

- You want a faster sed replacement: sd is twice as fast by rd's own account and maintained

## How it is fast

Not explained; it uses the regex crate's automata rather than sed's backtracking-free POSIX engine and line-by-line script interpreter.

## What it costs

- Only replace and delete-line operations, not sed's scripting language

## Problems with the evidence

- No benchmark, method or data published
- Last release 0.2.0 in August 2021

## Evidence

<details>
<summary>1 quote from the sources, checked 2026-12-09</summary>

> Much faster than GNU sed (2x), but slower than sd (2x) for large files. Similar to sd for small files
>
> — [github.com/leoliu0/red/blob/115e61643ad746367347bb76d0a8623bec84697…](https://github.com/leoliu0/red/blob/115e61643ad746367347bb76d0a8623bec84697b/README.md)

</details>
