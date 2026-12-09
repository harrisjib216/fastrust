# stagelint (run linters and formatters on staged git files)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Staged-file hook runner in Rust with three-way merge of partial stages; 15-76 ms of overhead against pre-commit's and lint-staged's 0.44-0.67 s.

| | |
|---|---|
| **Beats** | pre-commit 4.6.2 and lint-staged 17.3.0, the standard staged-file hook runners (also Lefthook 2.1.10 and nano-staged 1.0.2) |
| **Claimed result** | 10 staged files, fully / partially staged: stagelint 15ms / 30ms vs pre-commit 450ms / 525ms and lint-staged 437ms / 530ms (Lefthook 152ms / 373ms, nano-staged 224ms / 311ms). 100 staged files: stagelint 19ms / 76ms vs pre-commit 486ms / 612ms and lint-staged 455ms / 672ms (Lefthook 163ms / 537ms, nano-staged 249ms / 425ms). README: 5 to 30 times faster. Range 5.6x (nano-staged, 100 partial) to 30x (pre-commit, 10 full) (derived from page data) |
| **Workload** | A generated 1,000-file git repository with 10 or 100 files staged, either fully or partially staged, running a no-op task through each tool's pre-commit path |
| **Metric** | wall time per run (hyperfine, 1 warm-up, 10 runs) |
| **Hardware** | 2019 MacBook Pro, Intel Core i9-9880H |
| **Toolchain** | stagelint built with cargo build --release; pre-commit 4.6.2, lint-staged 17.3.0, Lefthook 2.1.10, nano-staged 1.0.2; hyperfine |
| **Measured** | 2026-08-26 |
| **Last commit** | 2026-12-04 |
| **Platforms** | macOS, Linux and Windows (single binary; also distributed through npm and PyPI) |
| **Install** | npm install --save-dev @stagelint/stagelint, pipx install stagelint, cargo install stagelint, Homebrew, or a prebuilt binary |
| **Links** | [repository](https://github.com/abemedia/stagelint) · [documentation](https://stagelint.dev) · [benchmark](https://github.com/abemedia/stagelint/blob/cd2babcd67eabc2cb2872ff2f343efcd93c738c4/README.md) |

## Verdict

The README's table bears out the 5 to 30 times: against pre-commit and lint-staged stagelint takes 15-19 ms where they take 437-486 ms on fully staged files, and 30-76 ms against 525-672 ms with partially staged files, ratios of about 8x to 30x (derived from page data); the smallest gap, 5.6x, is against nano-staged with 100 partially staged files. These are framework overheads measured with a no-op task, and the README says itself that next to a formatter taking two seconds the difference is noise.

**Why tier A:** First-party, but bench/run.sh drives hyperfine over pinned competitor versions (npm lockfile and uv lockfile) on a generated 1,000-file repository, and the README states the machine. OS and run date are not stated beyond the commit that added the table.

## Use it when

- Commits are frequent and the hooks are fast formatters, so the runner's own startup is a noticeable share of commit time
- You stage partial files and want formatter output merged rather than the commit aborted
- A polyglot repository where depending on Node (lint-staged) or Python (pre-commit) for hooks is unwelcome

## Skip it when

- Your hooks take seconds (type checkers, test suites); the README itself calls the difference noise next to a two-second formatter
- You rely on pre-commit's hook repository ecosystem and managed hook environments, which stagelint does not replicate

## How it is fast

A single native binary with no Node or Python interpreter to start, which is most of the 0.4-0.5 s the other runners spend on a no-op commit. Independent globs run in parallel, and partially staged files are handled by stashing unstaged edits and three-way merging rather than by a full stash-and-restore cycle through git.

## What it costs

- Configuration format follows lint-staged, so migrating from pre-commit means rewriting hook definitions

## Problems with the evidence

- No-op task: the table measures runner overhead, not hook work
- One machine (a 2019 Intel MacBook Pro); OS and run date not stated

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> Each cell is `fully staged / partially staged`, measured on a 1,000-file repository with a no-op task, on a 2019 MacBook Pro (Intel Core i9-9880H).
>
> — [github.com/abemedia/stagelint/blob/cd2babcd67eabc2cb2872ff2f343efcd…](https://github.com/abemedia/stagelint/blob/cd2babcd67eabc2cb2872ff2f343efcd93c738c4/README.md)

> | Staged files | stagelint   | Lefthook      | nano-staged   | lint-staged   | pre-commit    |
>
> — [github.com/abemedia/stagelint/blob/cd2babcd67eabc2cb2872ff2f343efcd…](https://github.com/abemedia/stagelint/blob/cd2babcd67eabc2cb2872ff2f343efcd93c738c4/README.md)

> | 10           | 15ms / 30ms | 152ms / 373ms | 224ms / 311ms | 437ms / 530ms | 450ms / 525ms | | 100          | 19ms / 76ms | 163ms / 537ms | 249ms / 425ms | 455ms / 672ms | 486ms / 612ms |
>
> — [github.com/abemedia/stagelint/blob/cd2babcd67eabc2cb2872ff2f343efcd…](https://github.com/abemedia/stagelint/blob/cd2babcd67eabc2cb2872ff2f343efcd93c738c4/README.md)

> On a commit where prettier takes two seconds this is noise; it matters on small commits and fast formatters, which is most of them.
>
> — [github.com/abemedia/stagelint/blob/cd2babcd67eabc2cb2872ff2f343efcd…](https://github.com/abemedia/stagelint/blob/cd2babcd67eabc2cb2872ff2f343efcd93c738c4/README.md)

> it is [5 to 30 times faster](#benchmarks) than pre-commit, lint-staged,   Lefthook and nano-staged.
>
> — [github.com/abemedia/stagelint/blob/cd2babcd67eabc2cb2872ff2f343efcd…](https://github.com/abemedia/stagelint/blob/cd2babcd67eabc2cb2872ff2f343efcd93c738c4/README.md)

> dependencies = ["pre-commit==4.6.2"]
>
> — [github.com/abemedia/stagelint/blob/cd2babcd67eabc2cb2872ff2f343efcd…](https://github.com/abemedia/stagelint/blob/cd2babcd67eabc2cb2872ff2f343efcd93c738c4/bench/pyproject.toml)

> "lefthook": "2.1.10",     "lint-staged": "17.3.0",     "nano-staged": "1.0.2"
>
> — [github.com/abemedia/stagelint/blob/cd2babcd67eabc2cb2872ff2f343efcd…](https://github.com/abemedia/stagelint/blob/cd2babcd67eabc2cb2872ff2f343efcd93c738c4/bench/package.json)

> --warmup 1 --runs "$RUNS"
>
> — [github.com/abemedia/stagelint/blob/cd2babcd67eabc2cb2872ff2f343efcd…](https://github.com/abemedia/stagelint/blob/cd2babcd67eabc2cb2872ff2f343efcd93c738c4/bench/run.sh)

> RUNS=${RUNS:-10} REPO_FILES=1000
>
> — [github.com/abemedia/stagelint/blob/cd2babcd67eabc2cb2872ff2f343efcd…](https://github.com/abemedia/stagelint/blob/cd2babcd67eabc2cb2872ff2f343efcd93c738c4/bench/run.sh)

</details>
