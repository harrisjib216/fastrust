# instant-segment (English word segmentation)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Language detection, tokenization, spelling and hyphenation](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (with Python bindings)` · `Apache-2.0` · 🟢 active

> A Rust port of Python's wordsegment that its authors measured at 95x (by their own figures, 125x) faster on one short string in 2021; the README's ~500x is unpublished.

| | |
|---|---|
| **Beats** | Grant Jenks's pure-Python wordsegment library, which it ports |
| **Claimed result** | README: ~500x faster than the Python implementation on the repository's microbenchmark (no figures published). Engineering post: segmenting "thisisatest" takes 500 µs with Python wordsegment and 4 µs with instant-segment, "95x faster"; the optimization log runs from 1.7x for the first port through 25x to 95x after the triangular-matrix rewrite. 125x from the two timings (derived from page data). |
| **Workload** | Segmenting a short concatenated string ('thisisatest') into English words with unigram and bigram scores |
| **Metric** | latency (µs per segmentation) |
| **Measured** | 2021-08-18 |
| **Last commit** | 2026-10-26 |
| **Platforms** | Any Rust target; Python wheels on PyPI |
| **Install** | cargo add instant-segment (or pip install instant-segment) |
| **Links** | [repository](https://github.com/InstantDomain/instant-segment) · [documentation](https://docs.rs/instant-segment) · [benchmark](https://instantdomains.com/engineering/instant-word-segmentation-with-rust) |

## Verdict

The README's '~500x faster than the Python implementation' has no published figures behind it. The only measurement, the authors' 2021 engineering post, times one short string: 500 µs for wordsegment against 4 µs for instant-segment, which it calls 95x although those two figures give 125x. No hardware, versions or Python harness are published.

**Why tier C:** First-party. The Rust bench is in the repository, but the Python side, the hardware and the versions are not, and the README figure has no data.

## Use it when

- You segment many concatenated strings (domain names, hashtags) into English words
- You already use Python wordsegment and want the same model much faster

## Skip it when

- Non-ASCII or non-English text: it rejects non-ASCII input

## How it is fast

Replaces wordsegment's memoized recursion over candidate splits with a triangular-matrix dynamic program that reuses partial scores, and removes per-call allocation: reusable Search state, smartstring for short words, ahash maps and ASCII-only slicing without UTF-8 checks.

## What it costs

- Needs unigram and bigram tables loaded in memory
- Some unsafe code to skip UTF-8 boundary checks

## Problems with the evidence

- The README's ~500x has no published numbers
- The 2021 post's 95x does not match its own 500 µs vs 4 µs timings (125x)
- One short input; no hardware, Python version or wordsegment version

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-08</summary>

> For the microbenchmark included in this repository, Instant Segment is ~500x faster than the Python implementation.
>
> — [github.com/InstantDomain/instant-segment/blob/2a62715914c02f0effe04…](https://github.com/InstantDomain/instant-segment/blob/2a62715914c02f0effe04a0e447d23673f1289f1/README.md)

> On my machine, the Python wordsegment library is capable of segmenting “thisisatest” once every 500 µs. The latest version of instant-segment can perform the same task in 4 µs, 95x faster while doing the same work.
>
> — [instantdomains.com/engineering/instant-word-segmentation-with-rust](https://instantdomains.com/engineering/instant-word-segmentation-with-rust)

> The initial port was only 1.7x faster than the Python code.
>
> — [instantdomains.com/engineering/instant-word-segmentation-with-rust](https://instantdomains.com/engineering/instant-word-segmentation-with-rust)

> Reuse of intermediate allocations (in the case where you’re doing multiple segmentations in a row) got performance to 25x faster than Python.
>
> — [instantdomains.com/engineering/instant-word-segmentation-with-rust](https://instantdomains.com/engineering/instant-word-segmentation-with-rust)

> And finally, the adoption of the triangular matrix approach got us to 95x.
>
> — [instantdomains.com/engineering/instant-word-segmentation-with-rust](https://instantdomains.com/engineering/instant-word-segmentation-with-rust)

</details>
