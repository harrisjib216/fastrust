# faststr (cheap-to-clone immutable string)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Small vectors and strings](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Immutable string from the Volo RPC stack whose clone is an inline copy or refcount bump; it beats String::clone, a deep copy, by 5.6x on 13 bytes and thousands of times on large strings.

| | |
|---|---|
| **Beats** | String::clone (allocate, copy and free); no reference-counted alternative such as Arc<str>, bytes::Bytes or smol_str is in the benchmark |
| **Claimed result** | Clone time, M3 Max: inline "Hello, world!" FastStr 2.2332 ns vs String 12.575 ns (5.6x, derived from page data); 512B 3.8454 ns vs 37.007 ns; 65536B 3.8221 ns vs 663.75 ns; 1048576B 3.8290 ns vs 12.438 µs. AMD EPYC 7Y83: inline 4.6580 ns vs 12.929 ns (2.8x, derived from page data); 512B 4.4253 ns vs 16.094 ns; 1048576B 4.4385 ns vs 33.777 µs. Empty strings: 2.0271 vs 2.1333 ns (M3 Max) and 4.3330 vs 4.6422 ns (EPYC). |
| **Workload** | criterion loop of black_box(s.clone()) for an empty string, "Hello, world!" (static, inline and String) and strings of 512 B to 1 MiB (FastStr backed by bytes::Bytes, versus String), each clone dropped at the end of the iteration |
| **Metric** | time per clone |
| **Hardware** | Apple M3 Max; AMD EPYC 7Y83 |
| **Toolchain** | cargo bench with criterion (rustc version not stated) |
| **Measured** | 2023-12 |
| **Last commit** | 2026-02-06 |
| **Platforms** | Any Rust target with std |
| **Install** | cargo add faststr |
| **Links** | [repository](https://github.com/volo-rs/faststr) · [documentation](https://docs.rs/faststr) · [benchmark](https://github.com/volo-rs/faststr/blob/bc745f66d05b46bbc11df404292016715c8fe10b/README.md) |

## Verdict

Cloning a FastStr costs a constant 2 to 4.5 ns while String::clone grows with length, up to 12.4 µs (M3 Max) and 33.8 µs (EPYC) for 1 MiB, so the large ratios are real but measure reference counting against a deep copy; Arc<str> or Bytes would show the same shape and were not measured. The like-for-like small-string case is the 13-byte inline FastStr at 2.2 ns against 12.6 ns for String on the M3 Max, and 4.7 ns against 12.9 ns on the EPYC.

**Why tier C:** First-party criterion results with public bench code and both CPUs named, but no OS, rustc version or flags; results are from 2023.

## Use it when

- Strings read once from the network, a config or a database and then cloned into many requests, tasks or structs
- You already move bytes::Bytes around and want a UTF-8 view of it without copying

## Skip it when

- You need to mutate the string
- Arc<str> already fits: the large-string speedup is the same refcounting Arc<str> gives, and no comparison with it was published
- Clones are rare, so String's copy cost never shows up

## How it is fast

FastStr is an enum over an inline buffer, a &'static str, Arc<str>, Arc<String> and bytes::Bytes. Cloning copies the inline bytes or bumps a reference count, so cost does not depend on length, and it converts to and from Bytes without copying for network code.

## What it costs

- Immutable: changing a FastStr means building a new one
- Shared Bytes-backed strings keep the whole underlying buffer alive
- An atomic reference count on every clone and drop of a shared string, which contends across threads

## Problems with the evidence

- The baseline is String::clone, which allocates and copies; no reference-counted or small-string-optimised alternative (Arc<str>, Bytes, smol_str, compact_str) was measured
- Only clone is measured; construction, comparison, hashing and access through Deref are not
- Numbers date from 2023 with no rustc version; the M3 Max 16 KiB String row has a wide interval (338 to 365 ns)

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-08</summary>

> #### M3Max
>
> — [github.com/volo-rs/faststr/blob/bc745f66d05b46bbc11df404292016715c8…](https://github.com/volo-rs/faststr/blob/bc745f66d05b46bbc11df404292016715c8fe10b/README.md)

> empty faststr           time:   [2.0188 ns 2.0271 ns 2.0356 ns]  empty string            time:   [2.1306 ns 2.1333 ns 2.1365 ns]
>
> — [github.com/volo-rs/faststr/blob/bc745f66d05b46bbc11df404292016715c8…](https://github.com/volo-rs/faststr/blob/bc745f66d05b46bbc11df404292016715c8fe10b/README.md)

> inline faststr          time:   [2.2270 ns 2.2332 ns 2.2399 ns]  string hello world      time:   [12.553 ns 12.575 ns 12.597 ns]  512B faststr            time:   [3.8373 ns 3.8454 ns 3.8540 ns]  512B string             time:   [36.895 ns 37.007 ns 37.121 ns]
>
> — [github.com/volo-rs/faststr/blob/bc745f66d05b46bbc11df404292016715c8…](https://github.com/volo-rs/faststr/blob/bc745f66d05b46bbc11df404292016715c8fe10b/README.md)

> 16384B string           time:   [338.18 ns 352.36 ns 365.02 ns]  65536B faststr          time:   [3.8169 ns 3.8221 ns 3.8277 ns]  65536B string           time:   [662.52 ns 663.75 ns 664.96 ns]
>
> — [github.com/volo-rs/faststr/blob/bc745f66d05b46bbc11df404292016715c8…](https://github.com/volo-rs/faststr/blob/bc745f66d05b46bbc11df404292016715c8fe10b/README.md)

> 1048576B faststr        time:   [3.8235 ns 3.8290 ns 3.8348 ns]  1048576B string         time:   [12.422 µs 12.438 µs 12.453 µs]
>
> — [github.com/volo-rs/faststr/blob/bc745f66d05b46bbc11df404292016715c8…](https://github.com/volo-rs/faststr/blob/bc745f66d05b46bbc11df404292016715c8fe10b/README.md)

> #### AMD EPYC 7Y83
>
> — [github.com/volo-rs/faststr/blob/bc745f66d05b46bbc11df404292016715c8…](https://github.com/volo-rs/faststr/blob/bc745f66d05b46bbc11df404292016715c8fe10b/README.md)

> empty faststr           time:   [4.3325 ns 4.3330 ns 4.3335 ns]  empty string            time:   [4.6413 ns 4.6422 ns 4.6434 ns]
>
> — [github.com/volo-rs/faststr/blob/bc745f66d05b46bbc11df404292016715c8…](https://github.com/volo-rs/faststr/blob/bc745f66d05b46bbc11df404292016715c8fe10b/README.md)

> inline faststr          time:   [4.6567 ns 4.6580 ns 4.6593 ns]  string hello world      time:   [12.897 ns 12.929 ns 12.954 ns]  512B faststr            time:   [4.4218 ns 4.4253 ns 4.4291 ns]  512B string             time:   [16.087 ns 16.094 ns 16.105 ns]
>
> — [github.com/volo-rs/faststr/blob/bc745f66d05b46bbc11df404292016715c8…](https://github.com/volo-rs/faststr/blob/bc745f66d05b46bbc11df404292016715c8fe10b/README.md)

> 1048576B faststr        time:   [4.4275 ns 4.4385 ns 4.4494 ns]  1048576B string         time:   [32.839 µs 33.777 µs 34.554 µs]
>
> — [github.com/volo-rs/faststr/blob/bc745f66d05b46bbc11df404292016715c8…](https://github.com/volo-rs/faststr/blob/bc745f66d05b46bbc11df404292016715c8fe10b/README.md)

> c.bench_function(format!("{}B string", size).as_str(), |b| {             b.iter(|| black_box(s.clone()))
>
> — [github.com/volo-rs/faststr/blob/bc745f66d05b46bbc11df404292016715c8…](https://github.com/volo-rs/faststr/blob/bc745f66d05b46bbc11df404292016715c8fe10b/benches/faststr.rs)

> enum Repr {     Empty,     Bytes(BytesRef),     ArcStr(Arc<str>),     ArcString(Arc<String>),     StaticStr(&'static str),     Inline { len: ISize, buf: [u8; INLINE_CAP] }, }
>
> — [github.com/volo-rs/faststr/blob/bc745f66d05b46bbc11df404292016715c8…](https://github.com/volo-rs/faststr/blob/bc745f66d05b46bbc11df404292016715c8fe10b/src/lib.rs)

</details>
