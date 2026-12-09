# dataloader-rs (PyTorch-style data loader in Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (tokio, rayon) with PyO3 bindings` · `MIT` · 🟢 active

> A PyTorch-compatible DataLoader whose workers are threads in one process; 2.4-6x faster than torch's DataLoader when item work releases the GIL, slower when it is pure Python.

| | |
|---|---|
| **Beats** | PyTorch's torch.utils.data.DataLoader (torch 2.14.1, CPU) with worker processes, each loader in its best configuration |
| **Claimed result** | Items already in memory 4.92x (3.13) and 6.02x (3.14t); local files with NumPy 1.00x and 3.52x; PNG tiles with Rust transforms 2.39x; HTTP tiles 3.15x and 2.82x; pure-Python CPU work 0.41x and 0.34x (PyTorch faster) |
| **Workload** | Whole epochs of a map-style dataset through each loader: in-memory items, 16 KB files normalised with NumPy, image augmentation, PNG decoding, HTTP fetches and pure-Python tokenisation |
| **Metric** | Median epoch time, expressed as times faster than PyTorch |
| **Hardware** | Intel Core i9-13900H laptop, loaders pinned to 4 cores (12 threads for the HTTP tiles) |
| **OS** | Linux |
| **Toolchain** | CPython 3.13 (GIL) and free-threaded 3.14t; torch 2.14.1 CPU |
| **Last commit** | 2026-11-10 |
| **Platforms** | CPython 3.11-3.15 and free-threaded 3.14t/3.15t wheels for Linux x86_64/arm64 and macOS arm64; Rust crate |
| **Install** | pip install dataloader-rs |
| **Links** | [repository](https://github.com/azhicham/dataloader-rs) · [documentation](https://pypi.org/project/dataloader-rs/) · [benchmark](https://github.com/azhicham/dataloader-rs/blob/5525f32d1732297852f109de156304cd2aeee632/BENCH.md) |

## Verdict

The comparison runs the same dataset code through both loaders on 4 pinned cores and reports the losses next to the wins: thread workers beat PyTorch's processes wherever the work leaves the interpreter (loader overhead, NumPy on free-threaded CPython, image decoding, network I/O), and PyTorch is 2.4-2.9x faster when __getitem__ is pure Python. One mismatch: the README's '4.9 to 6.6 times' for loader overhead is above the 4.92x and 6.02x in BENCH.md and its data file.

**Why tier C:** First-party, with the benchmark scripts, raw results, CPU, core pinning and Python/torch versions published; rustc version and build flags are not stated.

## Use it when

- Datasets whose __getitem__ is I/O, NumPy or image decoding
- Network-backed datasets that need many requests in flight
- Free-threaded CPython builds

## Skip it when

- __getitem__ spends its time in pure Python on a GIL build: PyTorch worker processes are 2.4x faster
- Threads sharing one Python dict or list on 3.14t, unless each gets its own copy

## How it is fast

Batches are assembled by Rust worker threads instead of forked Python processes, so there is no pickling or inter-process transfer, fetches run on a tokio runtime with many requests in flight, and optional Rust image transforms skip the interpreter entirely.

## What it costs

- Threads share one interpreter, so pure-Python item code does not scale on GIL builds
- A separate dependency alongside torch rather than part of it

## Problems with the evidence

- README headline '4.9 to 6.6 times' exceeds the 6.02x in the published data
- One laptop, 4 pinned cores; numbers change with the allocator settings the page describes

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> All numbers come from one Intel Core i9-13900H laptop running Linux, with the loaders pinned to 4 cores
>
> — [github.com/azhicham/dataloader-rs/blob/5525f32d1732297852f109de1563…](https://github.com/azhicham/dataloader-rs/blob/5525f32d1732297852f109de156304cd2aeee632/BENCH.md)

> on CPython 3.13 with the GIL and free-threaded CPython 3.14t
>
> — [github.com/azhicham/dataloader-rs/blob/5525f32d1732297852f109de1563…](https://github.com/azhicham/dataloader-rs/blob/5525f32d1732297852f109de156304cd2aeee632/BENCH.md)

> | Items already in memory | returns its index: the loader's own cost | 4.92× | 6.02× |
>
> — [github.com/azhicham/dataloader-rs/blob/5525f32d1732297852f109de1563…](https://github.com/azhicham/dataloader-rs/blob/5525f32d1732297852f109de156304cd2aeee632/BENCH.md)

> | Local files, NumPy | reads a 16 KB file, normalises it to float32 | 1.00× | 3.52× |
>
> — [github.com/azhicham/dataloader-rs/blob/5525f32d1732297852f109de1563…](https://github.com/azhicham/dataloader-rs/blob/5525f32d1732297852f109de156304cd2aeee632/BENCH.md)

> | PNG tiles, Rust transforms | decodes, pads and normalises a 224×224 PNG | 2.39× | not measured |
>
> — [github.com/azhicham/dataloader-rs/blob/5525f32d1732297852f109de1563…](https://github.com/azhicham/dataloader-rs/blob/5525f32d1732297852f109de156304cd2aeee632/BENCH.md)

> | HTTP tiles, HttpDataset | fetches 64 KiB from a server answering after 10 ms | 3.15× | 2.82× |
>
> — [github.com/azhicham/dataloader-rs/blob/5525f32d1732297852f109de1563…](https://github.com/azhicham/dataloader-rs/blob/5525f32d1732297852f109de156304cd2aeee632/BENCH.md)

> | Pure-Python CPU work | tokenises text with a shared Python dictionary | 0.41× | 0.34× |
>
> — [github.com/azhicham/dataloader-rs/blob/5525f32d1732297852f109de1563…](https://github.com/azhicham/dataloader-rs/blob/5525f32d1732297852f109de156304cd2aeee632/BENCH.md)

> Against PyTorch's `DataLoader` on 4 cores, the Python package is 4.9 to 6.6 times faster on the loader's own overhead
>
> — [github.com/azhicham/dataloader-rs/blob/5525f32d1732297852f109de1563…](https://github.com/azhicham/dataloader-rs/blob/5525f32d1732297852f109de156304cd2aeee632/README.md)

> Medians of whole epochs, Intel Core i9-13900H laptop, torch 2.14.1 (CPU).
>
> — [github.com/azhicham/dataloader-rs/blob/5525f32d1732297852f109de1563…](https://github.com/azhicham/dataloader-rs/blob/5525f32d1732297852f109de156304cd2aeee632/bench/results/summary.json)

</details>
