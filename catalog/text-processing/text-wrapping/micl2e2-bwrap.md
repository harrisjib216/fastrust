# bwrap (allocation-free greedy text wrapping)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Text wrapping](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR GPL-3.0-or-later` · 🟡 stale

> A no_std greedy text wrapper whose README chart beats textwrap by a wide margin on multi-megabyte single paragraphs, against textwrap's slower optimal-fit default.

| | |
|---|---|
| **Beats** | textwrap 0.16.0 with default features, calling textwrap::wrap(text, 80), which uses the optimal-fit algorithm by default |
| **Claimed result** | README chart only: wrapping samples from 512KB to 5MB at width 80 on an i5-3337u/8G machine, textwrap's wall time grows superlinearly to tens of seconds at the largest sample while bwrap's stays a small fraction of a second; bwrap is also shown ahead of go-wordwrap, a Java wordwrap and textflowcpp. The bench repository's top-level chart, from a different run, shows the curves converging instead |
| **Workload** | bench-wrap-libs generates 10 files of random characters from 'abcde' and space, 512 KB to 5 MB each, with no newlines; each library's small program reads stdin, wraps at width 80 and prints, and bash's `time` measures `cat sample \| program` once per file. |
| **Metric** | time (process wall time); peak memory in a second chart |
| **Hardware** | Intel Core i5-3337U, 8 GB |
| **OS** | Linux |
| **Toolchain** | cargo build --release, bwrap 1.1.1 with use_std vs textwrap 0.16.0; rustc version not stated |
| **Measured** | 2023-08 |
| **Last commit** | 2024-02-17 |
| **Platforms** | Any, including no_std (heap allocation only with the use_std feature) |
| **Install** | cargo add bwrap (add the use_std feature for String-returning helpers) |
| **Links** | [repository](https://github.com/micl2e2/bwrap) · [documentation](https://docs.rs/bwrap) · [benchmark](https://github.com/micl2e2/bwrap/blob/13e37d908095407a974c90a96efab1c7f3873736/README.md) |

## Verdict

The README's chart shows textwrap's time climbing steeply with input size while bwrap stays near zero, but the comparison is of different algorithms on an unusual input: textwrap's default is optimal-fit (it minimizes raggedness), bwrap fills lines greedily, and each sample is a single paragraph of random a-e 'words' up to 5MB long with no line breaks. Each size was timed once, as whole-process wall time under bash, and the results are only in images; a textwrap run with WrapAlgorithm::FirstFit, the comparable mode, was not measured.

**Why tier D:** Numbers are only in chart images; the benchmark scripts are public and the CPU is stated, but each point is a single timed process run.

## Use it when

- You wrap text on no_std or embedded targets where allocation is unavailable
- You wrap very long unbroken paragraphs and greedy line filling is acceptable

## Skip it when

- You want the balanced line breaks of optimal-fit wrapping, textwrap's default
- Your text is ordinary paragraphs of normal length, where neither library takes measurable time
- You can switch textwrap to WrapAlgorithm::FirstFit, the like-for-like comparison nobody measured

## How it is fast

bwrap scans the input once and breaks lines greedily, with no heap allocation by default and O(n) time, as its README states. textwrap's default optimal-fit mode instead considers break points across the whole paragraph to minimize raggedness and allocates a Vec of lines, which costs far more on a paragraph that is megabytes long.

## What it costs

- Greedy line breaks are more ragged than optimal-fit
- Without use_std, the caller supplies the output buffer and gets an error if it is too small

## Problems with the evidence

- Numbers only in images; the README notes the data is 'for reference only'
- Each input size was timed once, including process start-up, reading the file through cat, and printing
- The samples contain no newlines, so every input is one paragraph of up to 5 MB, far from typical text
- textwrap's default wrap algorithm is optimal-fit when its smawk feature is on (it is by default); bwrap is greedy, so the two produce different output
- Two charts in the benchmark repository disagree: the one the README links shows a large gap, while the top-level result-rtime.png from another run shows the libraries converging
- The benchmark is the bwrap author's own

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-08</summary>

> Below are the performance comparisons among several text-wrapping libraries in different dimensions:
>
> — [github.com/micl2e2/bwrap/blob/13e37d908095407a974c90a96efab1c7f3873…](https://github.com/micl2e2/bwrap/blob/13e37d908095407a974c90a96efab1c7f3873736/README.md)

> The data above is obtained on an i5-3337u/8G machine and is for     reference only.
>
> — [github.com/micl2e2/bwrap/blob/13e37d908095407a974c90a96efab1c7f3873…](https://github.com/micl2e2/bwrap/blob/13e37d908095407a974c90a96efab1c7f3873736/README.md)

> No heap allocation happens by default.
>
> — [github.com/micl2e2/bwrap/blob/13e37d908095407a974c90a96efab1c7f3873…](https://github.com/micl2e2/bwrap/blob/13e37d908095407a974c90a96efab1c7f3873736/README.md)

> The time/space complexity is *O(n)* by default
>
> — [github.com/micl2e2/bwrap/blob/13e37d908095407a974c90a96efab1c7f3873…](https://github.com/micl2e2/bwrap/blob/13e37d908095407a974c90a96efab1c7f3873736/README.md)

> They are **generated randomly** from the characters pool consisting of alphabets "abcde" and ASCII space " ", it results in 10 files of size ranging from 512KB to 5MB
>
> — [github.com/micl2e2/bench-wrap-libs/blob/72338d28bb9e21f14c90c538519…](https://github.com/micl2e2/bench-wrap-libs/blob/72338d28bb9e21f14c90c538519760b6e1c266ac/README.md)

> All libraries are assigned the **same task**: take samples from standard in, wrap them with an 80-width limit, then print out the result to standard out.
>
> — [github.com/micl2e2/bench-wrap-libs/blob/72338d28bb9e21f14c90c538519…](https://github.com/micl2e2/bench-wrap-libs/blob/72338d28bb9e21f14c90c538519760b6e1c266ac/README.md)

> cat /dev/random | tr -dc 'abcde[= =]' | head -c $((i*1024*512)) >/tmp/sample-$i.txt
>
> — [github.com/micl2e2/bench-wrap-libs/blob/72338d28bb9e21f14c90c538519…](https://github.com/micl2e2/bench-wrap-libs/blob/72338d28bb9e21f14c90c538519760b6e1c266ac/gen-sample-linear.bash)

> for i in $(seq 1 $N_SAMPLE)     do 	sleep 3s 	alltimes_output=$({ time bash run_rtime_use_$what_lib.bash $i; } 2>&1)
>
> — [github.com/micl2e2/bench-wrap-libs/blob/72338d28bb9e21f14c90c538519…](https://github.com/micl2e2/bench-wrap-libs/blob/72338d28bb9e21f14c90c538519760b6e1c266ac/bench-rtime.bash)

> cat /tmp/sample-$1.txt | $bin_path &>/dev/null
>
> — [github.com/micl2e2/bench-wrap-libs/blob/72338d28bb9e21f14c90c538519…](https://github.com/micl2e2/bench-wrap-libs/blob/72338d28bb9e21f14c90c538519760b6e1c266ac/run_rtime_use_textwrap.bash)

> let parts = textwrap::wrap(&buf_stdin, 80);
>
> — [github.com/micl2e2/bench-wrap-libs/blob/72338d28bb9e21f14c90c538519…](https://github.com/micl2e2/bench-wrap-libs/blob/72338d28bb9e21f14c90c538519760b6e1c266ac/use_textwrap/src/main.rs)

> textwrap = "0.16.0"
>
> — [github.com/micl2e2/bench-wrap-libs/blob/72338d28bb9e21f14c90c538519…](https://github.com/micl2e2/bench-wrap-libs/blob/72338d28bb9e21f14c90c538519760b6e1c266ac/use_textwrap/Cargo.toml)

> bwrap = { version = "1.1.1", features = ["use_std"] }
>
> — [github.com/micl2e2/bench-wrap-libs/blob/72338d28bb9e21f14c90c538519…](https://github.com/micl2e2/bench-wrap-libs/blob/72338d28bb9e21f14c90c538519760b6e1c266ac/use_bwrap_easy/Cargo.toml)

> /// The best wrapping algorithm is used by default, i.e.,     /// [`WrapAlgorithm::OptimalFit`] if available, otherwise     /// [`WrapAlgorithm::FirstFit`].
>
> — [github.com/mgeisler/textwrap/blob/3c052a06a66bdec9434f7dfdd4839c431…](https://github.com/mgeisler/textwrap/blob/3c052a06a66bdec9434f7dfdd4839c431207ddf9/src/wrap_algorithms.rs)

> default = ["unicode-linebreak", "unicode-width", "smawk"]
>
> — [github.com/mgeisler/textwrap/blob/3c052a06a66bdec9434f7dfdd4839c431…](https://github.com/mgeisler/textwrap/blob/3c052a06a66bdec9434f7dfdd4839c431207ddf9/Cargo.toml)

</details>
