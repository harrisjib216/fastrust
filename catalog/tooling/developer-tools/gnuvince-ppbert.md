# ppbert (Erlang term pretty-printer)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟡 stale

> Command-line pretty-printer (and JSON converter) for Erlang's binary term format, 24x to 67x faster than doing binary_to_term plus io:format ~p in an Erlang escript in its author's 2018 timings.

| | |
|---|---|
| **Beats** | An Erlang escript calling erlang:binary_to_term/1 and io:format("~p~n", ...) (Erlang/OTP version not stated) |
| **Claimed result** | README (96M large.bert, wall time): Erlang escript real 0m43.017s vs ppbert real 0m1.802s. Blog post (ppbert 0.8.4): Erlang takes 9 secs for the 11 MiB FileA and 50 secs for the 96 MiB FileB; ppbert can process FileA in 0.25 secs and FileB in 0.75 secs. That is about 24x, 36x and 67x (derived from page data). |
| **Workload** | Decoding an Erlang External Term Format (.bert) file and pretty-printing the term to stdout redirected to /dev/null; production files of 11 MiB and 96 MiB |
| **Metric** | time (wall clock) |
| **Hardware** | The author's laptop (not specified) |
| **Measured** | 2018-09-19 |
| **Last commit** | 2024-09-04 |
| **Platforms** | Any platform Rust targets (command-line tool) |
| **Install** | cargo install ppbert |
| **Links** | [repository](https://github.com/gnuvince/ppbert) · [documentation](https://docs.rs/crate/ppbert/latest) · [benchmark](https://vfoley.xyz/ppbert-perf-evolution/) |

## Verdict

Both first-party measurements show a large gap on real production .bert files: 43.0 s vs 1.8 s for a 96 MB file in the README (2018-05, about 24x), and by the September 2018 blog post 9 s vs 0.25 s and 50 s vs 0.75 s on an 11 MB and a 96 MB file (36x and 67x). The baseline is the obvious way to do the job in Erlang, though most of its time is Erlang's general-purpose ~p pretty-printer rather than term decoding.

**Why tier C:** First-party timings on the author's laptop with the Erlang baseline script shown, but the input files are private production data and the machine, OTP and rustc versions are not given.

## Use it when

- Inspecting or grepping large .bert/.bert2 files from the shell, or converting them to JSON for jq

## Skip it when

- Terms using tags ppbert doesn't support (it handles a subset of the External Term Format)
- You need the term back inside an Erlang node rather than as text

## How it is fast

A hand-written parser decodes the term into a Rust AST, skipping Latin-1 validation for pure-ASCII atoms and pre-sizing string buffers, and the printer precomputes indentation strings and writes through a buffered stdout (BufWriter), which alone cut the 96 MB file from 1.77 s to 0.75 s.

## What it costs

- Supports only a subset of the External Term Format
- A separate binary to install next to Erlang

## Problems with the evidence

- The baseline time is dominated by io:format's ~p pretty-printer and runs as an escript; a faster Erlang printer was not tried
- ppbert's output layout differs from Erlang's ~p, so the two programs do not produce identical text
- Private input files, one laptop, versions unstated; the README timing predates the 2018-09 buffering speedup, and later releases were not re-measured

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> Ppbert is written in Rust and offers an appreciable performance gain over using Erlang's `erlang:binary_to_term/1` and `io:format/2`.
>
> — [github.com/gnuvince/ppbert/blob/089b07efc7c407c75b590a8a4cadbab2b76…](https://github.com/gnuvince/ppbert/blob/089b07efc7c407c75b590a8a4cadbab2b76a88e8/README.md)

> main(Args) ->     lists:foreach(fun (Filename) ->         {ok, Binary} = file:read_file(Filename),         io:format("~p~n", [binary_to_term(Binary)])     end, Args).
>
> — [github.com/gnuvince/ppbert/blob/089b07efc7c407c75b590a8a4cadbab2b76…](https://github.com/gnuvince/ppbert/blob/089b07efc7c407c75b590a8a4cadbab2b76a88e8/README.md)

> $ du large.bert 96M     large.bert  $ time ./erl_ppbert large.bert >/dev/null  real	0m43.017s
>
> — [github.com/gnuvince/ppbert/blob/089b07efc7c407c75b590a8a4cadbab2b76…](https://github.com/gnuvince/ppbert/blob/089b07efc7c407c75b590a8a4cadbab2b76a88e8/README.md)

> $ time ppbert large.bert >/dev/null  real	0m1.802s
>
> — [github.com/gnuvince/ppbert/blob/089b07efc7c407c75b590a8a4cadbab2b76…](https://github.com/gnuvince/ppbert/blob/089b07efc7c407c75b590a8a4cadbab2b76a88e8/README.md)

> FileA is 11 MiB in size, and is the most important .bert file in our production system.
>
> — [vfoley.xyz/ppbert-perf-evolution/](https://vfoley.xyz/ppbert-perf-evolution/)

> On my laptop, Erlang takes 9 secs to parse and pretty print FileA.
>
> — [vfoley.xyz/ppbert-perf-evolution/](https://vfoley.xyz/ppbert-perf-evolution/)

> FileB is 96 MiB in size and it was the largest file .bert file we had at the time. On my laptop, Erlang takes 50 secs to parse and pretty print FileB.
>
> — [vfoley.xyz/ppbert-perf-evolution/](https://vfoley.xyz/ppbert-perf-evolution/)

> Now, ppbert can process FileA in 0.25 secs and FileB in 0.75 secs.
>
> — [vfoley.xyz/ppbert-perf-evolution/](https://vfoley.xyz/ppbert-perf-evolution/)

> Today I released ppbert 0.8.4
>
> — [vfoley.xyz/ppbert-perf-evolution/](https://vfoley.xyz/ppbert-perf-evolution/)

> However, for FileB, which is larger, the optimization reduced the time needed to pretty print it to 1.77 seconds
>
> — [vfoley.xyz/ppbert-perf-evolution/](https://vfoley.xyz/ppbert-perf-evolution/)

</details>
