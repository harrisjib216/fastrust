# trashy (command-line trash manager)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT/Apache-2.0` · 🟡 stale

> rm-style CLI that moves files to the system trash on Linux and Windows; 13x faster than trash-cli when called once per file, 2.2x faster at listing.

| | |
|---|---|
| **Beats** | trash-cli (Python: trash-put, trash-list) |
| **Claimed result** | Trashing each file of rust's compiler/ directory (about 2000 files), one process per file: trash-put 65.849 s vs trashy put 4.822 s ("about 13 times faster"). Listing the trash: trash-list 383.7 ms vs trashy list 178.3 ms ("faster by more than 2 times"). |
| **Workload** | fd -t f --threads 1 -x <tool> put over the rust compiler/ source directory (about 2000 files), then listing the trashed items |
| **Metric** | time (hyperfine; one run for put, mean of 10 to 16 runs for list) |
| **OS** | Linux (freedesktop trash; the benchmark machine is not stated) |
| **Measured** | 2022-08 |
| **Last commit** | 2024-01-18 |
| **Platforms** | Linux and Windows (not macOS) |
| **Install** | cargo install trashy |
| **Links** | [repository](https://github.com/oberblastmeister/trashy) · [documentation](https://crates.io/crates/trashy) · [benchmark](https://github.com/oberblastmeister/trashy/blob/7c48827e55bca5a3188d3de44afda3028837b34b/README.md) |

## Verdict

The numbers are as published, 4.822 s against trash-cli's 65.849 s to trash about 2000 files and 178.3 ms against 383.7 ms to list them, but the 13x figure comes from launching one process per file (fd -x), so it measures Python interpreter start-up 2000 times; trash-put accepts many files per call, which the benchmark does not try. Listing, a single invocation, is 2.2x faster.

**Why tier C:** First-party hyperfine runs with the exact commands and the input (the rust compiler/ directory) stated, but a single run for the put case and no hardware, OS or versions.

## Use it when

- Scripts call the trash command once per file, for example from find -exec or fd -x
- You want one trash tool on both Linux and Windows

## Skip it when

- You are on macOS, which it does not support
- You already batch many files into one trash-put call, where start-up cost is paid once and the gap was not measured

## How it is fast

A native binary with almost no start-up cost, where trash-cli pays for a Python interpreter launch and imports on every call; the trash operations themselves go through the trash-rs crate.

## What it costs

- Last release (2.0.0) in September 2022
- Trash format handling comes from the trash crate, so platform quirks follow that crate rather than trash-cli's long-tested Python code

## Problems with the evidence

- The 13x put result is one run of 2000 separate process launches; it measures start-up time more than trashing
- No hardware, OS, trash-cli or trashy version given; the benchmark dates from August 2022

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> These benchmarks are run on the rust compiler source in the `compiler/` directory. The directory has about 2000 files.
>
> — [github.com/oberblastmeister/trashy/blob/7c48827e55bca5a3188d3de44af…](https://github.com/oberblastmeister/trashy/blob/7c48827e55bca5a3188d3de44afda3028837b34b/README.md)

> hyperfine -M 1 'fd -t f --threads 1 -x trash-put'
>
> — [github.com/oberblastmeister/trashy/blob/7c48827e55bca5a3188d3de44af…](https://github.com/oberblastmeister/trashy/blob/7c48827e55bca5a3188d3de44afda3028837b34b/README.md)

> Time (abs ≡):        65.849 s               [User: 54.383 s, System: 11.370 s]
>
> — [github.com/oberblastmeister/trashy/blob/7c48827e55bca5a3188d3de44af…](https://github.com/oberblastmeister/trashy/blob/7c48827e55bca5a3188d3de44afda3028837b34b/README.md)

> Time (abs ≡):         4.822 s               [User: 2.014 s, System: 2.918 s]
>
> — [github.com/oberblastmeister/trashy/blob/7c48827e55bca5a3188d3de44af…](https://github.com/oberblastmeister/trashy/blob/7c48827e55bca5a3188d3de44afda3028837b34b/README.md)

> `trashy` has practically zero startup time, while `trash-cli` has a large startup time because it is written in python. This difference in startup time causes massive speed differences when used in scripts. The benchmark shows that `trashy` is about 13 times faster!
>
> — [github.com/oberblastmeister/trashy/blob/7c48827e55bca5a3188d3de44af…](https://github.com/oberblastmeister/trashy/blob/7c48827e55bca5a3188d3de44afda3028837b34b/README.md)

> Time (mean ± σ):     383.7 ms ±  10.5 ms    [User: 321.8 ms, System: 59.4 ms]
>
> — [github.com/oberblastmeister/trashy/blob/7c48827e55bca5a3188d3de44af…](https://github.com/oberblastmeister/trashy/blob/7c48827e55bca5a3188d3de44afda3028837b34b/README.md)

> Time (mean ± σ):     178.3 ms ±   1.9 ms    [User: 135.7 ms, System: 40.4 ms]
>
> — [github.com/oberblastmeister/trashy/blob/7c48827e55bca5a3188d3de44af…](https://github.com/oberblastmeister/trashy/blob/7c48827e55bca5a3188d3de44afda3028837b34b/README.md)

> `trashy` is faster by more than 2 times.
>
> — [github.com/oberblastmeister/trashy/blob/7c48827e55bca5a3188d3de44af…](https://github.com/oberblastmeister/trashy/blob/7c48827e55bca5a3188d3de44afda3028837b34b/README.md)

> No, see this [issue](https://github.com/Byron/trash-rs/issues/8)
>
> — [github.com/oberblastmeister/trashy/blob/7c48827e55bca5a3188d3de44af…](https://github.com/oberblastmeister/trashy/blob/7c48827e55bca5a3188d3de44afda3028837b34b/README.md)

> It is similar to trash-cli but has more options and is faster.
>
> — [users.rust-lang.org/t/announcing-trashy-a-cli-trash-manager/79575](https://users.rust-lang.org/t/announcing-trashy-a-cli-trash-manager/79575)

</details>
