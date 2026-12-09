# snapgrep (in-process trigram code-search index for the Pi coding agent, Rust via N-API)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust core with a Node.js N-API addon (TypeScript extension)` · `MIT` · 🟢 active

> A warm in-process trigram index for agent code search that answers selective queries 37-1921x faster than spawning ripgrep, but only 2.6x when every file matches.

| | |
|---|---|
| **Beats** | ripgrep spawned per search (Pi's built-in grep tool), and Zoekt as the index-backed alternative |
| **Claimed result** | README: rare token 0.120 ms vs ripgrep 230.8 ms (1921×); escaped regex 3.188 vs 220.2 (69×); createServer in a 17 MB repo 2.065 vs 147.7 (72×); defineConfig 2.574 vs 142.9 (56×); import\.meta 4.179 vs 156.5 (37×); path-filtered 0.973 vs 8.0 (8×). Independent Linux single-core run: every file matches 6.98 vs 18.5 ms (2.6×). Versus Zoekt: 1.533 vs 70.4 ms down to 4.806 vs 13.8 ms (about 2.9x to 45.9x, derived from page data). Cold start to first query 662 ms / 508 ms. |
| **Workload** | Literal, regex, case-insensitive and path/glob-filtered code searches over a git snapshot of a 17 MB repository (and a 20 MB, 5,001-file synthetic repo), with identical query parameters and output limits; results checked byte-for-byte against ripgrep. |
| **Metric** | P50 latency per query, ms (7 iterations after 3 warmups) |
| **Measured** | 2026 |
| **Last commit** | 2026-08-15 |
| **Platforms** | Pi coding-agent extension; prebuilt for macOS, Linux glibc x64/arm64 and Windows x64 |
| **Install** | Pi extension (npm package snapgrep with per-platform addons) |
| **Links** | [repository](https://github.com/owen718/snapgrep) · [benchmark](https://github.com/owen718/snapgrep/blob/5760762aaccecd20641399725bf79b4b33b818bc/README.md) |

## Verdict

The 37x-1921x figures compare a warm, in-memory trigram index against a fresh ripgrep process that rereads every file, so they measure skipping I/O and process spawn rather than faster matching. The README is candid that the lead collapses to 2.6x when every file matches (6.98 vs 18.5 ms), that building the index costs about 0.5-0.7 s, and that 4 of 24 conformance queries fall back to ripgrep. Against Zoekt, the like-for-like index, the lead is 2.9x-45x on four queries (derived from page data). No hardware is given.

**Why tier C:** First-party; harness and query sets are in the repository and the method (P50 of 7 after 3 warmups, alternating) is stated, but the machine, OS and ripgrep version are not.

## Use it when

- An agent repeatedly searches a large repository for selective tokens or symbols
- You want index-backed search without running a sidecar daemon like Zoekt

## Skip it when

- Searches are one-off or the repository is small: index build (about 0.5 s) outweighs the savings
- Queries match most files, where the lead is only about 2.6x
- You rely on ripgrep's binary-file or advanced glob semantics, which fall back to ripgrep

## How it is fast

Keeps a compressed trigram index of a git snapshot inside the agent's process, so a search is a function call that reads posting lists and only the candidate files, instead of spawning ripgrep (about 6 ms floor) to reread the whole tree; versus Zoekt it also avoids HTTP, JSON and re-verification.

## What it costs

- Memory for the in-process index (0.38-0.91x the source size)
- Index is rebuilt after every file-modifying tool call

## Problems with the evidence

- Index-versus-scan comparison: ripgrep timings include process spawn and reading every file
- No hardware or ripgrep version stated
- 4 of 24 conformance queries are served by falling back to ripgrep

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> All numbers are P50 over 7 measured iterations after 3 warmups, kernel and ripgrep alternating within the same run, on the same repository snapshot with identical query parameters and output limits.
>
> — [github.com/owen718/snapgrep/blob/5760762aaccecd20641399725bf79b4b33…](https://github.com/owen718/snapgrep/blob/5760762aaccecd20641399725bf79b4b33b818bc/README.md)

> | Rare token, 1 match in 4,000 files | 0.120 ms | 230.8 ms | **1921×** | | Escaped regex, 1,200 matching files | 3.188 ms | 220.2 ms | **69×** | | `createServer` in a 17 MB repo | 2.065 ms | 147.7 ms | **72×** | | `defineConfig`, 186 candidate files | 2.574 ms | 142.9 ms | **56×** | | `import\.meta`, 538 candidate files | 4.179 ms | 156.5 ms | **37×** | | Path-filtered search | 0.973 ms | 8.0 ms |…
>
> — [github.com/owen718/snapgrep/blob/5760762aaccecd20641399725bf79b4b33…](https://github.com/owen718/snapgrep/blob/5760762aaccecd20641399725bf79b4b33b818bc/README.md)

> | Every file matches (5,001 files) | 6.98 ms | 18.5 ms | **2.6×** |
>
> — [github.com/owen718/snapgrep/blob/5760762aaccecd20641399725bf79b4b33…](https://github.com/owen718/snapgrep/blob/5760762aaccecd20641399725bf79b4b33b818bc/README.md)

> | Glob filter `*.yaml`, 800 files | 1.533 ms | 70.4 ms | 0.022 | | Case-insensitive, 500 files | 3.003 ms | 51.8 ms | 0.058 | | Glob filter `*.ts` | 3.053 ms | 14.8 ms | 0.206 | | Case-insensitive `defineConfig` | 4.806 ms | 13.8 ms | 0.347 |
>
> — [github.com/owen718/snapgrep/blob/5760762aaccecd20641399725bf79b4b33…](https://github.com/owen718/snapgrep/blob/5760762aaccecd20641399725bf79b4b33b818bc/README.md)

> | Cold start to first query | 662 ms | 508 ms |
>
> — [github.com/owen718/snapgrep/blob/5760762aaccecd20641399725bf79b4b33…](https://github.com/owen718/snapgrep/blob/5760762aaccecd20641399725bf79b4b33b818bc/README.md)

> A single ripgrep spawn has a floor of about 6 ms on this machine
>
> — [github.com/owen718/snapgrep/blob/5760762aaccecd20641399725bf79b4b33…](https://github.com/owen718/snapgrep/blob/5760762aaccecd20641399725bf79b4b33b818bc/README.md)

> Twenty of the twenty-four benchmark queries are served from the index today; the other four hit ripgrep's binary-file and NUL-byte output semantics
>
> — [github.com/owen718/snapgrep/blob/5760762aaccecd20641399725bf79b4b33…](https://github.com/owen718/snapgrep/blob/5760762aaccecd20641399725bf79b4b33b818bc/README.md)

</details>
