# yek (repository-to-LLM-context serializer)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Serializes a repository into LLM-ready text in parallel; one run on Next.js took 5.19 s vs 22.24 min for Repomix, under different default work.

| | |
|---|---|
| **Beats** | Repomix (Node.js) with default settings |
| **Claimed result** | Serializing the Next.js repository, fish `time`: yek executed in 5.19 secs (usr 2.85 secs, sys 6.31 secs); Repomix 22.24 mins (usr 21.99 mins). README: 'yek is 230x faster than repomix'; the stated wall times give 257x (derived from page data) |
| **Workload** | Serializing the whole Next.js repository into text for an LLM prompt, each tool with its default options |
| **Metric** | time (one run) |
| **Measured** | 2025-01 |
| **Last commit** | 2026-11-15 |
| **Platforms** | Linux, macOS and Windows (CLI and library) |
| **Install** | cargo install yek (or the install script or release binaries) |
| **Links** | [repository](https://github.com/bodo-run/yek) · [documentation](https://docs.rs/yek) · [benchmark](https://github.com/bodo-run/yek/blob/8ffe7f94ae38a884cc79b4684f7a9e468e63cb1a/README.md) |

## Verdict

One `time` run each on the Next.js repository: yek 5.19 s against 22.24 min for Repomix, which the README calls 230x (the stated times give 257x). The two tools did different work by default (Repomix runs a secret-scanning pass over every file and its token counting, yek chunks by size), no versions or hardware are given, and the run dates from January 2025.

**Why tier B:** The README's single `time` run per tool (no versions, hardware or commit) is checked by an independent July 2026 hyperfine run on the same repository by the author of a competing tool, with versions, commit, container limits and output file counts stated; it found a far smaller gap.

## Use it when

- Packing large repositories into prompts repeatedly, where Repomix's per-file checks take minutes
- You want git-history-aware file ordering and size/token caps from a single static binary

## Skip it when

- You rely on Repomix's secret scanning or output formats
- Small repositories, where both tools finish in seconds

## How it is fast

yek walks the tree honouring .gitignore, skips binary and large files by built-in patterns, ranks files using Git history, and processes files in parallel into size- or token-capped output from a native binary. Repomix is a Node.js tool that by default also runs a per-file security check and token counting, which dominates on a large repository.

## What it costs

- Fewer output formats and no built-in secret scanning compared with Repomix

## Problems with the evidence

- One run per tool, no versions, no hardware, no Next.js commit
- Defaults differ: Repomix's security check and token counting run on every file, so the ratio mixes tool speed with skipped work
- The README's 230x does not match its own timings (257x)
- January 2025 numbers; both tools have changed since (yek is at 0.26)
- Artur Daschevici, author of the competing gnaw tool, reran the comparison in July 2026 with hyperfine (10 runs, Docker limited to 8 CPUs and 8 GB, Next.js at commit 70e3934, scanning off where possible, output file counts checked to within about 1%): yek 0.25.5 took 8.05 s against 35.44 s for Repomix 1.16.0 including Node startup, about 4.4x rather than 230x (derived from page data), and yek used about one core (cpu× 1.0) while gnaw and code2prompt finished in about 1.6 to 2.1 s.

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-10</summary>

> Here is a benchmark comparing it to [Repomix](https://github.com/yamadashy/repomix) serializing the [Next.js](https://github.com/vercel/next.js) project:
>
> — [github.com/bodo-run/yek/blob/8ffe7f94ae38a884cc79b4684f7a9e468e63cb…](https://github.com/bodo-run/yek/blob/8ffe7f94ae38a884cc79b4684f7a9e468e63cb1a/README.md)

> time yek Executed in    5.19 secs    fish           external    usr time    2.85 secs   54.00 micros    2.85 secs    sys time    6.31 secs  629.00 micros    6.31 secs
>
> — [github.com/bodo-run/yek/blob/8ffe7f94ae38a884cc79b4684f7a9e468e63cb…](https://github.com/bodo-run/yek/blob/8ffe7f94ae38a884cc79b4684f7a9e468e63cb1a/README.md)

> time repomix Executed in   22.24 mins    fish           external    usr time   21.99 mins    0.18 millis   21.99 mins
>
> — [github.com/bodo-run/yek/blob/8ffe7f94ae38a884cc79b4684f7a9e468e63cb…](https://github.com/bodo-run/yek/blob/8ffe7f94ae38a884cc79b4684f7a9e468e63cb1a/README.md)

> `yek` is **230x faster** than `repomix`.
>
> — [github.com/bodo-run/yek/blob/8ffe7f94ae38a884cc79b4684f7a9e468e63cb…](https://github.com/bodo-run/yek/blob/8ffe7f94ae38a884cc79b4684f7a9e468e63cb1a/README.md)

> `yek` is fast. It's written in Rust and does many things in parallel to speed up processing.
>
> — [github.com/bodo-run/yek/blob/8ffe7f94ae38a884cc79b4684f7a9e468e63cb…](https://github.com/bodo-run/yek/blob/8ffe7f94ae38a884cc79b4684f7a9e468e63cb1a/README.md)

> Posted on Jul 29
>
> — [dev.to/adaschevici/choosing-what-the-model-sees-a-repo-to-prompt-to…](https://dev.to/adaschevici/choosing-what-the-model-sees-a-repo-to-prompt-tool-for-2026-46ai)

> So I forked code2prompt and built gnaw
>
> — [dev.to/adaschevici/choosing-what-the-model-sees-a-repo-to-prompt-to…](https://dev.to/adaschevici/choosing-what-the-model-sees-a-repo-to-prompt-tool-for-2026-46ai)

> Docker, --cpus 8 --memory 8g
>
> — [dev.to/adaschevici/choosing-what-the-model-sees-a-repo-to-prompt-to…](https://dev.to/adaschevici/choosing-what-the-model-sees-a-repo-to-prompt-tool-for-2026-46ai)

> Corpus: vercel/next.js at 70e3934
>
> — [dev.to/adaschevici/choosing-what-the-model-sees-a-repo-to-prompt-to…](https://dev.to/adaschevici/choosing-what-the-model-sees-a-repo-to-prompt-tool-for-2026-46ai)

> hyperfine, 10 runs, warmup, mean ± σ.
>
> — [dev.to/adaschevici/choosing-what-the-model-sees-a-repo-to-prompt-to…](https://dev.to/adaschevici/choosing-what-the-model-sees-a-repo-to-prompt-tool-for-2026-46ai)

> Run 1 turns scanning off where it can be turned off.
>
> — [dev.to/adaschevici/choosing-what-the-model-sees-a-repo-to-prompt-to…](https://dev.to/adaschevici/choosing-what-the-model-sees-a-repo-to-prompt-tool-for-2026-46ai)

> yek 8.05 ± 0.20 s 228 MB 1.0 26,790 git:0.25.5
>
> — [dev.to/adaschevici/choosing-what-the-model-sees-a-repo-to-prompt-to…](https://dev.to/adaschevici/choosing-what-the-model-sees-a-repo-to-prompt-tool-for-2026-46ai)

> repomix 35.44 ± 1.87 s 769 MB 1.1 26,928 repomix@1.16.0 , incl. Node startup
>
> — [dev.to/adaschevici/choosing-what-the-model-sees-a-repo-to-prompt-to…](https://dev.to/adaschevici/choosing-what-the-model-sees-a-repo-to-prompt-tool-for-2026-46ai)

> And no, repomix is not the 22-minute dinosaur from the old yek benchmark everyone still quotes.
>
> — [dev.to/adaschevici/choosing-what-the-model-sees-a-repo-to-prompt-to…](https://dev.to/adaschevici/choosing-what-the-model-sees-a-repo-to-prompt-tool-for-2026-46ai)

</details>
