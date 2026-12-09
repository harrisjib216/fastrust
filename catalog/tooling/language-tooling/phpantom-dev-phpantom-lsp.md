# PHPantom (PHP language server)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Rust PHP language server; ready in 2 s on a cold start of a large Laravel project vs 11 s for Intelephense and over a minute for Phpactor, but no faster than Intelephense's cached restart.

| | |
|---|---|
| **Beats** | Intelephense (the most-installed PHP language server, Node.js), with PHP Tools, Phpactor and PhpStorm also compared |
| **Claimed result** | Production Laravel codebase (5.1K PHP files, 389k lines; 1.3K Blade templates; 27k vendor files), PHPantom / Intelephense / PHP Tools / Phpactor / PHPStorm: time to ready 2 s / 11 s (1 s from cache) / 10 s / 1 min 34 s (4 s) / 1 min 7 s (5 s); RAM 578 MB / 766 MB / 594 MB / 467 MB / 2 GB; CPU time 17 s / 16 s / 36 s / 5 min 33 s / 17 min 55 s; disk cache none / 51 MB / none / 2.3 GB / 379 MB. |
| **Workload** | Opening a production Laravel project in the editor and waiting until full type intelligence is available on a cold start (first index), then measuring steady resident memory and total CPU time |
| **Metric** | time to ready (wall clock), steady RSS, CPU time, disk cache size |
| **Last commit** | 2026-12-09 |
| **Platforms** | macOS, Linux and Windows (any editor with LSP support) |
| **Install** | brew install phpantom-lsp (or cargo install phpantom_lsp) |
| **Links** | [repository](https://github.com/phpantom-dev/phpantom_lsp) · [documentation](https://phpantom-dev.github.io/phpantom_lsp/) · [benchmark](https://github.com/PHPantom-dev/phpantom_lsp/blob/6529e9a16cd5f8837c4ffd118848b1409d1b23a6/README.md) |

## Verdict

On the authors' Laravel codebase PHPantom reached full type intelligence in 2 s on a cold start against 11 s for Intelephense, 10 s for PHP Tools, 1 min 34 s for Phpactor and 1 min 7 s for PhpStorm, with 578 MB RAM against 766 MB for Intelephense. But PHPantom keeps no disk cache, so every start costs its 2 s, while Intelephense restarts from its cache in 1 s; total CPU time was level with Intelephense (17 s vs 16 s), and Phpactor used less RAM (467 MB). The win is a faster first index and lower memory than Intelephense, not across-the-board speed.

**Why tier C:** First-party, single private production codebase, approximate wall-clock times, no hardware, OS or competitor versions stated.

## Use it when

- You open large PHP (especially Laravel, Symfony or WordPress) projects often in fresh environments such as containers or CI-style workspaces, where there is no warm index cache
- You want lower memory use than Intelephense or PhpStorm on big codebases

## Skip it when

- You restart the editor on the same project: Intelephense's cached start (1 s) was faster than PHPantom's 2 s
- Memory is the main constraint: Phpactor used less RAM on the same project

## How it is fast

A native multi-threaded indexer parses the project and vendor tree in the background without a Node.js or JVM runtime, and type intelligence is served while indexing continues.

## What it costs

- No on-disk index, so the full index is rebuilt at every launch

## Problems with the evidence

- One private codebase and approximate wall-clock times; no machine or tool versions
- Phpactor, PhpStorm and Intelephense numbers in parentheses are cached starts, which PHPantom does not offer
- The feature columns of the same table are the authors' assessment of competitors

## Evidence

<details>
<summary>3 quotes from the sources, checked 2026-12-09</summary>

> |                                          | PHPantom | Intelephense | PHP Tools  | Phpactor    | PHPStorm    |
>
> — [github.com/PHPantom-dev/phpantom_lsp/blob/6529e9a16cd5f8837c4ffd118…](https://github.com/PHPantom-dev/phpantom_lsp/blob/6529e9a16cd5f8837c4ffd118848b1409d1b23a6/README.md)

> | Time to ready (from cache)               | 2 s      | 11 s (1 s)   | 10 s       | 1 min 34 s (4 s) | 1 min 7 s (5 s)        | | RAM                                      | 578 MB   | 766 MB       | 594 MB     | 467 MB      | 2 GB        | | CPU time                                 | 17 s     | 16 s         | 36 s       | 5 min 33 s  | 17 min 55 s | | Disk cache                               | -  …
>
> — [github.com/PHPantom-dev/phpantom_lsp/blob/6529e9a16cd5f8837c4ffd118…](https://github.com/PHPantom-dev/phpantom_lsp/blob/6529e9a16cd5f8837c4ffd118848b1409d1b23a6/README.md)

> Performance measured on a production Laravel codebase: 5.1K PHP files (389k lines) and 1.3K Blade templates (88k lines), with 27k vendor files (1.7M lines). Time to ready is the approximate wall-clock time from launch until full type intelligence is available on a cold start (first index).
>
> — [github.com/PHPantom-dev/phpantom_lsp/blob/6529e9a16cd5f8837c4ffd118…](https://github.com/PHPantom-dev/phpantom_lsp/blob/6529e9a16cd5f8837c4ffd118848b1409d1b23a6/README.md)

</details>
