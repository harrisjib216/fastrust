# javafmt (Java formatter, against google-java-format)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Rust port of google-java-format 2.0.0 with byte-identical output that skips JVM start-up: 49.8x faster on one file, 4.4x on all of guava in one run.

| | |
|---|---|
| **Beats** | google-java-format 2.0.0 on the JVM, run from the command line as editors, pre-commit hooks and CI do |
| **Claimed result** | hyperfine means on a 4-core ubuntu-latest runner, google-java-format 2.0.0 vs javafmt, --dry-run on guava: 1 file (957 lines) 860 ms vs 17.3 ms (49.8x); 216 files 5.19 s vs 0.447 s (11.6x); 3258 files 23.4 s vs 5.36 s (4.4x). Peak memory 160 MiB vs 7 MiB, 1148 vs 81 MiB, 1940 vs 218 MiB |
| **Workload** | Formatting guava (already gjf-formatted) with --dry-run: one 957-line file, the 216-file collect package, and all 3,258 files in one invocation |
| **Metric** | wall time (hyperfine mean of 20, 10 and 5 runs), peak RSS |
| **Hardware** | GitHub-hosted ubuntu-latest runner, 4 cores |
| **OS** | Linux |
| **Toolchain** | Release profile with LTO and codegen-units = 1; both tools from the repository's Nix flake |
| **Measured** | 2026-11 |
| **Last commit** | 2026-11-28 |
| **Platforms** | Single static binary for Linux, macOS and Windows |
| **Install** | cargo install javafmt |
| **Links** | [repository](https://github.com/balx/javafmt) · [documentation](https://docs.rs/javafmt) · [benchmark](https://github.com/balx/javafmt/blob/eefb2a47014df86b21358a0d30ea282491ff2848/README.md) |

## Verdict

With output checked identical on all 3,258 guava files, javafmt formatted one file 49.8x faster, 216 files 11.6x faster and all of guava 4.4x faster than google-java-format, each tool starting fresh. The headline 50x is JVM start-up on a single file; the README states that the gap narrows to 4.4x on large batches.

**Why tier A:** First-party, but the comparison is scripted (scripts/bench.sh in a Nix flake that pins both tools) and runs as a GitHub Actions workflow with output parity checked first; hardware is a 4-core GitHub-hosted runner.

## Use it when

- Format-on-save and pre-commit hooks that format a few files per invocation
- CI jobs that check formatting and pay JVM start-up per module

## Skip it when

- You run google-java-format through a long-lived Gradle or IDE process, where the JVM is already warm
- You depend on a newer google-java-format release than the port tracks (2.0.0)

## How it is fast

Most of google-java-format's cost per invocation is starting the JVM, loading classes and running cold bytecode; javafmt is a native binary that starts in milliseconds and runs the same formatting algorithm ahead-of-time compiled. On big batches the JVM amortizes start-up and JIT-compiles, so the remaining 4.4x is the compiled code and lower memory traffic.

## What it costs

- Must be kept in step with upstream google-java-format releases to stay byte-identical
- UTF-8 input only, no editor plugins or Java API, and gjf's post-reflow re-parse safety check is not ported

## Problems with the evidence

- Version 0.1.0 by a single author, published in November 2026
- Shared GitHub runners are noisy; the CPU model is not in the README
- google-java-format's GraalVM native image is not compared

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> **Byte-identical to google-java-format, no JVM, 50x faster on a single file.**
>
> — [github.com/balx/javafmt/blob/eefb2a47014df86b21358a0d30ea282491ff28…](https://github.com/balx/javafmt/blob/eefb2a47014df86b21358a0d30ea282491ff2848/README.md)

> Measured on a GitHub-hosted runner (`ubuntu-latest`, 4 cores, Linux) by the [Benchmark workflow](https://github.com/balx/javafmt/actions/runs/46154732599), against google-java-format 2.0.0 from the repo's Nix flake. Both tools run with `--dry-run` on [guava](https://github.com/google/guava) (already gjf-formatted), so each run reads, formats and compares every file. Before timing, the workflow che…
>
> — [github.com/balx/javafmt/blob/eefb2a47014df86b21358a0d30ea282491ff28…](https://github.com/balx/javafmt/blob/eefb2a47014df86b21358a0d30ea282491ff2848/README.md)

> | Workload | google-java-format | javafmt | Speedup | Peak memory (gjf / javafmt) | | --- | ---: | ---: | ---: | ---: | | 1 file (`ImmutableList.java`, 957 lines) | 860 ms ± 15 | 17.3 ms ± 0.2 | 49.8x | 160 MiB / 7 MiB | | 216 files (`com.google.common.collect`) | 5.19 s ± 0.20 | 0.447 s ± 0.002 | 11.6x | 1148 MiB / 81 MiB | | 3258 files (all of guava, one invocation) | 23.4 s ± 0.5 | 5.36 s ± 0.0…
>
> — [github.com/balx/javafmt/blob/eefb2a47014df86b21358a0d30ea282491ff28…](https://github.com/balx/javafmt/blob/eefb2a47014df86b21358a0d30ea282491ff2848/README.md)

> Where gjf comes closer: on a large batch the JVM's startup cost is amortized and its JIT warms up, so on all of guava in one invocation javafmt is only 4.4x faster. Both tools format files in parallel.
>
> — [github.com/balx/javafmt/blob/eefb2a47014df86b21358a0d30ea282491ff28…](https://github.com/balx/javafmt/blob/eefb2a47014df86b21358a0d30ea282491ff2848/README.md)

> | [spring-framework](https://github.com/spring-projects/spring-framework) | 9,296 | 9,296 (100%) |
>
> — [github.com/balx/javafmt/blob/eefb2a47014df86b21358a0d30ea282491ff28…](https://github.com/balx/javafmt/blob/eefb2a47014df86b21358a0d30ea282491ff2848/README.md)

> lto = true codegen-units = 1
>
> — [github.com/balx/javafmt/blob/eefb2a47014df86b21358a0d30ea282491ff28…](https://github.com/balx/javafmt/blob/eefb2a47014df86b21358a0d30ea282491ff2848/Cargo.toml)

</details>
