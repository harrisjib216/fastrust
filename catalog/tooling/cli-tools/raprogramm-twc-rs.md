# twc-rs (Timeweb Cloud CLI)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> A Rust rewrite of Timeweb Cloud's Python CLI that starts about 155x faster (2.3 ms vs 357 ms) and uses about a quarter of the memory, plus a TUI dashboard.

| | |
|---|---|
| **Beats** | The official Timeweb Cloud CLI, twc-cli v2.15.2 (Python), in a clean virtualenv on Python 3.14.6 |
| **Claimed result** | Mean of 50 runs after a warm-up: --version 2.3 ms vs 357.3 ms (≈155x); --help 2.1 ms vs 347.4 ms (≈165x); peak RSS 13.7 MB vs 59.2 MB (≈4.3x less); 15 MB static binary vs 33 MB of packages plus a Python interpreter |
| **Workload** | benches/compare.sh runs each CLI's --version and --help 50 times in a shell loop after one warm-up and divides the elapsed time by the run count; peak RSS of one --version run is read with getrusage(RUSAGE_CHILDREN). No network calls. |
| **Metric** | mean start-up time (ms) and peak RSS |
| **Hardware** | AMD Ryzen AI MAX+ 395 (32 threads), 62 GiB RAM |
| **OS** | Linux 7.1.2 (x86_64) |
| **Toolchain** | stable Rust, release build with --features tui, stripped (version not stated; the crate declares rust-version 1.100) |
| **Last commit** | 2026-11-13 |
| **Platforms** | Linux (glibc, x86_64 and aarch64), plus macOS and Windows release builds |
| **Install** | cargo install twc-rs, the install script, or release binaries |
| **Links** | [repository](https://github.com/RAprogramm/twc-rs) · [documentation](https://docs.rs/twc-rs) · [benchmark](https://github.com/RAprogramm/twc-rs/blob/2572e30f94b05de435eada09cebd315f70bf3f88/docs/COMPARISON.md) |

## Verdict

The measured claims hold as stated: a native binary starts in 2.3 ms against 357 ms for the Python CLI (about 155x) and peaks at 13.7 MB against 59.2 MB. They are start-up and memory figures for --version and --help only; real commands are HTTPS calls to the Timeweb API, where network latency, not start-up, dominates, and none of those were timed.

**Why tier A:** First-party, but benches/compare.sh is in the repository with exact reproduction steps, and the CPU, kernel, Python and twc-cli versions are stated; the rustc version is given only as stable.

## Use it when

- Scripts and shell completions that invoke the CLI many times, where 350 ms per call adds up
- Machines where you'd rather not install Python and 15 packages

## Skip it when

- One-off interactive commands, where the API round trip dwarfs the start-up difference
- You rely on server vnc or custom configurator arrays, which it does not cover

## How it is fast

A native static binary has no interpreter to start and no import tree to load; the official CLI spends about 350 ms in CPython start-up and importing its 15 PyPI dependencies before running any command. The API client is generated from Timeweb's OpenAPI spec.

## What it costs

- A third-party tool, not maintained by Timeweb; API changes reach it through its generated SDK
- Larger binary than a typical CLI (15 MB) because the TUI is included

## Problems with the evidence

- Only --version and --help were timed; no command that talks to the API was measured
- Means over a shell loop, with no variance reported
- The peak RSS figure comes from a single --version run

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> | CPU | AMD Ryzen AI MAX+ 395 (32 threads) | | Memory | 62 GiB | | OS / kernel | Linux 7.1.2 (x86_64) | | Rust toolchain | stable Rust (release build, `--features tui`, stripped) | | Official CLI | `twc-cli` v2.15.2, in a clean virtualenv on Python 3.14.6 | | Sampling | 50 runs per measurement, mean reported, one warm-up discarded |
>
> — [github.com/RAprogramm/twc-rs/blob/2572e30f94b05de435eada09cebd315f7…](https://github.com/RAprogramm/twc-rs/blob/2572e30f94b05de435eada09cebd315f70bf3f88/docs/COMPARISON.md)

> | Cold start (`--version`) | **2.3 ms** | 357.3 ms | **≈155× faster** | | Cold start (`--help`) | **2.1 ms** | 347.4 ms | **≈165× faster** | | Peak memory (RSS) | **13.7 MB** | 59.2 MB | **≈4.3× less** | | On-disk size | **15 MB**, one static binary | 33 MB of packages + a Python interpreter | smaller, self-contained |
>
> — [github.com/RAprogramm/twc-rs/blob/2572e30f94b05de435eada09cebd315f7…](https://github.com/RAprogramm/twc-rs/blob/2572e30f94b05de435eada09cebd315f70bf3f88/docs/COMPARISON.md)

> | Startup metric | `--version` / `--help` (no network — pure process start) |
>
> — [github.com/RAprogramm/twc-rs/blob/2572e30f94b05de435eada09cebd315f7…](https://github.com/RAprogramm/twc-rs/blob/2572e30f94b05de435eada09cebd315f70bf3f88/docs/COMPARISON.md)

> The Python tool spends ~350 ms loading the interpreter and importing its dependency tree before any application code runs
>
> — [github.com/RAprogramm/twc-rs/blob/2572e30f94b05de435eada09cebd315f7…](https://github.com/RAprogramm/twc-rs/blob/2572e30f94b05de435eada09cebd315f70bf3f88/docs/COMPARISON.md)

> for _ in $(seq 1 "$RUNS"); do "$bin" "$@" >/dev/null 2>&1 || true; done
>
> — [github.com/RAprogramm/twc-rs/blob/2572e30f94b05de435eada09cebd315f7…](https://github.com/RAprogramm/twc-rs/blob/2572e30f94b05de435eada09cebd315f70bf3f88/benches/compare.sh)

> print(resource.getrusage(resource.RUSAGE_CHILDREN).ru_maxrss)
>
> — [github.com/RAprogramm/twc-rs/blob/2572e30f94b05de435eada09cebd315f7…](https://github.com/RAprogramm/twc-rs/blob/2572e30f94b05de435eada09cebd315f70bf3f88/benches/compare.sh)

> The single uncovered command is `server vnc`
>
> — [github.com/RAprogramm/twc-rs/blob/2572e30f94b05de435eada09cebd315f7…](https://github.com/RAprogramm/twc-rs/blob/2572e30f94b05de435eada09cebd315f70bf3f88/docs/COMPARISON.md)

</details>
