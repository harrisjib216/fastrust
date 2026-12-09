# blackd-client (Rust client for the blackd formatting server)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `GPL-3.0` · 🔴 abandoned

> Tiny client that sends a file to a running blackd server, formatting it about 12x sooner than starting black for each file.

| | |
|---|---|
| **Beats** | Running the black command-line formatter per file (black --fast -) |
| **Claimed result** | black --fast: 296.8 ms vs blackd-client: 23.7 ms (about 12.5x, derived from page data); README: "more than 10x faster". |
| **Workload** | Formatting one Python source file (subclean/core/parser.py) piped through stdin |
| **Metric** | wall-clock time per invocation (hyperfine mean) |
| **Measured** | 2021-04 |
| **Last commit** | 2023-02-21 |
| **Platforms** | Linux and macOS (needs a running blackd server) |
| **Install** | cargo install blackd-client |
| **Links** | [repository](https://github.com/disrupted/blackd-client) · [benchmark](https://github.com/disrupted/blackd-client/blob/33d40f99cc27d04c5d8fc73c97ea763d08c55561/README.md) |

## Verdict

The hyperfine numbers (23.7 ms vs 296.8 ms, about 12.5x) are real, but the saving comes from blackd, Black's own long-running HTTP server, which skips Python start-up and module imports on every call; the Rust client only posts the file to it, so any small HTTP client gets the same win. The measurement is one file from April 2021 on an unstated machine, and the repository has been idle since February 2023.

**Why tier C:** First-party hyperfine runs with the commands shown; no hardware, file size or Black version stated.

## Use it when

- Editor format-on-save with Black where per-call start-up is the bottleneck

## Skip it when

- You cannot keep a blackd process running
- You are free to switch formatters: a Black-compatible formatter written in Rust removes the daemon altogether

## How it is fast

Black runs once as the blackd HTTP daemon with its modules already loaded; the client is a small native binary that posts stdin to it and prints the result, so per-file cost is an HTTP round trip instead of Python start-up.

## What it costs

- Needs a separate blackd server process (pip install 'black[d]')

## Problems with the evidence

- One file, one run set, unstated machine and Black version, April 2021
- The speed-up belongs to blackd, not to the client being written in Rust

## Evidence

<details>
<summary>3 quotes from the sources, checked 2026-12-09</summary>

> ❯ hyperfine 'cat subclean/core/parser.py | black --fast -' Time (mean ± σ):     296.8 ms ±  41.3 ms    [User: 228.7 ms, System: 51.1 ms]
>
> — [github.com/disrupted/blackd-client/blob/33d40f99cc27d04c5d8fc73c97e…](https://github.com/disrupted/blackd-client/blob/33d40f99cc27d04c5d8fc73c97ea763d08c55561/README.md)

> ❯ hyperfine 'cat subclean/core/parser.py | blackd-client' Time (mean ± σ):      23.7 ms ±   3.7 ms    [User: 2.7 ms, System: 4.8 ms]
>
> — [github.com/disrupted/blackd-client/blob/33d40f99cc27d04c5d8fc73c97e…](https://github.com/disrupted/blackd-client/blob/33d40f99cc27d04c5d8fc73c97ea763d08c55561/README.md)

> **Result:** blackd is more than 10x faster! :rocket:
>
> — [github.com/disrupted/blackd-client/blob/33d40f99cc27d04c5d8fc73c97e…](https://github.com/disrupted/blackd-client/blob/33d40f99cc27d04c5d8fc73c97ea763d08c55561/README.md)

</details>
