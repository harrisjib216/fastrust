# magic-rs (pure-magic crate and wiza CLI; safe Rust libmagic-compatible file type detection)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Files and directories](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (forbid(unsafe_code)); Python bindings pure-magic-rs` · `GPL-3.0 OR BSD-2-Clause` · 🟢 active

> Memory-safe libmagic-compatible file type detection, 1.04x-4.40x faster than libmagic per lookup, though the wiza CLI only overtakes file beyond about 250 files.

| | |
|---|---|
| **Beats** | libmagic (via the magic crate) for the library, and the file command for the CLI |
| **Claimed result** | API, first match vs libmagic: 1.04x-4.40x (many_small_files_with_ext 3.04x file / 3.39x buffer); CLI wiza vs file: 0.58x at 50 files, 1.49x at 1000, 1.71x at 8000 |
| **Workload** | Identify synthetic fixtures (single large file, ISO-signature medium file, directories of small files of 7 types with and without extensions) via file and buffer APIs; CLI over 50-8000 files sampled from a home directory |
| **Metric** | criterion time per operation; hyperfine wall time per corpus |
| **Toolchain** | criterion (cargo bench vs_libmagic); hyperfine --warmup 3 |
| **Last commit** | 2026-11-23 |
| **Platforms** | Any cargo target; Python wheels with embedded database |
| **Install** | cargo add pure-magic magic-db; cargo install wiza; pip install pure-magic-rs |
| **Links** | [repository](https://github.com/qjerome/magic-rs) · [documentation](https://docs.rs/pure-magic) · [benchmark](https://github.com/qjerome/magic-rs/blob/163cb54acffafaa562058f58607ac99cb0a57156/README.md#benchmarks) |

## Verdict

Criterion runs in bench/benches/vs_libmagic.rs put pure-magic's first-match API ahead of libmagic on every case: 1.04x-1.07x on many small files without extensions, 1.22x-2.33x on a medium and a large file through the file API, and up to 4.40x (medium_file, buffer API). The 3.04x and 3.39x many-small-files wins rely on the !:ext extension hint, which the 'no_ext' rows show is worth most of the gap. The 'best' mode, which checks every rule, is slower than first-match (up to 3.4x the first-match time) and lands level with libmagic overall: faster in four of the eight cases, slower in the other four (derived from page data). For the CLI the README publishes a crossover rather than a blanket win: file is faster at 50 and 100 files (0.58x, 0.93x) because wiza deserializes its whole embedded database at startup, and wiza leads from 250 files up to 1.71x at 8000 files. The fixtures deliberately omit ELF, which libmagic parses with dedicated C code.

**Why tier C:** First-party; public criterion and hyperfine scripts with synthetic fixtures and a home-directory corpus, but machine, OS and libmagic/file versions are not stated.

## Use it when

- You identify many untrusted files in-process and want libmagic results without C memory-safety risk
- You want a single self-contained binary or wheel without libmagic.so or magic.mgc

## Skip it when

- You run the CLI on a handful of files: file is faster below about 250 files
- You need libmagic's ELF parsing or the rule features listed under Differences from libmagic

## How it is fast

Evaluates the same magic rules in Rust with a database compiled into the binary and can use the !:ext extension hint to try likely rules first; the CLI pays a one-off deserialization of the embedded database that file avoids by mmapping its .mgc.

## What it costs

- Full database deserialization at startup in the CLI
- Some libmagic behaviour (e.g. ELF header parsing) is out of scope

## Problems with the evidence

- Machine and libmagic version not stated
- Largest wins depend on files having extensions
- best_magic mode is slower than first-match

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> | single_large_file | file | **2.05 ms** | 4.78 ms | pure_magic 2.33x | 2.08 ms (1.0x first) | | medium_file | file | **147.78 µs** | 180.48 µs | pure_magic 1.22x | 186.88 µs (1.3x first) | | many_small_files_with_ext | file | **53.20 ms** | 161.95 ms | pure_magic 3.04x | 175.81 ms (3.3x first) | | many_small_files_no_ext | file | **155.79 ms** | 162.12 ms | pure_magic 1.04x | 188.07 ms (1.2x firs…
>
> — [github.com/qjerome/magic-rs/blob/163cb54acffafaa562058f58607ac99cb0…](https://github.com/qjerome/magic-rs/blob/163cb54acffafaa562058f58607ac99cb0a57156/README.md)

> | medium_file | buffer | **28.21 µs** | 124.24 µs | pure_magic 4.40x | 44.72 µs (1.6x first) | | many_small_files_with_ext | buffer | **42.75 ms** | 144.88 ms | pure_magic 3.39x | 143.78 ms (3.4x first) | | many_small_files_no_ext | buffer | **135.70 ms** | 145.14 ms | pure_magic 1.07x | 155.11 ms (1.1x first) |
>
> — [github.com/qjerome/magic-rs/blob/163cb54acffafaa562058f58607ac99cb0…](https://github.com/qjerome/magic-rs/blob/163cb54acffafaa562058f58607ac99cb0a57156/README.md)

> |     50 |       61.9 ± 4.1 |   **36.1 ± 2.7** |      0.58x |        1.238 |    **0.722** |   file |
>
> — [github.com/qjerome/magic-rs/blob/163cb54acffafaa562058f58607ac99cb0…](https://github.com/qjerome/magic-rs/blob/163cb54acffafaa562058f58607ac99cb0a57156/README.md)

> |   1000 | **267.3 ± 30.7** |      399.3 ± 7.0 |      1.49x |    **0.267** |        0.399 |   wiza |
>
> — [github.com/qjerome/magic-rs/blob/163cb54acffafaa562058f58607ac99cb0…](https://github.com/qjerome/magic-rs/blob/163cb54acffafaa562058f58607ac99cb0a57156/README.md)

> |   8000 | **1842.0 ± 6.0** |    3154.0 ± 35.0 |      1.71x |    **0.230** |        0.394 |   wiza |
>
> — [github.com/qjerome/magic-rs/blob/163cb54acffafaa562058f58607ac99cb0…](https://github.com/qjerome/magic-rs/blob/163cb54acffafaa562058f58607ac99cb0a57156/README.md)

> `wiza` instead deserializes its entire embedded database into owned Rust values up front, so every invocation pays that full cost before it can evaluate a single rule, even when scanning just one file.
>
> — [github.com/qjerome/magic-rs/blob/163cb54acffafaa562058f58607ac99cb0…](https://github.com/qjerome/magic-rs/blob/163cb54acffafaa562058f58607ac99cb0a57156/README.md)

> /// Deliberately no ELF template: `libmagic` parses ELF program/section /// headers via a dedicated C parser (`readelf.c`), not just magic-rule /// matching
>
> — [github.com/qjerome/magic-rs/blob/163cb54acffafaa562058f58607ac99cb0…](https://github.com/qjerome/magic-rs/blob/163cb54acffafaa562058f58607ac99cb0a57156/bench/benches/vs_libmagic.rs)

> find ~ -maxdepth 5 -type f -print0 2>/dev/null | shuf -z > $corpus_dir/corpus.txt
>
> — [github.com/qjerome/magic-rs/blob/163cb54acffafaa562058f58607ac99cb0…](https://github.com/qjerome/magic-rs/blob/163cb54acffafaa562058f58607ac99cb0a57156/bench/scripts/cli-benchmark.sh)

</details>
