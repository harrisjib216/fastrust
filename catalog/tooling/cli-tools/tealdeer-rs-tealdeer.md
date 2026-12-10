# tealdeer (tldr client)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> A tldr client in Rust; its 2021 benchmark printed a page in 13.2 ms against 407.1 ms for the official Node.js client, but it wasn't the fastest client and the table has since been withdrawn as stale.

| | |
|---|---|
| **Beats** | tldr-node-client, the reference tldr client from the tldr-pages project (npm install tldr, run under Node.js), with the Python client and four other clients in the same table |
| **Claimed result** | hyperfine mean time to print the tar page with a cold disk cache, 50 runs, 17.10.2021: tealdeer 13.2 ms (deviation 0.5) vs tldr-node-client 407.1 ms (12.9) and tldr-python-client 87.0 ms (2.4); also outfieldr (Zig) 9.1 ms, fast-tldr 17.0 ms, tldr-hs 25.1 ms, tldr-bash 30.0 ms. tealdeer about 31x faster than the Node.js client, 6.6x faster than the Python client and 1.45x slower than outfieldr (derived from page data) |
| **Workload** | Each client, built from source in a multi-stage Docker image, prints the tldr page for tar from its own pre-populated cache. hyperfine runs each command 10 times to warm up and then 50 times, running sync and dropping the kernel page cache before every run, so each timing includes reading the binary or interpreter and the page from disk. |
| **Metric** | time |
| **OS** | Linux, ubuntu:latest Docker image (October 2021), run with --privileged |
| **Toolchain** | cargo build --release of tealdeer's main branch in the rust:latest Docker image; rustc version not stated. Node.js client from node:slim; Python client installed with pip into a venv and started through a bash wrapper |
| **Measured** | 2021-10-17 |
| **Last commit** | 2026-12-05 |
| **Platforms** | Linux, macOS and Windows (static binaries on the releases page) |
| **Install** | cargo install tealdeer (the binary is called tldr), or a release binary or distribution package |
| **Links** | [repository](https://github.com/tealdeer-rs/tealdeer) · [documentation](https://docs.tealdeer.org) · [benchmark](https://github.com/tealdeer-rs/tealdeer/blob/5d202fca816f6e4de2dcf6e708ef23101ed9dcb6/README.md) |

## Verdict

In the October 2021 run tealdeer printed a page from a cold disk cache in 13.2 ms against 407.1 ms for the Node.js client and 87.0 ms for the Python client, about 31x and 6.6x faster (derived from page data), a gap that is mostly interpreter startup. But it was not the fastest client (the Zig outfieldr took 9.1 ms), and the maintainers deleted the table from the README in August 2026 because it was out of date and nobody was rerunning it.

**Why tier C:** First-party; the Dockerfile that builds every client from source and the hyperfine command (10 warmups, 50 runs, caches dropped before each run) are public, but the machine, the rustc version and the client versions are not recorded, and the clients were built from whatever their default branches held in 2021.

## Use it when

- You call tldr often from the shell and want the answer without a Node.js or Python startup
- You want a tldr client as one static binary with no runtime installed

## Skip it when

- You need current numbers: the only published comparison is from October 2021 and has been removed by the maintainers
- Raw speed is the only criterion: outfieldr (Zig) beat it in the same table, and every compiled client was within about 20 ms of it

## How it is fast

A single native binary that reads the page from a local cache and highlights it, with no interpreter to start: the Node.js and Python clients spend most of their time launching the runtime and loading modules before they read the page, which is why the gap is largest against them and small against the other compiled clients.

## What it costs

- Implements the tldr client specification rather than the Node.js client's full command-line interface; the README no longer lists matching it as a goal
- The cache must be updated explicitly (tldr --update) or by its auto-update setting, as with other offline clients

## Problems with the evidence

- Measured in October 2021; the maintainers removed the table in August 2026 with the commit message 'the benchmark is out of date and no one is working on updating it'
- The hyperfine command also lists the C client (tldr-c), but it has no row in the published table
- The Python client is started through a bash script that sources the venv's activate script, so bash startup is inside its timing
- No hardware, rustc, Node.js or Python versions recorded; each client was built from its default branch at the time
- Every client is measured by printing one short page, so the timings are process startup plus one small file read, not throughput
- Two competing clients have since measured tealdeer independently with hyperfine, neither against the Node.js client: tldrx's October 2022 run on a 2-core GitHub Actions machine put tealdeer at 32.9 ms against 76.8 ms for the official C client (about 2.3x faster, derived from page data) but behind outfieldr's 23.0 ms, and a 2026 run by the author of a tiny C client (slotThe/tldr on Codeberg, hardware not stated) timed tealdeer at 1.1 ms, 5.15x slower than that client's 206.3 µs static build, so tealdeer is fast next to interpreted clients but not the fastest native one.

## Evidence

<details>
<summary>18 quotes from the sources, checked 2026-12-10</summary>

> We put together a (more or less) reproducible benchmark that compiles a handful of clients from source and measures the execution times on a cold disk cache.
>
> — [github.com/tealdeer-rs/tealdeer/blob/5d202fca816f6e4de2dcf6e708ef23…](https://github.com/tealdeer-rs/tealdeer/blob/5d202fca816f6e4de2dcf6e708ef23101ed9dcb6/README.md)

> | Client (50 runs, 17.10.2021)      | Programming Language | Mean in ms | Deviation in ms | Comments                |
>
> — [github.com/tealdeer-rs/tealdeer/blob/5d202fca816f6e4de2dcf6e708ef23…](https://github.com/tealdeer-rs/tealdeer/blob/5d202fca816f6e4de2dcf6e708ef23101ed9dcb6/README.md)

> | [`outfieldr`][outfieldr-gh]       | Zig                  | 9.1        | 0.5             | no user configuration   | | `tealdeer`                        | Rust                 | 13.2       | 0.5             |                         | | [`fast-tldr`][fast-tldr-gh]       | Haskell              | 17.0       | 0.6             | no example highlighting | | [`tldr-hs`][hs-gh]                | Haskell …
>
> — [github.com/tealdeer-rs/tealdeer/blob/5d202fca816f6e4de2dcf6e708ef23…](https://github.com/tealdeer-rs/tealdeer/blob/5d202fca816f6e4de2dcf6e708ef23101ed9dcb6/README.md)

> As you can see, `tealdeer` is one of the fastest of the tested clients.
>
> — [github.com/tealdeer-rs/tealdeer/blob/5d202fca816f6e4de2dcf6e708ef23…](https://github.com/tealdeer-rs/tealdeer/blob/5d202fca816f6e4de2dcf6e708ef23101ed9dcb6/README.md)

> --warmup 10 \         --runs 50 \         --prepare 'sync; echo 3 | tee /proc/sys/vm/drop_caches' \
>
> — [github.com/tealdeer-rs/tealdeer/blob/5d202fca816f6e4de2dcf6e708ef23…](https://github.com/tealdeer-rs/tealdeer/blob/5d202fca816f6e4de2dcf6e708ef23101ed9dcb6/benchmarks/Dockerfile)

> ENV PAGE="tar"
>
> — [github.com/tealdeer-rs/tealdeer/blob/5d202fca816f6e4de2dcf6e708ef23…](https://github.com/tealdeer-rs/tealdeer/blob/5d202fca816f6e4de2dcf6e708ef23101ed9dcb6/benchmarks/Dockerfile)

> RUN npm install tldr \
>
> — [github.com/tealdeer-rs/tealdeer/blob/5d202fca816f6e4de2dcf6e708ef23…](https://github.com/tealdeer-rs/tealdeer/blob/5d202fca816f6e4de2dcf6e708ef23101ed9dcb6/benchmarks/Dockerfile)

> "TLDR_CACHE_DIR=/caches/tldr-c ./tldr-c $PAGE" \
>
> — [github.com/tealdeer-rs/tealdeer/blob/5d202fca816f6e4de2dcf6e708ef23…](https://github.com/tealdeer-rs/tealdeer/blob/5d202fca816f6e4de2dcf6e708ef23101ed9dcb6/benchmarks/Dockerfile)

> echo 'source tldr-python/bin/activate; tldr $@' >> tldr-python.bash
>
> — [github.com/tealdeer-rs/tealdeer/blob/5d202fca816f6e4de2dcf6e708ef23…](https://github.com/tealdeer-rs/tealdeer/blob/5d202fca816f6e4de2dcf6e708ef23101ed9dcb6/benchmarks/Dockerfile)

> A very fast implementation of [tldr](https://github.com/tldr-pages/tldr) in Rust: Simplified, example based and community-driven man pages.
>
> — [github.com/tealdeer-rs/tealdeer/blob/05ffe102208d05d93361bebd17177f…](https://github.com/tealdeer-rs/tealdeer/blob/05ffe102208d05d93361bebd17177f5d5500f368/README.md)

> Benchmarked in a Docker container(Dockerfile) on a GitHub Acions machine([2C-7GB-SSD])
>
> — [docs.rs/crate/tldrx/0.2.0/source/README.md](https://docs.rs/crate/tldrx/0.2.0/source/README.md)

> | Client [2022-10-05]
>
> — [docs.rs/crate/tldrx/0.2.0/source/README.md](https://docs.rs/crate/tldrx/0.2.0/source/README.md)

> | [outfieldr](https://gitlab.com/ve-nt/outfieldr)              | `-Drelease-safe` | 23.0 ± 2.6 |     18.5 |     36.6 |        1.00 |
>
> — [docs.rs/crate/tldrx/0.2.0/source/README.md](https://docs.rs/crate/tldrx/0.2.0/source/README.md)

> | [tealdeer](https://github.com/dbrgn/tealdeer)                | `--release`      | 32.9 ± 3.5 |     27.3 |     45.4 | 1.43 ± 0.22 |
>
> — [docs.rs/crate/tldrx/0.2.0/source/README.md](https://docs.rs/crate/tldrx/0.2.0/source/README.md)

> | [tldr c client](https://github.com/tldr-pages/tldr-c-client) | `-O3`            | 76.8 ± 5.8 |     63.8 |    106.4 | 3.34 ± 0.45 |
>
> — [docs.rs/crate/tldrx/0.2.0/source/README.md](https://docs.rs/crate/tldrx/0.2.0/source/README.md)

> Benchmark 1: ./result/bin/tldr tar   Time (mean ± σ):     206.3 µs ±  78.1 µs
>
> — [codeberg.org/slotThe/tldr/raw/commit/623deb1c876c2528daa5053aee47ee…](https://codeberg.org/slotThe/tldr/raw/commit/623deb1c876c2528daa5053aee47eebd86f33c76/README.md)

> Benchmark 4: ./tealdeer/target/release/tldr tar   Time (mean ± σ):       1.1 ms ±   0.2 ms
>
> — [codeberg.org/slotThe/tldr/raw/commit/623deb1c876c2528daa5053aee47ee…](https://codeberg.org/slotThe/tldr/raw/commit/623deb1c876c2528daa5053aee47eebd86f33c76/README.md)

> 5.15 ± 2.26 times faster than ./tealdeer/target/release/tldr tar
>
> — [codeberg.org/slotThe/tldr/raw/commit/623deb1c876c2528daa5053aee47ee…](https://codeberg.org/slotThe/tldr/raw/commit/623deb1c876c2528daa5053aee47eebd86f33c76/README.md)

</details>
