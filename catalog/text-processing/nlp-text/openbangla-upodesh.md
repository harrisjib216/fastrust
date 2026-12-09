# upodesh (Bangla word suggestions, against OpenBangla's regex search)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Language detection, tokenization, spelling and hyphenation](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> FST-based Bangla word suggester, 21-58x faster than the regex search OpenBangla Keyboard used before.

| | |
|---|---|
| **Beats** | OpenBangla Keyboard's regex-based dictionary search (okkhor's RegexSuggestion with the regex crate over the same dictionary) |
| **Claimed result** | M1 MacBook Air: 'a' ~3.341 µs vs ~194.34 µs (~58x), 'arO' ~11.840 µs vs ~246.53 µs (~20.8x), 'bistari' ~9.734 µs vs ~353.74 µs (~36.3x) |
| **Workload** | Generating Bangla word suggestions for three Avro-phonetic inputs against the bundled dictionary |
| **Metric** | time per query (Criterion) |
| **Hardware** | Apple MacBook Air M1 |
| **OS** | macOS |
| **Last commit** | 2026-01-30 |
| **Platforms** | Any Rust target |
| **Install** | cargo add upodesh |
| **Links** | [repository](https://github.com/OpenBangla/upodesh) · [documentation](https://docs.rs/upodesh) · [benchmark](https://github.com/OpenBangla/upodesh/blob/fc61225ebd64fc142305e7c4b31d9e4e2b9ec5e4/README.md) |

## Verdict

On an M1 MacBook Air, suggestions for three phonetic inputs took 3.3-11.8 µs with upodesh's FST search against 194-354 µs for the regex approach it replaces, 21-58x. Both paths run in the same Criterion file over the same dictionary.

**Why tier C:** First-party; the Criterion harness reproduces the old regex path with the same dictionary and the machine is named, but only three inputs are reported and no rustc version is given.

## Use it when

- Phonetic or fuzzy prefix suggestions over a large static word list

## Skip it when

- The dictionary changes frequently (FSTs are rebuilt, not updated)

## How it is fast

Instead of compiling the phonetic input into a large alternation regex and scanning the dictionary, it walks a finite-state transducer of the dictionary (BurntSushi's fst crate), expanding only the transliteration branches that exist as prefixes.

## What it costs

- Static dictionary built ahead of time

## Problems with the evidence

- Three inputs, one machine

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> `upodesh` is significantly faster than the previously used heavily optimized regex-based search approach in OpenBangla Keyboard.
>
> — [github.com/OpenBangla/upodesh/blob/fc61225ebd64fc142305e7c4b31d9e4e…](https://github.com/OpenBangla/upodesh/blob/fc61225ebd64fc142305e7c4b31d9e4e2b9ec5e4/README.md)

> This benchmark was performed on a Apple MacBook Air M1:
>
> — [github.com/OpenBangla/upodesh/blob/fc61225ebd64fc142305e7c4b31d9e4e…](https://github.com/OpenBangla/upodesh/blob/fc61225ebd64fc142305e7c4b31d9e4e2b9ec5e4/README.md)

> | `a`       | ~3.341 µs      | ~194.34 µs    | **\~58× faster**  | | `arO`     | ~11.840 µs      | ~246.53 µs    | **\~20.8× faster**  | | `bistari` | ~9.734 µs      | ~353.74 µs    | **\~36.3× faster** |
>
> — [github.com/OpenBangla/upodesh/blob/fc61225ebd64fc142305e7c4b31d9e4e…](https://github.com/OpenBangla/upodesh/blob/fc61225ebd64fc142305e7c4b31d9e4e2b9ec5e4/README.md)

> use okkhor::regex_suggestion::RegexSuggestion; use regex::Regex;
>
> — [github.com/OpenBangla/upodesh/blob/fc61225ebd64fc142305e7c4b31d9e4e…](https://github.com/OpenBangla/upodesh/blob/fc61225ebd64fc142305e7c4b31d9e4e2b9ec5e4/benches/suggestions.rs)

</details>
