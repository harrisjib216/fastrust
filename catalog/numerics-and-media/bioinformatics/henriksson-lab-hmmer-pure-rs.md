# hmmer-pure-rs (LLM-assisted Rust translation of HMMER 3.4)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `BSD-3-Clause` · 🟢 active

> LLM-mediated Rust translation of HMMER 3.4 with matching search output; its single-run 1.4-5x speed table is disclaimed by its own authors and does not control thread counts.

| | |
|---|---|
| **Beats** | C HMMER vendored in the repository (EddyRivasLab commit 9acd8b6758a0), run with default options on the same yeast/Pfam/Rfam fixtures |
| **Claimed result** | Rust/C wall time: hmmsearch_pfam_panel_yeast 1.14s vs 1.56s (0.73x); hmmscan_pfam_panel_yeast 1.02s vs 3.43s (0.30x); phmmer_query_yeast 0.89s vs 2.92s (0.30x); jackhmmer_query_yeast 2.82s vs 7.04s (0.40x); makehmmerdb_yeast_genome 2.97s vs 4.67s (0.64x); Rust/C RSS up to 2.69x |
| **Workload** | hmmsearch, hmmscan, phmmer, jackhmmer, nhmmer, nhmmscan and HMMER utilities on the S. cerevisiae UniProt proteome and genome with a Pfam-A panel and Pfam/Rfam seed alignments |
| **Metric** | wall time and max RSS from one /usr/bin/time -v run per case |
| **Hardware** | Unstated |
| **Last commit** | 2026-11-29 |
| **Platforms** | Any Rust target; SSE2 on x86-64 and a NEON implementation on aarch64 |
| **Install** | cargo install hmmer-pure-rs --features cli, or use it as a library |
| **Links** | [repository](https://github.com/henriksson-lab/hmmer-pure-rs) · [documentation](https://docs.rs/hmmer-pure-rs) · [benchmark](https://github.com/henriksson-lab/hmmer-pure-rs/blob/6e157dcc38d059584953b320c88a5ab573ab3ee2/README.md) |

## Verdict

The README's table has the Rust port at 0.20x-0.73x of C's wall time on most commands (phmmer 0.89 s vs 2.92 s, hmmscan 1.02 s vs 3.43 s), but each case is a single /usr/bin/time run, neither side is given a --cpu or thread setting (the Rust library's searchers default to rayon's whole global pool, and the CLI's default is not stated), host and thread details live only in an unpublished /tmp report, several utility rows are 0.00-0.05 s, and Rust uses up to 2.7x the memory. The authors themselves say 'Do not trust the benchmarks on this page' and that the remaining performance gap is multi-thread scaling. Outputs do match C on the search rows; the speed claim ('parity or better') is unverified.

**Why tier D:** The harness script and fixture downloader are in the repository, but the published table is one run per case with no hardware, thread count or compiler flags, and the authors disclaim it.

## Use it when

- You want HMMER as a Rust library or in WebAssembly without containers or Conda
- Pipelines that run many searches and can keep models and databases in memory

## Skip it when

- You need the reference implementation's maturity: the README calls the translation experimental
- You need lower memory: Rust used 1.1-2.7x C's peak RSS on most searches

## How it is fast

It ports HMMER's SSE2 MSV, Viterbi and Forward filters (with a NEON path for Apple Silicon) and scores targets in parallel batches on rayon; as a library it can also keep databases loaded between searches, which the README credits for its largest gains.

## What it costs

- Higher memory use than C on most search commands
- An LLM-assisted translation that deliberately replicates the original's bugs

## Problems with the evidence

- One run per case; thread counts not controlled or reported
- The authors write 'Do not trust the benchmarks on this page'
- Host metadata is only in a local report under /tmp, not published
- Several cases finish in under 0.05 s, where startup dominates

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> | `hmmsearch_pfam_panel_yeast` | 1.14s | 1.56s | 0.73x | 18.6 MiB | 15.0 MiB | 1.24x | normalized full `tblout` (14 rows) | | `hmmscan_pfam_panel_yeast` | 1.02s | 3.43s | 0.30x | 11.1 MiB | 4.9 MiB | 2.27x | normalized full `tblout` (14 rows) | | `phmmer_query_yeast` | 0.89s | 2.92s | 0.30x | 143.0 MiB | 65.6 MiB | 2.18x | normalized full `tblout` (46 rows) | | `jackhmmer_query_yeast` | 2.82s | 7.…
>
> — [github.com/henriksson-lab/hmmer-pure-rs/blob/6e157dcc38d059584953b3…](https://github.com/henriksson-lab/hmmer-pure-rs/blob/6e157dcc38d059584953b320c88a5ab573ab3ee2/README.md)

> | `makehmmerdb_yeast_genome` | 2.97s | 4.67s | 0.64x | 141.2 MiB | 166.7 MiB | 0.85x | status only |
>
> — [github.com/henriksson-lab/hmmer-pure-rs/blob/6e157dcc38d059584953b3…](https://github.com/henriksson-lab/hmmer-pure-rs/blob/6e157dcc38d059584953b320c88a5ab573ab3ee2/README.md)

> **Do not trust the benchmarks on this page**.
>
> — [github.com/henriksson-lab/hmmer-pure-rs/blob/6e157dcc38d059584953b3…](https://github.com/henriksson-lab/hmmer-pure-rs/blob/6e157dcc38d059584953b320c88a5ab573ab3ee2/README.md)

> Host/toolchain metadata are in the report `metadata.txt`.
>
> — [github.com/henriksson-lab/hmmer-pure-rs/blob/6e157dcc38d059584953b3…](https://github.com/henriksson-lab/hmmer-pure-rs/blob/6e157dcc38d059584953b320c88a5ab573ab3ee2/README.md)

> Report: `/tmp/pres_rustification_hmmer_realistic/`
>
> — [github.com/henriksson-lab/hmmer-pure-rs/blob/6e157dcc38d059584953b3…](https://github.com/henriksson-lab/hmmer-pure-rs/blob/6e157dcc38d059584953b320c88a5ab573ab3ee2/README.md)

> the current remaining performance gap is mostly multi-thread   scaling
>
> — [github.com/henriksson-lab/hmmer-pure-rs/blob/6e157dcc38d059584953b3…](https://github.com/henriksson-lab/hmmer-pure-rs/blob/6e157dcc38d059584953b320c88a5ab573ab3ee2/README.md)

> Searchers and scanners take a `threads` option: 0 (default) uses rayon's global pool
>
> — [github.com/henriksson-lab/hmmer-pure-rs/blob/6e157dcc38d059584953b3…](https://github.com/henriksson-lab/hmmer-pure-rs/blob/6e157dcc38d059584953b320c88a5ab573ab3ee2/README.md)

> * 2026-06-01: Stable state, speed on parity or better.
>
> — [github.com/henriksson-lab/hmmer-pure-rs/blob/6e157dcc38d059584953b3…](https://github.com/henriksson-lab/hmmer-pure-rs/blob/6e157dcc38d059584953b320c88a5ab573ab3ee2/README.md)

> if /usr/bin/time -v -o "$time_file" "$@" > "$stdout" 2> "$stderr"; then
>
> — [github.com/henriksson-lab/hmmer-pure-rs/blob/6e157dcc38d059584953b3…](https://github.com/henriksson-lab/hmmer-pure-rs/blob/6e157dcc38d059584953b320c88a5ab573ab3ee2/scripts/benchmark_realistic_compare_c.sh)

> run_pair phmmer_query_yeast 6 "$rust_bin" phmmer --tblout "$out_dir/phmmer_query_yeast.rust.tblout" "$protein_query" "$protein_fasta_gz" \   "$c_dir/phmmer" --tblout "$out_dir/phmmer_query_yeast.c.tblout" "$protein_query" "$protein_fasta_gz"
>
> — [github.com/henriksson-lab/hmmer-pure-rs/blob/6e157dcc38d059584953b3…](https://github.com/henriksson-lab/hmmer-pure-rs/blob/6e157dcc38d059584953b320c88a5ab573ab3ee2/scripts/benchmark_realistic_compare_c.sh)

</details>
