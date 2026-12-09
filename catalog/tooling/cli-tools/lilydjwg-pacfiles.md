# pacfiles (pacman -F file search via plocate indexes)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `GPL-2.0-or-later` · 🟢 active

> pacman -F replacement that answers file-ownership queries 12-32x faster using prebuilt plocate indexes.

| | |
|---|---|
| **Beats** | pacman -F / pacman -Fl (Arch Linux's file database search) |
| **Claimed result** | pacman -F vim: 4.423s, 2935 MiB vs pacfiles 0.378s, 14 MiB (CPU 1383%); pacman -Fl vim 1.260s, 821 MiB vs 0.039s, 14 MiB |
| **Workload** | Finding which packages own a file named vim across Arch, archlinuxcn and chaotic-aur repositories, and listing the files of one package |
| **Metric** | wall time, CPU and memory (shell time report) |
| **OS** | Arch Linux |
| **Last commit** | 2026-11-29 |
| **Platforms** | Arch Linux (needs pacman, libarchive and plocate) |
| **Install** | cargo install pacfiles |
| **Links** | [repository](https://github.com/lilydjwg/pacfiles) · [documentation](https://docs.rs/crate/pacfiles) · [benchmark](https://github.com/lilydjwg/pacfiles/blob/9e5ecfda880345156a4fdbddee5567f8c11fbf4e/README.md) |

## Verdict

Searching all sync repositories for 'vim' took 0.378 s against 4.423 s for pacman -F, and listing a package's files 0.039 s against 1.260 s, with 14 MiB of memory against 2935 and 821 MiB (11.7x and 32x, derived from page data). The search runs at 1383% CPU and uses more user time than pacman (5.09 s vs 3.24 s), so its wall-time win there spends many cores. Most of the work is done by plocate, which pacfiles calls on trigram indexes it builds during -Fy; that rebuild time is not measured.

**Why tier C:** First-party single time reports with output shown; the machine is not named and the database build cost is not included.

## Use it when

- Frequent 'which package owns this file' lookups on Arch Linux

## Skip it when

- You need pacman -F options outside its subset
- Systems without plocate

## How it is fast

On -Fy it unpacks pacman's .files databases once and builds a plocate trigram index per repository; queries then run plocate against those indexes instead of decompressing and scanning every package file list as pacman -F does.

## What it costs

- Extra disk space for the plocate indexes and a separate refresh step

## Problems with the evidence

- Search uses about 14 cores of CPU on the shown run
- Index rebuild after each -Fy is not timed
- Speed comes largely from plocate (C++), with pacfiles as the driver

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> pacfiles is a `pacman -F` alternative that runs blazingly fast. It achieves this by using [plocate](https://plocate.sesse.net/) databases.
>
> — [github.com/lilydjwg/pacfiles/blob/9e5ecfda880345156a4fdbddee5567f8c…](https://github.com/lilydjwg/pacfiles/blob/9e5ecfda880345156a4fdbddee5567f8c11fbf4e/README.md)

> == TIME REPORT FOR pacman -F vim ==    User: 3.24s  System: 1.17s  Total: 4.423s    CPU:  99%    Mem:    2935 MiB
>
> — [github.com/lilydjwg/pacfiles/blob/9e5ecfda880345156a4fdbddee5567f8c…](https://github.com/lilydjwg/pacfiles/blob/9e5ecfda880345156a4fdbddee5567f8c11fbf4e/README.md)

> == TIME REPORT FOR pacfiles -F vim ==    User: 5.09s  System: 0.13s  Total: 0.378s    CPU:  1383%  Mem:    14 MiB
>
> — [github.com/lilydjwg/pacfiles/blob/9e5ecfda880345156a4fdbddee5567f8c…](https://github.com/lilydjwg/pacfiles/blob/9e5ecfda880345156a4fdbddee5567f8c11fbf4e/README.md)

>    User: 0.94s  System: 0.31s  Total: 1.260s    CPU:  99%    Mem:    821 MiB
>
> — [github.com/lilydjwg/pacfiles/blob/9e5ecfda880345156a4fdbddee5567f8c…](https://github.com/lilydjwg/pacfiles/blob/9e5ecfda880345156a4fdbddee5567f8c11fbf4e/README.md)

>    User: 0.02s  System: 0.02s  Total: 0.039s    CPU:  99%    Mem:    14 MiB
>
> — [github.com/lilydjwg/pacfiles/blob/9e5ecfda880345156a4fdbddee5567f8c…](https://github.com/lilydjwg/pacfiles/blob/9e5ecfda880345156a4fdbddee5567f8c11fbf4e/README.md)

> let mut cmd = Command::new("plocate");
>
> — [github.com/lilydjwg/pacfiles/blob/9e5ecfda880345156a4fdbddee5567f8c…](https://github.com/lilydjwg/pacfiles/blob/9e5ecfda880345156a4fdbddee5567f8c11fbf4e/src/files.rs)

</details>
