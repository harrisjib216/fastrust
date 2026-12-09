# nauti (parallel Rust profanity filter for Node.js, against bad-words-plus)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Language detection, tokenization, spelling and hyphenation](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

> A 2020 Neon profanity filter whose 407x over bad-words-plus is one parallel-vs-serial leaderboard anecdote with no code.

| | |
|---|---|
| **Beats** | bad-words-plus, a JavaScript profanity filter that tests one regular expression per listed word |
| **Claimed result** | About fifteen thousand leaderboard names: bad-words-plus 25.295s vs nauti 62.113ms on a 16-thread CPU; README: 'four-hundred-and-seven times faster' |
| **Workload** | Censoring the nicknames of a roughly 15,000-entry game leaderboard |
| **Metric** | wall-clock time |
| **Hardware** | Unnamed 16-thread CPU |
| **Toolchain** | Neon 0.4, rayon 1.5, censor crate (author's fork); Node.js version not stated |
| **Measured** | 2020-11-21 |
| **Last commit** | 2021-01-21 |
| **Platforms** | Node.js addon (Neon 0.4) with node-pre-gyp binaries for Node ABIs of 2020, falling back to a source build |
| **Install** | npm install nauti |
| **Links** | [repository](https://github.com/adamsoutar/nauti) · [documentation](https://www.npmjs.com/package/nauti) · [benchmark](https://github.com/adamsoutar/nauti/blob/50bd31c738bd879b32db461d93f98041ba2c1582/README.md) |

## Verdict

The 407x (25.295 s against 62.113 ms) is one anecdotal timing of a game leaderboard of about 15,000 names on an unnamed 16-thread CPU, with no benchmark code, data or Node.js version. It compares rayon across all cores plus the censor crate's own word list with a single-threaded filter running a different list, so neither the work nor the output is the same; the gap mostly reflects bad-words-plus's per-word regex loop.

**Why tier D:** A single first-party anecdote in the README with no code, data, or machine details beyond the thread count.

## Use it when

- You must censor large batches of short strings in Node and accept the censor crate's fixed word list

## Skip it when

- You need a configurable or maintained filter: the word list is hard-coded in the binding
- Your Node.js version is newer than the 2020 prebuilt binaries

## How it is fast

The strings are serialised to JSON, parsed in Rust and censored in parallel with rayon using the censor crate's matcher, then copied back into a JavaScript array. bad-words-plus instead runs a separate regular expression for every word on its list against every string on one thread.

## What it costs

- Inputs are round-tripped through JSON strings to cross into Rust

## Problems with the evidence

- One run on one private dataset with no published code
- Different word lists, so outputs differ from bad-words-plus
- Parallel across 16 threads against a single-threaded baseline

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> Most npm package profanity filters use JS regexes to clean serially, **nauti uses native Rust code & parallelism** across all cores to achieve awesome performance.
>
> — [github.com/adamsoutar/nauti/blob/50bd31c738bd879b32db461d93f98041ba…](https://github.com/adamsoutar/nauti/blob/50bd31c738bd879b32db461d93f98041ba2c1582/README.md)

> Once the leaderboard grew to around fifteen-thousand records, `bad-words-plus` - which I was using - began to take an unreasonable amount of time to filter players' usernames.
>
> — [github.com/adamsoutar/nauti/blob/50bd31c738bd879b32db461d93f98041ba…](https://github.com/adamsoutar/nauti/blob/50bd31c738bd879b32db461d93f98041ba2c1582/README.md)

> nauti filters that same board four-hundred-and-seven times faster on a 16 thread CPU  ``` bad-words-plus: 25.295s nauti: 62.113ms ```
>
> — [github.com/adamsoutar/nauti/blob/50bd31c738bd879b32db461d93f98041ba…](https://github.com/adamsoutar/nauti/blob/50bd31c738bd879b32db461d93f98041ba2c1582/README.md)

> let censor = Censor::Standard + Censor::Sex - "ass";
>
> — [github.com/adamsoutar/nauti/blob/50bd31c738bd879b32db461d93f98041ba…](https://github.com/adamsoutar/nauti/blob/50bd31c738bd879b32db461d93f98041ba2c1582/native/src/lib.rs)

</details>
