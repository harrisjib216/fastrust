# rjq (CLI JSON filter with a field/operator/value query language)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [JSON querying (jq filters and JSONPath)](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> Hobby JSON filter with its own condition syntax; its 'nearly 2x faster than jq' rests on a chart image, and it does not run jq programs.

| | |
|---|---|
| **Beats** | jq (version not stated) |
| **Claimed result** | Nearly 2x faster than jq on a Linux machine with 4GB RAM and an Intel i3 6th Gen processor |
| **Workload** | Filtering a JSON array of objects by a condition and selecting fields (details of the timed query and file not published). |
| **Metric** | time |
| **Hardware** | Intel i3 6th gen, 4 GB RAM |
| **OS** | Linux |
| **Measured** | 2024-10 |
| **Last commit** | 2024-10-19 |
| **Platforms** | Linux and Windows (prebuilt binaries) |
| **Install** | Download a release binary from GitHub (the rjq crate on crates.io is an unrelated Redis job queue) |
| **Links** | [repository](https://github.com/mainak55512/rjq) · [documentation](https://mainak55512.github.io/rjq/) · [benchmark](https://dev.to/mainak55512/introducing-rjq-a-fast-and-lightweight-cli-json-filtering-tool-2ifo) |

## Verdict

The launch post says rjq runs 'nearly 2x faster than jq' on a 4 GB Intel i3 6th-gen Linux machine, but the only data is a chart image with no published commands, input, or jq version, and rjq does not run jq programs: it filters arrays of objects with conditions like salary < 15000 && verified = false and projects fields, a much smaller job than a general jq filter. The project has had no commits since October 2024.

**Why tier D:** First-party, a single sentence plus a chart image; no benchmark code, inputs or tool versions.

## Use it when

- Quick row-style filtering of a JSON array of records from the command line, where jq's language feels like overkill

## Skip it when

- You need jq's language (paths, reductions, transformations) or compatibility with existing jq scripts
- You want a maintained tool: there have been no commits since October 2024

## How it is fast

Parses the input with serde_json and evaluates a flat field-operator-value condition per array element, instead of compiling and running a general jq program.

## What it costs

- A much smaller query language than jq

## Problems with the evidence

- Speed figure only in a chart image; jq version, input and query are not given
- Not a jq implementation, so the comparison is between different query languages
- cargo install rjq installs a different crate (a Redis job queue)

## Evidence

<details>
<summary>3 quotes from the sources, checked 2026-12-09</summary>

> rjq has been optimized for speed, running nearly 2x faster than jq when tested on a Linux machine with 4GB RAM and an Intel i3 6th Gen processor.
>
> — [dev.to/mainak55512/introducing-rjq-a-fast-and-lightweight-cli-json-…](https://dev.to/mainak55512/introducing-rjq-a-fast-and-lightweight-cli-json-filtering-tool-2ifo)

> rjq has a simple query structure, it follows [field_name] [operator] [Value] pattern.
>
> — [mainak55512.github.io/rjq/](https://mainak55512.github.io/rjq/)

> rjq --load="data.json" --query="salary < 15000 && score < 2.0 && verified = false" --params="name, address.town, pets"
>
> — [github.com/mainak55512/rjq/blob/0f3aa2f78a60aab3ac54592011982a2032b…](https://github.com/mainak55512/rjq/blob/0f3aa2f78a60aab3ac54592011982a2032b1ad2a/README.md)

</details>
