# monoruby (Ruby VM and JIT compiler)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Language interpreters and VMs](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Ruby implementation with its own JIT, written in Rust from scratch; on its own ruby-bench dashboard it averages 1.55x CRuby+YJIT, winning big on numeric kernels and trailing YJIT on Rails benchmarks.

| | |
|---|---|
| **Beats** | CRuby 4.0.9 with YJIT enabled (ruby --yjit), the reference Ruby implementation with its production JIT; ZJIT from ruby-head is measured alongside. The optcarrot chart also shows the plain CRuby 4.0.9 interpreter and TruffleRuby 40.0.0. |
| **Claimed result** | README: 'comparable to ruby 4.0.9+YJIT/ZJIT on many benchmarks, not just optcarrot'. Benchmark docs, x86-64 run of commit a29f308 (2026-11-08): geometric mean 1.55x YJIT over 77 of 79 ruby-bench benchmarks, ahead on 49; ZJIT 1.51x on the same run; spread ~26x (30k_variables) to ~0.4x (30k_methods). README chart (ruby-bench x86-64, 2026-12-07, commit 5d289dc), speed relative to CRuby 4.0.9 + YJIT, ZJIT / monoruby: matmul 1.24x / 3.94x, nbody 0.97x / 3.47x, nqueens 1.25x / 2.36x, sudoku 1.44x / 2.33x, optcarrot 1.12x / 1.49x, activerecord 0.94x / 0.86x, railsbench 0.97x / 0.83x, lobsters 1.05x / 0.81x, psych-load 0.96x / 0.81x; on railsbench and lobsters YJIT is about 1.2x faster than monoruby (derived from page data). The optcarrot fps-history chart (monoruby 0.3.0, a one-off run on one x86-64 machine) is an image only: read by eye, monoruby reaches its steady frame rate within a few hundred frames at roughly twice YJIT's and several times the CRuby interpreter's, while TruffleRuby on the JVM overtakes it after its long warm-up. |
| **Workload** | ruby-bench (formerly yjit-bench), the suite CRuby's own JIT work is measured with: 79 benchmarks from synthetic microbenchmarks (30k_* method/variable stress tests, nbody, matmul, nqueens, sudoku) to application benchmarks (railsbench, lobsters, activerecord, psych-load, optcarrot), run with --harness=harness-warmup, which iterates until the median absolute deviation falls under a relaxing 2% target and reports warmed-up time. The ratio is YJIT's time divided by the engine's time. The separate optcarrot chart plots per-frame fps over 3000 frames of Lan_Master.nes, including JIT warm-up. |
| **Metric** | time (warmed-up iteration time, reported as speed relative to YJIT); fps for optcarrot |
| **Hardware** | GitHub-hosted ubuntu-latest x86-64 runner (CPU model not stated); optcarrot chart: an unnamed single x86-64 machine |
| **OS** | Ubuntu (GitHub Actions ubuntu-latest) |
| **Toolchain** | monoruby built with cargo install --path monoruby --locked and RUSTFLAGS=-Cforce-frame-pointers on the nightly pinned by rust-toolchain.toml (nightly-2026-09-27); CRuby 4.0.9 via ruby/setup-ruby run with --yjit; ZJIT from ruby-head |
| **Measured** | 2026-12-07 |
| **Last commit** | 2026-12-09 |
| **Platforms** | x86-64 Linux (CPU with AVX) and aarch64 (macOS on Apple Silicon, Linux arm64); nightly Rust only |
| **Install** | Prebuilt x86-64 Linux release binaries, the sisshiki1969/monoruby GitHub Action, or bin/install from a checkout (not published on crates.io) |
| **Links** | [repository](https://github.com/sisshiki1969/monoruby) · [documentation](https://sisshiki1969.github.io/monoruby/docs/) · [benchmark](https://github.com/sisshiki1969/monoruby/blob/51f3121aa4f483197a88703459714ef74da29e74/docs/src/benchmarks.md) |

## Verdict

The README claims monoruby is 'comparable to ruby 4.0.9+YJIT/ZJIT on many benchmarks', and its continuously re-run ruby-bench dashboard backs that: a geometric mean of 1.55x YJIT over 77 benchmarks on the 2026-11-08 snapshot, ahead on 49. The win is concentrated in numeric and microbenchmark-style code (2.3-3.9x YJIT on matmul, nbody, nqueens and sudoku); on the Rails-style application benchmarks (activerecord, lobsters, railsbench, psych-load) it was 0.81-0.86x, i.e. slower than YJIT. All measurements are the author's own.

**Why tier C:** First-party, but unusually reproducible: the CI workflow, harness flags (yjit-bench, harness-warmup, 2% MAD target) and the pinned nightly toolchain are public, and all three engines run on the same runner in the same job. The runner is a shared GitHub-hosted ubuntu-latest machine with no CPU model stated, and no independent measurement of monoruby was found.

## Use it when

- CPU-bound pure-Ruby code such as numeric kernels, simulations and puzzles, where the dashboard shows 2.3-3.9x over YJIT
- You want fast warm-up: on optcarrot it reaches steady speed within a few hundred frames, far sooner than TruffleRuby

## Skip it when

- Rails or other large applications: monoruby was 0.81-0.86x YJIT on railsbench, lobsters, activerecord and psych-load, so stock CRuby with --yjit is faster
- You need full CRuby behaviour: TracePoint is not implemented, the C API is source- rather than ABI-compatible, and about 1% of ruby/spec examples (mostly the standard library and C-API groups) do not pass
- Production use: it is a single-author 0.x project that builds only with nightly Rust

## How it is fast

Ruby source (parsed by prism) compiles to register-based bytecode that a VM runs until a method is called 20 times or a loop runs 100 iterations; then a type-specializing JIT, fed by the VM's inline caches, compiles it per receiver class through its own IRs to x86-64 or aarch64 machine code. Hot builtins such as Integer arithmetic, Array#[] and Math.sqrt are inlined, floats stay unboxed in registers across numeric loops, small callees run frameless in the caller's frame, and short-lived Array and Range literals are not allocated; guards deoptimize back to the VM when speculation fails.

## What it costs

- With the JIT off (--no-jit) monoruby's VM is slower than the CRuby interpreter on the optcarrot chart, so short scripts that never get hot do not benefit
- TracePoint is deliberately unsupported because compiled code speculates on its absence
- Non-moving, single-threaded stop-the-world GC; threads are OS threads behind a global lock
- C extensions must be rebuilt against monoruby's headers

## Problems with the evidence

- Every number is first-party, measured by the project's own CI; no independent benchmark of monoruby was found
- The geometric mean is pulled up by synthetic microbenchmarks (30k_variables alone at ~26x); the application benchmarks most Ruby users care about are where monoruby is slower than YJIT
- The dashboard is re-measured on every push, so ratios move between runs: the 2026-11-08 snapshot puts 30k_methods at ~0.4x, and the README chart and benchmarks page come from different commits
- Shared GitHub-hosted runners with several jobs in flight; the project loosened the harness's convergence target from 0.1% to 2% for that reason
- harness-warmup reports warmed-up time; JIT warm-up is visible only in the one-off optcarrot chart, which is an image with no numbers in text

## Evidence

<details>
<summary>19 quotes from the sources, checked 2026-12-08</summary>

> Fast. Currently, monoruby is comparable to ruby 4.0.9+YJIT/ZJIT on many benchmarks, not just optcarrot.
>
> — [github.com/sisshiki1969/monoruby/blob/51f3121aa4f483197a88703459714…](https://github.com/sisshiki1969/monoruby/blob/51f3121aa4f483197a88703459714ef74da29e74/README.md)

> Selected [ruby-bench](https://github.com/ruby/ruby-bench) results from the latest x86-64 run of the [benchmark dashboard](https://sisshiki1969.github.io/monoruby/bench/), as speed relative to CRuby 4.0.9 + YJIT;
>
> — [github.com/sisshiki1969/monoruby/blob/51f3121aa4f483197a88703459714…](https://github.com/sisshiki1969/monoruby/blob/51f3121aa4f483197a88703459714ef74da29e74/README.md)

> activerecord: ZJIT 0.94x, monoruby 0.86x; lobsters: ZJIT 1.05x, monoruby 0.81x; psych-load: ZJIT 0.96x, monoruby 0.81x; railsbench: ZJIT 0.97x, monoruby 0.83x; matmul: ZJIT 1.24x, monoruby 3.94x; nbody: ZJIT 0.97x, monoruby 3.47x; nqueens: ZJIT 1.25x, monoruby 2.36x; sudoku: ZJIT 1.44x, monoruby 2.33x; optcarrot: ZJIT 1.12x, monoruby 1.49x. ruby-bench on x86-64, 2026-12-07, commit 5d289dc.
>
> — [github.com/sisshiki1969/monoruby/blob/51f3121aa4f483197a88703459714…](https://github.com/sisshiki1969/monoruby/blob/51f3121aa4f483197a88703459714ef74da29e74/doc/bench_vs_yjit.svg)

> As a snapshot: on the x86-64 run of commit `a29f308` (2026-11-08), 77 of the 79 benchmarks produced a ratio on both interpreters; over those the geometric mean was **1.55× YJIT**, with monoruby ahead on 49 of them. (ZJIT, measured the same way on the same run, came out at 1.51×.) The spread is wide in both directions — from ~26× on `30k_variables` down to ~0.4× on `30k_methods` —
>
> — [github.com/sisshiki1969/monoruby/blob/51f3121aa4f483197a88703459714…](https://github.com/sisshiki1969/monoruby/blob/51f3121aa4f483197a88703459714ef74da29e74/docs/src/benchmarks.md)

> Three engines are measured on the same   runner in the same job: monoruby, `ruby --yjit`, and `ruby --zjit` built   from ruby-head.
>
> — [github.com/sisshiki1969/monoruby/blob/51f3121aa4f483197a88703459714…](https://github.com/sisshiki1969/monoruby/blob/51f3121aa4f483197a88703459714ef74da29e74/docs/src/benchmarks.md)

> The workflow asks for 2% and gives two   points back per iteration (`MAD_TARGET=0.02`,   `MAD_INCREASE_PER_ITER=0.02`) rather than the 0.1% default
>
> — [github.com/sisshiki1969/monoruby/blob/51f3121aa4f483197a88703459714…](https://github.com/sisshiki1969/monoruby/blob/51f3121aa4f483197a88703459714ef74da29e74/docs/src/benchmarks.md)

> The published `ratio` is **× YJIT, higher = faster**, 1× being parity
>
> — [github.com/sisshiki1969/monoruby/blob/51f3121aa4f483197a88703459714…](https://github.com/sisshiki1969/monoruby/blob/51f3121aa4f483197a88703459714ef74da29e74/docs/src/benchmarks.md)

> run: RUSTFLAGS=-Cforce-frame-pointers cargo install --path monoruby --locked
>
> — [github.com/sisshiki1969/monoruby/blob/51f3121aa4f483197a88703459714…](https://github.com/sisshiki1969/monoruby/blob/51f3121aa4f483197a88703459714ef74da29e74/.github/workflows/bench.yml)

> ruby-version: "4.0.9"
>
> — [github.com/sisshiki1969/monoruby/blob/51f3121aa4f483197a88703459714…](https://github.com/sisshiki1969/monoruby/blob/51f3121aa4f483197a88703459714ef74da29e74/.github/workflows/bench.yml)

> channel = "nightly-2026-09-27"
>
> — [github.com/sisshiki1969/monoruby/blob/51f3121aa4f483197a88703459714…](https://github.com/sisshiki1969/monoruby/blob/51f3121aa4f483197a88703459714ef74da29e74/rust-toolchain.toml)

> A one-off measurement on a single x86-64 machine;
>
> — [github.com/sisshiki1969/monoruby/blob/51f3121aa4f483197a88703459714…](https://github.com/sisshiki1969/monoruby/blob/51f3121aa4f483197a88703459714ef74da29e74/README.md)

> - truffleruby 40.0.0 (2026-09-17) like ruby 4.0.2 Oracle GraalVM JVM [x86_64-linux]
>
> — [github.com/sisshiki1969/monoruby/blob/51f3121aa4f483197a88703459714…](https://github.com/sisshiki1969/monoruby/blob/51f3121aa4f483197a88703459714ef74da29e74/README.md)

> - monoruby 0.3.0 (revision 0065118e34) [x86_64-linux]
>
> — [github.com/sisshiki1969/monoruby/blob/51f3121aa4f483197a88703459714…](https://github.com/sisshiki1969/monoruby/blob/51f3121aa4f483197a88703459714ef74da29e74/README.md)

> !optcarrot_fps_history
>
> — [github.com/sisshiki1969/monoruby/blob/51f3121aa4f483197a88703459714…](https://github.com/sisshiki1969/monoruby/blob/51f3121aa4f483197a88703459714ef74da29e74/README.md)

> **Method JIT** — after ≥ 20 calls
>
> — [github.com/sisshiki1969/monoruby/blob/51f3121aa4f483197a88703459714…](https://github.com/sisshiki1969/monoruby/blob/51f3121aa4f483197a88703459714ef74da29e74/docs/src/jit-compiler.md)

> **Loop JIT** — after ≥ 100 iterations of a loop
>
> — [github.com/sisshiki1969/monoruby/blob/51f3121aa4f483197a88703459714…](https://github.com/sisshiki1969/monoruby/blob/51f3121aa4f483197a88703459714ef74da29e74/docs/src/jit-compiler.md)

> **TracePoint is not implemented.** Compiled code speculates on its absence.
>
> — [github.com/sisshiki1969/monoruby/blob/51f3121aa4f483197a88703459714…](https://github.com/sisshiki1969/monoruby/blob/51f3121aa4f483197a88703459714ef74da29e74/docs/src/compatibility.md)

> monoruby ruby/spec pass rate: 99.0%
>
> — [github.com/sisshiki1969/monoruby/blob/51f3121aa4f483197a88703459714…](https://github.com/sisshiki1969/monoruby/blob/51f3121aa4f483197a88703459714ef74da29e74/doc/rubyspec_stats.svg)

> **only nightly Rust works** for monoruby.
>
> — [github.com/sisshiki1969/monoruby/blob/51f3121aa4f483197a88703459714…](https://github.com/sisshiki1969/monoruby/blob/51f3121aa4f483197a88703459714ef74da29e74/README.md)

</details>
