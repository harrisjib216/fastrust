# imara-diff (Myers and Histogram line diff)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Diffing](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Line diff library with git's Histogram and a heuristic Myers that diffed 2.8x to 4.7x faster than similar in an independent run; its own 30x claim has no data.

| | |
|---|---|
| **Beats** | similar's line diff (Myers): similar 2.2 in the author's 2022 benchmark, similar 3 in the independent run |
| **Claimed result** | Crate docs: "up to 30 times better than the similar crate" on Linux kernel diffs, with no similar series in the accompanying chart. Independent run: 300-line answer with 15 lines edited, 18 µs vs 85 µs for similar 3 (4.7x); 5,000-line document with 50 lines edited, 0.60 ms vs 1.7 ms (2.8x) (ratios derived from page data) |
| **Workload** | Independent run (llm-diff benches/vs_alternatives.rs): deterministic generated text, 300 lines with every 20th edited and 5,000 lines with every 100th edited; imara-diff interns the lines, runs Histogram and postprocess_lines and counts additions, while similar runs TextDiff::from_lines and builds its op list. Author's benchmark: line diffs of every file changed between two tags of Linux, Rust, VSCode and Helix, binned by (M + N) D. |
| **Metric** | time |
| **Hardware** | Intel Core i7-13700KF (independent run); not stated for the author's charts |
| **OS** | Windows 11 (independent run) |
| **Toolchain** | Release build; rustc version not stated |
| **Measured** | 2026-10 |
| **Last commit** | 2026-06-21 |
| **Platforms** | Any Rust target |
| **Install** | cargo add imara-diff |
| **Links** | [repository](https://github.com/pascalkuthe/imara-diff) · [documentation](https://docs.rs/imara-diff) · [benchmark](https://github.com/Mattbusel/llm-diff/blob/c33edce10a259abe027eb972374c8b0fbebb80c9/README.md) |

## Verdict

The crate docs say it "performs up to 30 times better than the similar crate", but the chart under that sentence, like every chart in the README, plots only imara-diff's own Histogram and Myers runs, so the 30x has no published data behind it. An independent criterion run has imara-diff's Histogram diff 2.8x to 4.7x faster than similar 3 on generated line diffs.

**Why tier B:** Independent benchmark by the llm-diff author with public criterion code and the CPU, OS and release build stated, but no rustc version, and the author calls the numbers rough because other work was running on the machine.

## Use it when

- Line diffs of source files or other large texts, especially when you want git-compatible Histogram output
- Diffing one file against many others: the interned input can be reused

## Skip it when

- Character- or word-level diffs of whole texts: the README says untokenized diffs do not perform well, and similar or dissimilar cover word and character diffs with semantic cleanup
- You want ready-made inline change highlighting and owned text ops: similar's TextDiff API does more of that work for you

## How it is fast

Inputs are interned into 32-bit tokens first, so the algorithms compare integers rather than lines. Myers is the linear-space variant with GNU diff's and git's preprocessing and heuristics: tokens that never occur on the other side are removed before the search, and the search is cut short on pathological inputs. The Histogram algorithm, ported from git, anchors on the rarest common lines and is faster than Myers again.

## What it costs

- Inputs must be interned first, which hashes every line and allocates a token table
- At most 2^31 - 2 tokens per file, because of pointer compression
- Some unsafe code; 0.2 was a breaking API change from 0.1
- MSRV 1.71 in Cargo.toml, though the README still says 1.61

## Problems with the evidence

- The 30x figure in the crate docs has no published data: the SVG under it (plots/linux_comparison.svg) has two series, whose legends read imara-diff-histogram and imara-diff-myers, and no plot in the README includes similar
- The author's benchmark code was moved to benches_old in 2023 and targets the 2022 API and similar 2.2.0; it no longer builds as part of the crate
- In the independent run imara-diff only counts additions while similar builds its list of ops, which favours imara-diff somewhat; the inputs are lightly edited generated text, not the pathological cases the crate is designed for
- Single independent run, described by its author as rough numbers taken with other work on the machine

## Evidence

<details>
<summary>17 quotes from the sources, checked 2026-12-08</summary>

> For example, while comparing multiple different Linux kernel versions, it performs up to 30 times better than the `similar` crate:
>
> — [github.com/pascalkuthe/imara-diff/blob/f02e46a737c43c0d9c65a42e5e08…](https://github.com/pascalkuthe/imara-diff/blob/f02e46a737c43c0d9c65a42e5e08046bd10fd739/src/lib.rs)

> include_str!("../plots/linux_comparison.svg.base64")
>
> — [github.com/pascalkuthe/imara-diff/blob/f02e46a737c43c0d9c65a42e5e08…](https://github.com/pascalkuthe/imara-diff/blob/f02e46a737c43c0d9c65a42e5e08046bd10fd739/src/lib.rs)

> Note that these plots are shown in logarithmic scale due to the large runtime of `similar` for complex diffs.
>
> — [github.com/pascalkuthe/imara-diff/blob/f02e46a737c43c0d9c65a42e5e08…](https://github.com/pascalkuthe/imara-diff/blob/f02e46a737c43c0d9c65a42e5e08046bd10fd739/README.md)

> <img src='plots/linux_comparison.svg' width="700">
>
> — [github.com/pascalkuthe/imara-diff/blob/f02e46a737c43c0d9c65a42e5e08…](https://github.com/pascalkuthe/imara-diff/blob/f02e46a737c43c0d9c65a42e5e08046bd10fd739/README.md)

> The **Histogram algorithm outperforms Myers algorithm** by 10% - 100% across a **wide variety of workloads**.
>
> — [github.com/pascalkuthe/imara-diff/blob/f02e46a737c43c0d9c65a42e5e08…](https://github.com/pascalkuthe/imara-diff/blob/f02e46a737c43c0d9c65a42e5e08046bd10fd739/README.md)

> Even with the optimizations in this crate, performing a large diff without any tokenization (like character diff for a string) does not perform well.
>
> — [github.com/pascalkuthe/imara-diff/blob/f02e46a737c43c0d9c65a42e5e08…](https://github.com/pascalkuthe/imara-diff/blob/f02e46a737c43c0d9c65a42e5e08046bd10fd739/README.md)

> That means that it can only support files with at most `2^31 - 2` tokens.
>
> — [github.com/pascalkuthe/imara-diff/blob/f02e46a737c43c0d9c65a42e5e08…](https://github.com/pascalkuthe/imara-diff/blob/f02e46a737c43c0d9c65a42e5e08046bd10fd739/README.md)

> The current **MSRV is 1.61**.
>
> — [github.com/pascalkuthe/imara-diff/blob/f02e46a737c43c0d9c65a42e5e08…](https://github.com/pascalkuthe/imara-diff/blob/f02e46a737c43c0d9c65a42e5e08046bd10fd739/README.md)

> let diff = similar::utils::diff_lines(similar::Algorithm::Myers, file1, file2);
>
> — [github.com/pascalkuthe/imara-diff/blob/f02e46a737c43c0d9c65a42e5e08…](https://github.com/pascalkuthe/imara-diff/blob/f02e46a737c43c0d9c65a42e5e08046bd10fd739/benches_old/git_repo.rs)

> /// Preprocesses token sequences by removing tokens that don't appear in the other sequence.
>
> — [github.com/pascalkuthe/imara-diff/blob/f02e46a737c43c0d9c65a42e5e08…](https://github.com/pascalkuthe/imara-diff/blob/f02e46a737c43c0d9c65a42e5e08046bd10fd739/src/myers/preprocess.rs)

> rust-version = "1.71"
>
> — [github.com/pascalkuthe/imara-diff/blob/f02e46a737c43c0d9c65a42e5e08…](https://github.com/pascalkuthe/imara-diff/blob/f02e46a737c43c0d9c65a42e5e08046bd10fd739/Cargo.toml)

> `benches/vs_alternatives.rs`, same generated inputs for every crate. Intel i7-13700KF, Windows 11, release build, other work on the machine (rough numbers):
>
> — [github.com/Mattbusel/llm-diff/blob/c33edce10a259abe027eb972374c8b0f…](https://github.com/Mattbusel/llm-diff/blob/c33edce10a259abe027eb972374c8b0fbebb80c9/README.md)

> | Line diff | 300-line answer, 15 lines edited | 5,000-line document, 50 lines edited |
>
> — [github.com/Mattbusel/llm-diff/blob/c33edce10a259abe027eb972374c8b0f…](https://github.com/Mattbusel/llm-diff/blob/c33edce10a259abe027eb972374c8b0fbebb80c9/README.md)

> | similar 3 `from_lines` (ops only) | 85 µs | 1.7 ms |
>
> — [github.com/Mattbusel/llm-diff/blob/c33edce10a259abe027eb972374c8b0f…](https://github.com/Mattbusel/llm-diff/blob/c33edce10a259abe027eb972374c8b0fbebb80c9/README.md)

> | imara-diff 0.2 Histogram (counts only) | 18 µs | 0.60 ms |
>
> — [github.com/Mattbusel/llm-diff/blob/c33edce10a259abe027eb972374c8b0f…](https://github.com/Mattbusel/llm-diff/blob/c33edce10a259abe027eb972374c8b0fbebb80c9/README.md)

> let mut d = imara_diff::Diff::compute(imara_diff::Algorithm::Histogram, &input);
>
> — [github.com/Mattbusel/llm-diff/blob/c33edce10a259abe027eb972374c8b0f…](https://github.com/Mattbusel/llm-diff/blob/c33edce10a259abe027eb972374c8b0fbebb80c9/benches/vs_alternatives.rs)

> similar::TextDiff::from_lines(o.as_str(), n.as_str()) .ops() .len(),
>
> — [github.com/Mattbusel/llm-diff/blob/c33edce10a259abe027eb972374c8b0f…](https://github.com/Mattbusel/llm-diff/blob/c33edce10a259abe027eb972374c8b0fbebb80c9/benches/vs_alternatives.rs)

</details>
