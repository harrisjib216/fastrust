# Harper (English grammar checker)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Language detection, tokenization, spelling and hyphenation](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Offline English grammar checker in Rust; its own table claims 10 ms per suggestion against LanguageTool's 650 ms, with no stated method or workload.

| | |
|---|---|
| **Beats** | LanguageTool (Java, typically through ltex-ls in editors) and Grammarly's cloud service |
| **Claimed result** | Suggestion Time: Harper 10ms, LanguageTool 650ms, Grammarly 4000ms. README: Harper takes milliseconds to lint a document and less than 1/50th of LanguageTool's memory footprint; for most documents it can serve up suggestions in under 10 ms |
| **Workload** | Not stated: time to produce suggestions for a document |
| **Metric** | latency (suggestion time) |
| **Measured** | 2024-09-26 |
| **Last commit** | 2026-12-07 |
| **Platforms** | harper-ls language server and CLI for Linux, macOS and Windows; WebAssembly builds for browser extensions, Obsidian and WordPress |
| **Install** | cargo install harper-ls --locked (or brew install harper, or an editor or browser extension) |
| **Links** | [repository](https://github.com/Automattic/harper) · [documentation](https://writewithharper.com/docs/integrations/language-server) · [benchmark](https://github.com/Automattic/harper/blob/0ce9f1703526bdea7550d8557aa2b5ec7a55ca85/COMPARISON.md) |

## Verdict

Harper's comparison table lists a suggestion time of 10ms against 650ms for LanguageTool and 4000ms for Grammarly, and its README says it takes milliseconds to lint a document. No document, hardware, versions or method are given for any of the three figures, which date from September 2024, and Harper checks a smaller, English-only rule set without LanguageTool's n-gram and model-based checks, so this is a directional claim rather than a measured comparison.

**Why tier D:** First-party table with single round numbers and no stated workload, machine or method; no independent measurement found.

## Use it when

- Grammar and spelling checks in an editor or language server where LanguageTool's latency or memory use gets in the way
- Writing that must stay on the machine, such as private documents or offline work

## Skip it when

- Languages other than English, which Harper does not support
- You want LanguageTool's broader rule coverage or its n-gram and model-based checks

## How it is fast

Harper runs in-process as native code or WebAssembly with a compact curated dictionary and hand-written rules over a tokenised document, so there is no JVM start-up, server round trip or multi-gigabyte n-gram model to consult. LanguageTool runs on the JVM with a far larger rule set and optional n-gram data, and Grammarly adds a network round trip.

## What it costs

- English only
- A smaller, curated rule set than LanguageTool's

## Problems with the evidence

- The 10ms, 650ms and 4000ms figures have no published method, document, hardware or versions, and have not been updated since September 2024
- Harper and LanguageTool do different amounts of checking, so latency is not like for like
- The memory claim (under 1/50th of LanguageTool's) is likewise unmeasured in public

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-08</summary>

> |              | Suggestion Time | License                  |
>
> — [github.com/Automattic/harper/blob/0ce9f1703526bdea7550d8557aa2b5ec7…](https://github.com/Automattic/harper/blob/0ce9f1703526bdea7550d8557aa2b5ec7a55ca85/COMPARISON.md)

> | Harper       | 10ms            | Apache-2.0               |
>
> — [github.com/Automattic/harper/blob/0ce9f1703526bdea7550d8557aa2b5ec7…](https://github.com/Automattic/harper/blob/0ce9f1703526bdea7550d8557aa2b5ec7a55ca85/COMPARISON.md)

> | LanguageTool | 650ms           | LGPL-2.1                 |
>
> — [github.com/Automattic/harper/blob/0ce9f1703526bdea7550d8557aa2b5ec7…](https://github.com/Automattic/harper/blob/0ce9f1703526bdea7550d8557aa2b5ec7a55ca85/COMPARISON.md)

> | Grammarly    | 4000ms          | Proprietary              |
>
> — [github.com/Automattic/harper/blob/0ce9f1703526bdea7550d8557aa2b5ec7…](https://github.com/Automattic/harper/blob/0ce9f1703526bdea7550d8557aa2b5ec7a55ca85/COMPARISON.md)

> Not only does it take milliseconds to lint a document, take less than 1/50th of LanguageTool's memory footprint,
>
> — [github.com/Automattic/harper/blob/0ce9f1703526bdea7550d8557aa2b5ec7…](https://github.com/Automattic/harper/blob/0ce9f1703526bdea7550d8557aa2b5ec7a55ca85/README.md)

> Besides the memory requirements, I found LanguageTool too slow: it would take several seconds to lint even a moderate-size document.
>
> — [github.com/Automattic/harper/blob/0ce9f1703526bdea7550d8557aa2b5ec7…](https://github.com/Automattic/harper/blob/0ce9f1703526bdea7550d8557aa2b5ec7a55ca85/README.md)

> For most documents, Harper can serve up suggestions in under 10 ms, faster that Grammarly.
>
> — [github.com/Automattic/harper/blob/0ce9f1703526bdea7550d8557aa2b5ec7…](https://github.com/Automattic/harper/blob/0ce9f1703526bdea7550d8557aa2b5ec7a55ca85/demo.md)

> Harper currently only supports English
>
> — [github.com/Automattic/harper/blob/0ce9f1703526bdea7550d8557aa2b5ec7…](https://github.com/Automattic/harper/blob/0ce9f1703526bdea7550d8557aa2b5ec7a55ca85/README.md)

</details>
