# std str::find(char) and [u8]::contains via memchr (Rust 1.24)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [String and byte search](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Ships with Rust · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Since Rust 1.24, str::find(char) and [u8]::contains scan with core's word-at-a-time memchr; claimed 10x and 3x faster, with no benchmark published.

| | |
|---|---|
| **Beats** | str::find with a char pattern before Rust 1.24, which walked the haystack with char_indices and compared one decoded char at a time, and [u8]::contains, which compared one byte at a time with iter().any |
| **Claimed result** | str::find::<char>: should lead to a 10x improvement in performance in the majority of cases; [u8]::contains: a 3x speed improvement; no measurements published |
| **Workload** | Not stated: no haystack, needle, match frequency or benchmark accompanies the claim |
| **Metric** | time |
| **Measured** | 2017-12 |
| **Platforms** | All targets (portable code, no SIMD intrinsics) |
| **Install** | built into std since 1.24 |
| **Links** | [documentation](https://blog.rust-lang.org/2018/02/15/Rust-1.24/) · [benchmark](https://github.com/rust-lang/rust/blob/30119d71a057502ea1764176bd2c104679e80f2f/RELEASES.md) |

## Verdict

Rust 1.24's release notes say memchr makes str::find::<char> about 10x faster in the majority of cases and [u8]::contains 3x faster, but neither the notes, the release post nor the PR descriptions recorded in the merge commits give a benchmark, haystack, match rate or machine. The memchr core uses is a portable word-at-a-time scan with a byte loop for short haystacks, and the memchr crate's own data shows that kind of scan winning big only when the byte is rare and losing to a plain byte loop when it is common, so the gain depends on the input more than the notes say.

**Why tier C:** The change's author and the Rust release notes state 10x and 3x with no published benchmark, workload or hardware; the PR adds tests but no benchmarks.

## Use it when

- Already on by default for str::find, contains, split and friends with a char pattern, and for [u8]::contains; no code change needed
- Long haystacks where the char is rare, which is where a word-at-a-time scan pulls ahead of a byte loop

## Skip it when

- Hot single-byte searches over large buffers: the memchr crate's SIMD memchr was about 6x faster than its own word-at-a-time fallback on a rare byte in a 595 KB haystack (derived from page data)
- Searching for a char whose last UTF-8 byte is common in the text, such as a CJK char in CJK text, where most memchr hits are false candidates

## How it is fast

Instead of decoding the haystack one char at a time, the char searcher runs memchr for the last byte of the needle's UTF-8 encoding and then checks whether the bytes before it complete the char. core's memchr compares two usize words per step against the byte repeated across a word, using a bit trick that detects a zero byte, so it tests 16 bytes per iteration on 64-bit targets; haystacks under two words use a plain byte loop. [u8]::contains (and any one-byte type) calls the same memchr.

## What it costs

- Short haystacks (under 16 bytes on 64-bit targets) still use a byte loop
- For non-ASCII needles, memchr finds the needle's last byte, so text full of that byte produces many false candidates to check

## Problems with the evidence

- No benchmark is published: the release notes, the 1.24 release post and the PR descriptions recorded in the merge commits state 10x and 3x without a haystack, match rate or machine, and the PR adds no benchmarks
- 'Majority of cases' is unsupported. In memchr's July 2026 x86_64 record, the crate's own portable fallback (the usize-as-vector technique core uses) scanned a 595 KB haystack for a rare byte in 21.86 us against 114.49 us for a byte loop, but for a common byte took 399.09 us against 284.56 us, slower than the byte loop. That is a related implementation, not std itself
- core cannot use runtime CPU feature detection, so this memchr is portable SWAR rather than the SSE2 or AVX2 code in libc or the memchr crate
- Whatever was measured ran on the 2017 compiler against the old char_indices loop, and nothing has re-measured it since

## Evidence

<details>
<summary>18 quotes from the sources, checked 2026-12-05</summary>

> [`str::find::<char>` now uses memchr.][46735] This should lead to a 10x improvement in performance in the majority of cases.
>
> — [github.com/rust-lang/rust/blob/30119d71a057502ea1764176bd2c104679e8…](https://github.com/rust-lang/rust/blob/30119d71a057502ea1764176bd2c104679e80f2f/RELEASES.md)

> [`[u8]::contains` now uses memchr which provides a 3x speed improvement][46713]
>
> — [github.com/rust-lang/rust/blob/30119d71a057502ea1764176bd2c104679e8…](https://github.com/rust-lang/rust/blob/30119d71a057502ea1764176bd2c104679e80f2f/RELEASES.md)

> If you're a fan of str::find, which is used to find a given char inside of a &str, you'll be happy to see this pull request: it's now 10x faster!
>
> — [blog.rust-lang.org/2018/02/15/Rust-1.24/](https://blog.rust-lang.org/2018/02/15/Rust-1.24/)

> [u8]::contains uses it too, though it doesn't get such an extreme speedup.
>
> — [blog.rust-lang.org/2018/02/15/Rust-1.24/](https://blog.rust-lang.org/2018/02/15/Rust-1.24/)

> char_indices: haystack.char_indices(),
>
> — [github.com/rust-lang/rust/blob/707d0708158dabd9b0a12af21a4b51bf1713…](https://github.com/rust-lang/rust/blob/707d0708158dabd9b0a12af21a4b51bf1713cb9e/src/libcore/str/pattern.rs)

> self.iter().any(|elt| *x == *elt)
>
> — [github.com/rust-lang/rust/blob/707d0708158dabd9b0a12af21a4b51bf1713…](https://github.com/rust-lang/rust/blob/707d0708158dabd9b0a12af21a4b51bf1713cb9e/src/libcore/slice/mod.rs)

> // the last byte of the utf8 encoded needle
>
> — [github.com/rust-lang/rust/blob/30119d71a057502ea1764176bd2c104679e8…](https://github.com/rust-lang/rust/blob/30119d71a057502ea1764176bd2c104679e80f2f/library/core/src/str/pattern.rs)

> if let Some(index) = memchr::memchr(last_byte, bytes) {
>
> — [github.com/rust-lang/rust/blob/30119d71a057502ea1764176bd2c104679e8…](https://github.com/rust-lang/rust/blob/30119d71a057502ea1764176bd2c104679e80f2f/library/core/src/str/pattern.rs)

> if text.len() < 2 * USIZE_BYTES { memchr_naive(x, text) } else { memchr_aligned(x, text) };
>
> — [github.com/rust-lang/rust/blob/30119d71a057502ea1764176bd2c104679e8…](https://github.com/rust-lang/rust/blob/30119d71a057502ea1764176bd2c104679e80f2f/library/core/src/slice/memchr.rs)

> // Scan for a single byte value by reading two `usize` words at a time.
>
> — [github.com/rust-lang/rust/blob/30119d71a057502ea1764176bd2c104679e8…](https://github.com/rust-lang/rust/blob/30119d71a057502ea1764176bd2c104679e80f2f/library/core/src/slice/memchr.rs)

> memchr::memchr(byte, bytes).is_some()
>
> — [github.com/rust-lang/rust/blob/30119d71a057502ea1764176bd2c104679e8…](https://github.com/rust-lang/rust/blob/30119d71a057502ea1764176bd2c104679e80f2f/library/core/src/slice/cmp.rs)

> These routines effectively work by treating a `usize` as a vector of 8-bit lanes
>
> — [github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b04…](https://github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b047d07597/src/arch/all/memchr.rs)

> memchr/sherlock/rare/huge1,count-bytes,0.1.0 (rev 463d00f318),rust/memchr/memchr/oneshot,2.8.3,,594933,850778,4.67s,3.48us
>
> — [github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b04…](https://github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b047d07597/benchmarks/record/x86_64/2026-07-30.csv)

> memchr/sherlock/rare/huge1,count-bytes,0.1.0 (rev 463d00f318),rust/memchr/memchr/fallback,2.8.3,,594933,136652,4.56s,21.86us
>
> — [github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b04…](https://github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b047d07597/benchmarks/record/x86_64/2026-07-30.csv)

> memchr/sherlock/rare/huge1,count-bytes,0.1.0 (rev 463d00f318),rust/memchr/memchr/naive,2.8.3,,594933,26157,4.55s,114.49us
>
> — [github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b04…](https://github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b047d07597/benchmarks/record/x86_64/2026-07-30.csv)

> memchr/sherlock/common/huge1,count-bytes,0.1.0 (rev 463d00f318),rust/memchr/memchr/fallback,2.8.3,,594933,7507,4.50s,399.09us
>
> — [github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b04…](https://github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b047d07597/benchmarks/record/x86_64/2026-07-30.csv)

> memchr/sherlock/common/huge1,count-bytes,0.1.0 (rev 463d00f318),rust/memchr/memchr/naive,2.8.3,,594933,10519,4.50s,284.56us
>
> — [github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b04…](https://github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b047d07597/benchmarks/record/x86_64/2026-07-30.csv)

> the standard library has trouble using SIMD. In particular, substring search is implemented in the `core` library, where platform specific code generally can't exist.
>
> — [github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b04…](https://github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b047d07597/README.md)

</details>
