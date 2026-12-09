# manifoldsR (Rust UMAP, t-SNE, PaCMAP and PHATE for R)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered R packages](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (extendr) with R wrappers` · `MIT` · 🟢 active

> A Rust-backed UMAP for R that ran 50k points in about 1.5-1.8 s against about 6 s for uwot with matched optimisers, in one-shot author timings.

| | |
|---|---|
| **Beats** | uwot (umap and umap2), the pure-R umap package, and umap-learn via reticulate |
| **Claimed result** | 5,000 samples: manifoldsR 258.6964 ms vs uwot::umap 4734.7588 ms, uwot::umap2 1094.7790 ms, umap 12082.4779 ms, umap-learn 13881.0682 ms. 50,000 samples: parallel Adam 1.773753 s vs uwot_v2 6.147506 s; parallel SGD 1.474250 s vs uwot_sgd 5.979884 s and umap_learn_sgd 4.437690 s; adam_v06 2.465061 s vs umap_learn_adam 3.736136 s. About 18x over default uwot::umap at 5k and 3.5-4.1x over uwot at 50k (derived from page data) |
| **Workload** | UMAP embedding (kNN graph plus layout optimisation) of synthetic clustered data with 5,000 and 50,000 samples, k = 15 |
| **Metric** | wall time of one microbenchmark run per method |
| **Hardware** | Apple MacBook Pro M1 Max |
| **Last commit** | 2026-11-30 |
| **Platforms** | R via r-universe binaries (source builds need Rust) |
| **Install** | install.packages("manifoldsR", repos = c("https://gregorlueg.r-universe.dev", "https://cloud.r-project.org")) |
| **Links** | [repository](https://github.com/GregorLueg/manifoldsR) · [documentation](https://gregorlueg.github.io/manifoldsR/articles/umap.html) · [benchmark](https://github.com/GregorLueg/manifoldsR/blob/62429426b01a3af8330e85c57d3652ecdd5234d8/vignettes/articles/umap.qmd) |

## Verdict

The author's UMAP vignette, frozen in the repo, times the methods on synthetic clustered data. On 5,000 samples manifoldsR took 258.7 ms against 4,734.8 ms for uwot::umap(), the one Seurat uses, 1,094.8 ms for uwot::umap2(), 12,082.5 ms for the pure-R umap package and 13,881.1 ms for umap-learn. On 50,000 samples, matched optimiser against optimiser, it took 1.77 s against 6.15 s for umap2 (parallel Adam) and 1.47 s against 5.98 s for multi-threaded uwot::umap() and 4.44 s for umap-learn (Hogwild SGD). That is roughly 3.5-4x over uwot at the larger size.

**Why tier C:** First-party. The code and machine are published, but each method ran once (times = 1L) and the uwot and manifoldsR versions are not printed. The 5k comparison uses uwot::umap() defaults, which do not multi-thread its SGD; the 50k run fixes that.

## Use it when

- UMAP on tens of thousands of points or more in R, where uwot's run time matters
- You want umap-learn 0.6-style Adam embeddings without calling Python

## Skip it when

- You need embeddings that match an existing uwot or Seurat analysis exactly
- Small data, where any implementation takes a second or less

## How it is fast

The data goes into Rust once and the kNN search and the parallel Adam or Hogwild SGD layout run there, with tuned memory layouts, inlining and lookup tables, and no round trips through R.

## What it costs

- Parallel SGD layouts are not reproducible, as with uwot and umap-learn
- 0.7.0 changed coordinates at the same seed against 0.6.0

## Problems with the evidence

- One run per method (times = 1L) on one laptop, with no versions printed for uwot or manifoldsR
- The 5k headline against uwot::umap() uses its defaults, which do not multi-thread SGD; matched settings give about 4x
- Neighbour search differs between the tools, so part of the gap may come from the kNN step rather than the layout

## Evidence

<details>
<summary>17 quotes from the sources, checked 2026-12-09</summary>

> Vignettes were built locally on a MacBook Pro M1 Max, not on GH runners. This
>
> — [github.com/GregorLueg/manifoldsR/blob/62429426b01a3af8330e85c57d365…](https://github.com/GregorLueg/manifoldsR/blob/62429426b01a3af8330e85c57d3652ecdd5234d8/vignettes/_freeze/articles/umap/execute-results/html.json)

> n_samples = 5000L
>
> — [github.com/GregorLueg/manifoldsR/blob/62429426b01a3af8330e85c57d365…](https://github.com/GregorLueg/manifoldsR/blob/62429426b01a3af8330e85c57d3652ecdd5234d8/vignettes/_freeze/articles/umap/execute-results/html.json)

> # uwot - umap, for example used in Seurat
>
> — [github.com/GregorLueg/manifoldsR/blob/62429426b01a3af8330e85c57d365…](https://github.com/GregorLueg/manifoldsR/blob/62429426b01a3af8330e85c57d3652ecdd5234d8/vignettes/_freeze/articles/umap/execute-results/html.json)

> #>             umap 12082.4779 12082.4779 12082.4779 12082.4779 12082.4779
>
> — [github.com/GregorLueg/manifoldsR/blob/62429426b01a3af8330e85c57d365…](https://github.com/GregorLueg/manifoldsR/blob/62429426b01a3af8330e85c57d3652ecdd5234d8/vignettes/_freeze/articles/umap/execute-results/html.json)

> #>  umap_reticulate 13881.0682 13881.0682 13881.0682 13881.0682 13881.0682
>
> — [github.com/GregorLueg/manifoldsR/blob/62429426b01a3af8330e85c57d365…](https://github.com/GregorLueg/manifoldsR/blob/62429426b01a3af8330e85c57d3652ecdd5234d8/vignettes/_freeze/articles/umap/execute-results/html.json)

> #>             uwot  4734.7588  4734.7588  4734.7588  4734.7588  4734.7588
>
> — [github.com/GregorLueg/manifoldsR/blob/62429426b01a3af8330e85c57d365…](https://github.com/GregorLueg/manifoldsR/blob/62429426b01a3af8330e85c57d3652ecdd5234d8/vignettes/_freeze/articles/umap/execute-results/html.json)

> #>          uwot_v2  1094.7790  1094.7790  1094.7790  1094.7790  1094.7790
>
> — [github.com/GregorLueg/manifoldsR/blob/62429426b01a3af8330e85c57d365…](https://github.com/GregorLueg/manifoldsR/blob/62429426b01a3af8330e85c57d3652ecdd5234d8/vignettes/_freeze/articles/umap/execute-results/html.json)

> #>    manifold_umap   258.6964   258.6964   258.6964   258.6964   258.6964
>
> — [github.com/GregorLueg/manifoldsR/blob/62429426b01a3af8330e85c57d365…](https://github.com/GregorLueg/manifoldsR/blob/62429426b01a3af8330e85c57d3652ecdd5234d8/vignettes/_freeze/articles/umap/execute-results/html.json)

> n_samples = 50000L
>
> — [github.com/GregorLueg/manifoldsR/blob/62429426b01a3af8330e85c57d365…](https://github.com/GregorLueg/manifoldsR/blob/62429426b01a3af8330e85c57d3652ecdd5234d8/vignettes/_freeze/articles/umap/execute-results/html.json)

> #>                 uwot_v2 6.147506 6.147506 6.147506 6.147506 6.147506 6.147506
>
> — [github.com/GregorLueg/manifoldsR/blob/62429426b01a3af8330e85c57d365…](https://github.com/GregorLueg/manifoldsR/blob/62429426b01a3af8330e85c57d3652ecdd5234d8/vignettes/_freeze/articles/umap/execute-results/html.json)

> #>  manifold_adam_parallel 1.773753 1.773753 1.773753 1.773753 1.773753 1.773753
>
> — [github.com/GregorLueg/manifoldsR/blob/62429426b01a3af8330e85c57d365…](https://github.com/GregorLueg/manifoldsR/blob/62429426b01a3af8330e85c57d3652ecdd5234d8/vignettes/_freeze/articles/umap/execute-results/html.json)

> #>         umap_learn_adam 3.736136 3.736136 3.736136 3.736136 3.736136 3.736136
>
> — [github.com/GregorLueg/manifoldsR/blob/62429426b01a3af8330e85c57d365…](https://github.com/GregorLueg/manifoldsR/blob/62429426b01a3af8330e85c57d3652ecdd5234d8/vignettes/_freeze/articles/umap/execute-results/html.json)

> #>       manifold_adam_v06 2.465061 2.465061 2.465061 2.465061 2.465061 2.465061
>
> — [github.com/GregorLueg/manifoldsR/blob/62429426b01a3af8330e85c57d365…](https://github.com/GregorLueg/manifoldsR/blob/62429426b01a3af8330e85c57d3652ecdd5234d8/vignettes/_freeze/articles/umap/execute-results/html.json)

> #>                uwot_sgd 5.979884 5.979884 5.979884 5.979884 5.979884 5.979884
>
> — [github.com/GregorLueg/manifoldsR/blob/62429426b01a3af8330e85c57d365…](https://github.com/GregorLueg/manifoldsR/blob/62429426b01a3af8330e85c57d3652ecdd5234d8/vignettes/_freeze/articles/umap/execute-results/html.json)

> #>          umap_learn_sgd 4.437690 4.437690 4.437690 4.437690 4.437690 4.437690
>
> — [github.com/GregorLueg/manifoldsR/blob/62429426b01a3af8330e85c57d365…](https://github.com/GregorLueg/manifoldsR/blob/62429426b01a3af8330e85c57d3652ecdd5234d8/vignettes/_freeze/articles/umap/execute-results/html.json)

> #>   manifold_sgd_parallel 1.474250 1.474250 1.474250 1.474250 1.474250 1.474250
>
> — [github.com/GregorLueg/manifoldsR/blob/62429426b01a3af8330e85c57d365…](https://github.com/GregorLueg/manifoldsR/blob/62429426b01a3af8330e85c57d3652ecdd5234d8/vignettes/_freeze/articles/umap/execute-results/html.json)

> n_sgd_threads = n_cores
>
> — [github.com/GregorLueg/manifoldsR/blob/62429426b01a3af8330e85c57d365…](https://github.com/GregorLueg/manifoldsR/blob/62429426b01a3af8330e85c57d3652ecdd5234d8/vignettes/_freeze/articles/umap/execute-results/html.json)

</details>
