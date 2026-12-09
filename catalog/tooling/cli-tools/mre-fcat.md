# fcat (fastcat, cat with splice)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `MIT OR Apache-2.0` · 🔴 abandoned

> A 2018 Rust cat built on Linux splice(2) that piped a cached file 3.1x faster than GNU cat at the time; GNU cat gained zero-copy I/O in coreutils 9.11 and fcat is now deprecated.

| | |
|---|---|
| **Beats** | GNU cat as shipped in 2018 (coreutils version not stated) |
| **Claimed result** | Warm-cache 2 GB file piped through pv -r to /dev/null, averaged over five runs: fcat 5.90GiB/s vs system (GNU) cat 1.90GiB/s; the post calls it over three times as fast as system cat. A naive Ruby cat managed 196MiB/s and an IO.copy_stream version 1.81GiB/s. Since then GNU coreutils 9.11 announced cat and yes use zero-copy I/O on Linux (up to 15x faster), with cat's throughput improved 6x from 12.9GiB/s to 81.8GiB/s on a Power10 system. |
| **Workload** | Concatenating one 2 GB random file, already in the page cache, into a pipe read by pv |
| **Metric** | throughput |
| **OS** | Linux (splice is Linux-only) |
| **Measured** | 2018-07-31 |
| **Last commit** | 2026-07-20 |
| **Platforms** | Linux only |
| **Install** | cargo install fcat (deprecated by its author) |
| **Links** | [repository](https://github.com/mre/fcat) · [documentation](https://docs.rs/crate/fcat/latest) · [benchmark](https://endler.dev/2018/fastcat/) |

## Verdict

In 2018 fcat's splice(2) loop measured 5.90 GiB/s against 1.90 GiB/s for the system cat (about 3.1x) when piping a cached 2 GB file through pv. The default has since caught up: GNU coreutils 9.11 (April 2026) made cat use zero-copy I/O on Linux, and fcat's own README now deprecates the project and points to GNU cat or uutils cat instead.

**Why tier C:** First-party pv measurements averaged over five runs, with the code public, but no machine, kernel, coreutils or rustc version stated.

## Use it when

- Only to study a minimal splice(2) example; on a current system use GNU coreutils 9.11+ or uutils cat

## Skip it when

- Any current Linux with coreutils 9.11 or later, whose cat already uses zero-copy I/O
- Non-Linux systems: it only works on Linux
- Appending to a file opened in append mode (fcat /dev/zero >> file fails with EINVAL)

## How it is fast

It moves data from the input file into a pipe and on to stdout with splice(2), so the kernel remaps or copies pages without ever bringing the bytes into user space, instead of read/write through a user buffer.

## What it costs

- No cat options (-n, -A and so on)
- Linux-only

## Problems with the evidence

- Measured only with output going into a pipe (pv), the case splice suits best; no machine, kernel or coreutils version stated
- Single benchmark of one cached 2 GB file
- The default has caught up: GNU coreutils 9.11 cat uses zero-copy I/O on Linux, and the README marks fcat deprecated

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> I quickly created a random 2 GB file for the benchmark.
>
> — [endler.dev/2018/fastcat/](https://endler.dev/2018/fastcat/)

> All tests are averaged over five runs on a warm cache (file in memory).
>
> — [endler.dev/2018/fastcat/](https://endler.dev/2018/fastcat/)

> > ./rubycat myfile | pv -r > /dev/null [196MiB/s]
>
> — [endler.dev/2018/fastcat/](https://endler.dev/2018/fastcat/)

> cat myfile | pv -r > /dev/null [1.90GiB/s]
>
> — [endler.dev/2018/fastcat/](https://endler.dev/2018/fastcat/)

> rubycat myfile | pv -r > /dev/null [1.81GiB/s]
>
> — [endler.dev/2018/fastcat/](https://endler.dev/2018/fastcat/)

> fcat myfile | pv -r > /dev/null [5.90GiB/s]
>
> — [endler.dev/2018/fastcat/](https://endler.dev/2018/fastcat/)

> Holy guacamole. That’s over three times as fast as system cat.
>
> — [endler.dev/2018/fastcat/](https://endler.dev/2018/fastcat/)

> > This project is no longer obsolete. > Consider using uutils/cat or GNU coreutils, which now both support `splice` too.
>
> — [github.com/mre/fcat/blob/fe216575a9889941ed012e2993b6a6fa66a1cb09/R…](https://github.com/mre/fcat/blob/fe216575a9889941ed012e2993b6a6fa66a1cb09/README.md)

> * GNU coreutils 9.11 started using `splice` at `cat` (https://savannah.gnu.org/news/?id=10884).
>
> — [github.com/mre/fcat/blob/fe216575a9889941ed012e2993b6a6fa66a1cb09/R…](https://github.com/mre/fcat/blob/fe216575a9889941ed012e2993b6a6fa66a1cb09/README.md)

> - cat(1) and yes(1) use zero-copy I/O on Linux (up to 15x faster)
>
> — [savannah.gnu.org/news/?id=10884](https://savannah.gnu.org/news/?id=10884)

> 'cat' now uses zero-copy I/O on Linux when appropriate, to improve throughput.   E.g., throughput improved 6x from 12.9GiB/s to 81.8GiB/s on a Power10 system.
>
> — [savannah.gnu.org/news/?id=10884](https://savannah.gnu.org/news/?id=10884)

</details>
