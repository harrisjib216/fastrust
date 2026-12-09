# std::io::copy offloaded to copy_file_range, sendfile and splice on Linux (Rust 1.50)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Files and directories](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Ships with Rust · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Since Rust 1.50, io::copy between std file descriptors on Linux uses copy_file_range, sendfile or splice: 1.4-5.8x faster on 128 KiB copies in its PR.

| | |
|---|---|
| **Beats** | std::io::copy before Rust 1.50 on Linux: a loop that read into an 8 KiB stack buffer and wrote each chunk out with write_all |
| **Claimed result** | 128 KiB per call: file to file 14,745 ns vs 21,002 ns on ext4 (8889 vs 6240 MB/s) and 6,128 ns vs 35,704 ns on btrfs (21389 vs 3671 MB/s); file to TCP socket 13,767 ns vs 57,002 ns (9520 vs 2299 MB/s); socket to pipe to socket 26,471 ns vs 142,640 ns (4951 vs 918 MB/s). |
| **Workload** | libstd's io::copy benches: copying a 128 KiB file to another file (on ext4 and on btrfs), to a localhost TCP socket, and from a socket through a pipe to a socket; libtest #[bench] loops. |
| **Metric** | time per 128 KiB copy; throughput (MB/s) |
| **Hardware** | not stated |
| **OS** | Linux (kernel version not stated); ext4 and btrfs |
| **Toolchain** | Nightly std with and without PR #75272 (2020) |
| **Measured** | 2020-11 |
| **Platforms** | Linux and Android only; other targets keep the read/write loop |
| **Install** | built into std since 1.50 (Linux) |
| **Links** | [documentation](https://doc.rust-lang.org/std/io/fn.copy.html) · [benchmark](https://github.com/rust-lang/rust/pull/75272) |

## Verdict

The pull request's in-tree benchmarks copied 128 KiB through io::copy 1.4x faster file-to-file on ext4, 5.8x faster on btrfs (where copy_file_range makes a reflink instead of copying), 4.1x faster file-to-TCP-socket and 5.4x faster socket-to-pipe-to-socket (derived from page data). The specialization still applies to File, TcpStream, UnixStream, pipes, stdio and std's wrappers around them, so io::copy between those types is the fast path by default.

**Why tier C:** The author's own measurements with std's in-tree benchmarks; filesystems are named, but the machine, kernel version and toolchain are not stated.

## Use it when

- Copying between files, sockets and pipes with std::io::copy on Linux; it is automatic for std types
- File copies on btrfs, XFS with reflink, or other copy-on-write filesystems, where copy_file_range can share extents instead of copying

## Skip it when

- Your reader or writer is a custom type (a progress-reporting wrapper, a compression stream, an async type); the specialization does not see through it and the plain loop runs
- Many small copies under the default 8 KiB buffer size, which can cost more syscalls than the plain loop

## How it is fast

io::copy is specialized for std-owned types: it unwraps File, TcpStream, UnixStream, pipes, stdin/stdout locks and BufReader, BufWriter and Take wrappers to their file descriptors, flushes any buffered bytes, then lets the kernel move the data. It tries copy_file_range (which can make a reflink on copy-on-write filesystems such as btrfs), then sendfile, then splice, and falls back to the read/write loop if none works. Fewer syscalls move more bytes each, and data need not pass through a user-space buffer.

## What it costs

- Adding any user-defined wrapper around a File or socket silently drops back to the read/write loop, a performance cliff the std source itself warns about

## Problems with the evidence

- One run per case on an unstated machine and kernel in 2020; the btrfs result reflects a reflink, which copies no data
- The code's own notes say copies smaller than the default buffer can make more syscalls than the naive loop, especially on older kernels
- Linux and Android only

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-08</summary>

> test io::tests::bench_file_to_file_copy         ... bench:      21,002 ns/iter (+/- 750) = 6240 MB/s    [ext4]
>
> — [github.com/rust-lang/rust/pull/75272](https://github.com/rust-lang/rust/pull/75272)

> test io::tests::bench_file_to_file_copy         ... bench:      35,704 ns/iter (+/- 1,108) = 3671 MB/s  [btrfs]
>
> — [github.com/rust-lang/rust/pull/75272](https://github.com/rust-lang/rust/pull/75272)

> test io::tests::bench_file_to_socket_copy       ... bench:      57,002 ns/iter (+/- 4,205) = 2299 MB/s
>
> — [github.com/rust-lang/rust/pull/75272](https://github.com/rust-lang/rust/pull/75272)

> test io::tests::bench_socket_pipe_socket_copy   ... bench:     142,640 ns/iter (+/- 77,851) = 918 MB/s
>
> — [github.com/rust-lang/rust/pull/75272](https://github.com/rust-lang/rust/pull/75272)

> test io::tests::bench_file_to_file_copy         ... bench:      14,745 ns/iter (+/- 519) = 8889 MB/s    [ext4]
>
> — [github.com/rust-lang/rust/pull/75272](https://github.com/rust-lang/rust/pull/75272)

> test io::tests::bench_file_to_file_copy         ... bench:       6,128 ns/iter (+/- 227) = 21389 MB/s   [btrfs]
>
> — [github.com/rust-lang/rust/pull/75272](https://github.com/rust-lang/rust/pull/75272)

> test io::tests::bench_file_to_socket_copy       ... bench:      13,767 ns/iter (+/- 3,767) = 9520 MB/s
>
> — [github.com/rust-lang/rust/pull/75272](https://github.com/rust-lang/rust/pull/75272)

> test io::tests::bench_socket_pipe_socket_copy   ... bench:      26,471 ns/iter (+/- 6,412) = 4951 MB/s
>
> — [github.com/rust-lang/rust/pull/75272](https://github.com/rust-lang/rust/pull/75272)

> There is a bit of optimization potential around the syscall count. Right now it may end up doing more syscalls than the naive copy loop when doing short (<8KiB) copies between file descriptors.
>
> — [github.com/rust-lang/rust/pull/75272](https://github.com/rust-lang/rust/pull/75272)

> let mut buf = MaybeUninit::<[u8; super::DEFAULT_BUF_SIZE]>::uninit();
>
> — [github.com/rust-lang/rust/blob/e1884a8e3c3e813aada8254edfa120e85bf5…](https://github.com/rust-lang/rust/blob/e1884a8e3c3e813aada8254edfa120e85bf5ffca/library/std/src/io/util.rs)

> pub const DEFAULT_BUF_SIZE: usize = 8 * 1024;
>
> — [github.com/rust-lang/rust/blob/e1884a8e3c3e813aada8254edfa120e85bf5…](https://github.com/rust-lang/rust/blob/e1884a8e3c3e813aada8254edfa120e85bf5ffca/library/std/src/sys_common/io.rs)

> const BYTES: usize = 128 * 1024;
>
> — [github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2…](https://github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2e0e4/library/std/src/sys/io/kernel_copy/linux/tests.rs)

> `copy_file_range` creates reflink copies on CoW filesystems, thus moving less data and //!   consuming less disk space
>
> — [github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2…](https://github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2e0e4/library/std/src/sys/io/kernel_copy/linux.rs)

> optimizations only apply to std types. If a user adds a custom wrapper type, e.g. to report //!   progress, they can hit a performance cliff.
>
> — [github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2…](https://github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2e0e4/library/std/src/sys/io/kernel_copy/linux.rs)

> copy operations smaller than the default buffer size can under some circumstances, especially //!   on older kernels, incur more syscalls than the naive approach would.
>
> — [github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2…](https://github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2e0e4/library/std/src/sys/io/kernel_copy/linux.rs)

</details>
