# formatjson (JSON validator and formatter)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [JSON](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Small Rust JSON formatter/validator CLI: 400 ms vs 15.3 s for prettier on a 25MB file (~38x).

| | |
|---|---|
| **Beats** | Prettier (JavaScript, run via npx), the common JSON/JS code formatter |
| **Claimed result** | 25MB JSON file: 400.1 ms (hyperfine, 10 runs) vs npx prettier --check 15.279 s (README: about 38 times faster) |
| **Workload** | Validating and pretty-printing the 25MB json-iterator large-file.json test file |
| **Metric** | wall time |
| **Hardware** | Apple M1 MacBook Air |
| **Last commit** | 2026-06-30 |
| **Platforms** | Any Rust target |
| **Install** | cargo install formatjson |
| **Links** | [repository](https://github.com/tusharsadhwani/formatjson) · [documentation](https://docs.rs/formatjson) · [benchmark](https://github.com/tusharsadhwani/formatjson/blob/a7d4ce6d6268771e7cfedf028a635ee04ed6bc76/README.md) |

## Verdict

On a 25MB JSON file formatjson averaged 400.1 ms over 10 hyperfine runs against 15.279 s for prettier --check, about 38x. The baseline is a single `time` run through npx, so Node start-up and npx resolution are included and the spread is unknown, but at 15 s that overhead cannot account for the gap.

**Why tier C:** First-party; commands, input file and machine (M1 MacBook Air) given, but prettier measured once and no versions stated.

## Use it when

- Formatting or validating large JSON files from the command line or a pre-commit hook

## Skip it when

- You need Prettier-compatible output across many languages

## How it is fast

A hand-written single-pass tokenizer, validator and token-level formatter (about 700 lines, no serde) compiled to native code, versus Prettier building a full AST in Node.js.

## What it costs

- JSON only; output style not configurable like Prettier

## Problems with the evidence

- Prettier measured once, via npx, in --check mode
- Single file, single machine

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> Running it on [this 25MB JSON file][1] gave the following results:
>
> — [github.com/tusharsadhwani/formatjson/blob/a7d4ce6d6268771e7cfedf028…](https://github.com/tusharsadhwani/formatjson/blob/a7d4ce6d6268771e7cfedf028a635ee04ed6bc76/README.md)

> Time (mean ± σ): 400.1 ms ± 9.3 ms [User: 359.4 ms, System: 31.9 ms]  Range (min … max): 390.1 ms … 419.6 ms 10 runs
>
> — [github.com/tusharsadhwani/formatjson/blob/a7d4ce6d6268771e7cfedf028…](https://github.com/tusharsadhwani/formatjson/blob/a7d4ce6d6268771e7cfedf028a635ee04ed6bc76/README.md)

> Averaging 400 milliseconds on my M1 MacBook Air, which is about 38 times faster than prettier, which took 15.27 seconds:
>
> — [github.com/tusharsadhwani/formatjson/blob/a7d4ce6d6268771e7cfedf028…](https://github.com/tusharsadhwani/formatjson/blob/a7d4ce6d6268771e7cfedf028a635ee04ed6bc76/README.md)

> npx prettier --check large.json 26.14s user 11.57s system 246% cpu 15.279 total
>
> — [github.com/tusharsadhwani/formatjson/blob/a7d4ce6d6268771e7cfedf028…](https://github.com/tusharsadhwani/formatjson/blob/a7d4ce6d6268771e7cfedf028a635ee04ed6bc76/README.md)

</details>
