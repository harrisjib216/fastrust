# cavity / cavity-cli (zero-filled file creation)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier D** (directional only) · ✅ Holds up · Open source · `Rust` · `BSD-2-Clause` · 🔴 abandoned

> mkfile(8) replacement that writes zeros in 512 KB chunks and created a 10 GB file in 20.1 s against mkfile's 38.3 s in one run on macOS.

| | |
|---|---|
| **Beats** | macOS mkfile(8) |
| **Claimed result** | Creating a 10G zero-filled file: cavity-cli 20.110 total (0.00s user, 9.92s system) vs mkfile 38.339 total (1.83s user, 31.84s system); the README calls it 2x faster. 1.9x less wall time (derived from page data). |
| **Workload** | Create a 10 GB file of zeros on a Mac SSD |
| **Metric** | wall time (s, one run) |
| **OS** | macOS |
| **Toolchain** | cargo build --release (version not stated) |
| **Measured** | 2017-11 |
| **Last commit** | 2017-11-13 |
| **Platforms** | Any platform with Rust std |
| **Install** | cargo install cavity-cli (library: cargo add cavity) |
| **Links** | [repository](https://github.com/Inner-Heaven/cavity) · [documentation](https://docs.rs/cavity) · [benchmark](https://github.com/Inner-Heaven/cavity/blob/d5f5cca05d0e62f84cc5d0e80474e05bd17b50b4/README.md) |

## Verdict

One timed run each creating a 10 GB file took 20.110 s with cavity-cli against 38.339 s with mkfile, matching the README's '2x'. The cause is independently documented: mkfile writes in 512-byte chunks and is syscall-bound on fast SSDs, and cavity writes 512 KB chunks, the buffer size at which that write-up found throughput levels off.

**Why tier D:** A single unrepeated `time` run per tool that the author calls 'very unscientific', with no machine or OS version; the mechanism is backed by an independent blog post.

## Use it when

- You create large preallocated or test files on macOS and mkfile is the bottleneck

## Skip it when

- You only need a sparse or reserved file: truncate or fallocate (or dd with a large bs) avoid writing the data at all
- On Linux, where fallocate -l is the usual tool

## How it is fast

It writes a zeroed buffer of configurable size (512 KB by default) per write call, where mkfile issues one write per 512 bytes and is limited by syscall overhead rather than the SSD.

## What it costs

- Writes real zeros rather than reserving space, so it still costs the full disk bandwidth

## Problems with the evidence

- One unrepeated run per tool; no Mac model, macOS version or disk
- The gain is from buffer size, which dd bs=512k matches; the README itself says not to credit Rust

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> The tool is 2x times faster than `mkfile(8)`. Don't think it's faster because its rust.
>
> — [github.com/Inner-Heaven/cavity/blob/d5f5cca05d0e62f84cc5d0e80474e05…](https://github.com/Inner-Heaven/cavity/blob/d5f5cca05d0e62f84cc5d0e80474e05bd17b50b4/README.md)

> Very unscientific benchmark:
>
> — [github.com/Inner-Heaven/cavity/blob/d5f5cca05d0e62f84cc5d0e80474e05…](https://github.com/Inner-Heaven/cavity/blob/d5f5cca05d0e62f84cc5d0e80474e05bd17b50b4/README.md)

> target/release/cavity-cli 10G test.wat  0.00s user 9.92s system 49% cpu 20.110 total
>
> — [github.com/Inner-Heaven/cavity/blob/d5f5cca05d0e62f84cc5d0e80474e05…](https://github.com/Inner-Heaven/cavity/blob/d5f5cca05d0e62f84cc5d0e80474e05bd17b50b4/README.md)

> mkfile 10G test2.wat  1.83s user 31.84s system 87% cpu 38.339 total
>
> — [github.com/Inner-Heaven/cavity/blob/d5f5cca05d0e62f84cc5d0e80474e05…](https://github.com/Inner-Heaven/cavity/blob/d5f5cca05d0e62f84cc5d0e80474e05bd17b50b4/README.md)

> this uses configurable chunksize and has default of 512Kb.
>
> — [github.com/Inner-Heaven/cavity/blob/d5f5cca05d0e62f84cc5d0e80474e05…](https://github.com/Inner-Heaven/cavity/blob/d5f5cca05d0e62f84cc5d0e80474e05bd17b50b4/README.md)

> If you check the mkfile source code , you will see that it writes to disk in 512 byte chunks.
>
> — [blog.metaobject.com/2017/02/mkfile8-is-severely-syscall-limited-on.…](https://blog.metaobject.com/2017/02/mkfile8-is-severely-syscall-limited-on.html)

> Upping the buffer size increases throughput until we hit 2GB/s at a 512KB buffer size.
>
> — [blog.metaobject.com/2017/02/mkfile8-is-severely-syscall-limited-on.…](https://blog.metaobject.com/2017/02/mkfile8-is-severely-syscall-limited-on.html)

</details>
