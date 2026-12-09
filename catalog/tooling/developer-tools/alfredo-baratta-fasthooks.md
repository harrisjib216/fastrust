# fasthooks (Git hooks manager, against Husky)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier D** (directional only) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · 🟢 active

> Rust Git hooks manager with parallel tasks; its 27x-faster-than-Husky claim times `npx husky --version`, not Husky's hook runner.

| | |
|---|---|
| **Beats** | Husky (Node.js Git hooks manager), measured as `npx husky --version` |
| **Claimed result** | Startup 12ms vs Husky (via npx) 1400ms (117x); hook overhead 52ms vs 1400ms (27x) |
| **Workload** | Hook startup on a JavaScript/TypeScript project with ESLint, Prettier and TypeScript |
| **Metric** | wall time |
| **Last commit** | 2025-12-05 |
| **Platforms** | Linux, macOS, Windows |
| **Install** | cargo install fasthooks |
| **Links** | [repository](https://github.com/alfredo-baratta/fasthooks) · [documentation](https://docs.rs/fasthooks) · [benchmark](https://github.com/alfredo-baratta/fasthooks/blob/6478674ddb014451a2058bc6b96772826acaf908/README.md) |

## Verdict

The 27x and 117x figures divide fasthooks' time by 1,400 ms for Husky, and the project's own benchmark command gets Husky's time by running `npx husky --version`, which measures npx resolving a package. Committing with Husky does not do that: Git runs Husky's POSIX shell wrapper through core.hooksPath, which execs the hook script, and Husky documents it as running in about 1 ms. No commit-time comparison with Husky (or Husky plus lint-staged) is published.

**Why tier D:** First-party figures with no hardware, versions or repetition stated; the only harness is the tool's own benchmark subcommand, which times the wrong Husky command.

## Skip it when

- Choosing on speed alone: Husky's own hook wrapper is a shell script, so per-commit overhead is dominated by the linters both tools run

## How it is fast

A native binary runs configured hook tasks, in parallel where allowed; the claimed gain is avoiding Node.js startup, which Husky's shell-script hooks already avoid.

## What it costs

- A separate binary and YAML config instead of npm-installed hooks

## Problems with the evidence

- The Husky baseline is `npx husky --version`, not a hook run
- No hardware, versions or run counts

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> | **Startup time** | 12ms | 1400ms | **117x** | | **Hook overhead** | 52ms | 1400ms | **27x** |
>
> — [github.com/alfredo-baratta/fasthooks/blob/6478674ddb014451a2058bc6b…](https://github.com/alfredo-baratta/fasthooks/blob/6478674ddb014451a2058bc6b96772826acaf908/README.md)

> Drop-in replacement for Husky with 27x faster startup.
>
> — [github.com/alfredo-baratta/fasthooks/blob/6478674ddb014451a2058bc6b…](https://github.com/alfredo-baratta/fasthooks/blob/6478674ddb014451a2058bc6b96772826acaf908/README.md)

> let husky_startup = benchmark_startup("npx", &["husky", "--version"]);
>
> — [github.com/alfredo-baratta/fasthooks/blob/6478674ddb014451a2058bc6b…](https://github.com/alfredo-baratta/fasthooks/blob/6478674ddb014451a2058bc6b96772826acaf908/src/commands/benchmark.rs)

> #!/usr/bin/env sh
>
> — [github.com/typicode/husky/blob/3f0023dc10d7003d70f2e31aa56300eab80e…](https://github.com/typicode/husky/blob/3f0023dc10d7003d70f2e31aa56300eab80e76d6/husky)

> export PATH="node_modules/.bin:$PATH" sh -e "$s" "$@"
>
> — [github.com/typicode/husky/blob/3f0023dc10d7003d70f2e31aa56300eab80e…](https://github.com/typicode/husky/blob/3f0023dc10d7003d70f2e31aa56300eab80e76d6/husky)

> - Fastest due to being lightweight (runs in `~1ms`) - Uses new Git feature (`core.hooksPath`)
>
> — [github.com/typicode/husky/blob/3f0023dc10d7003d70f2e31aa56300eab80e…](https://github.com/typicode/husky/blob/3f0023dc10d7003d70f2e31aa56300eab80e76d6/docs/index.md)

</details>
