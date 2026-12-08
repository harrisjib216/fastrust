# jetscii (SSE4.2 byte-set and substring search)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [String and byte search](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🔴 abandoned

> SSE4.2 search for sets of up to 16 bytes and for substrings; beats std's substring search by about 1.7x, but memchr::memmem is about 2.7x faster still.

| | |
|---|---|
| **Beats** | std str::find with a char slice, a closure or a &str needle (2018 rustc in the docs); std's substring search on rustc 1.99.0-nightly and memchr::memmem 2.8.3 in memchr's 2026 rebar record |
| **Claimed result** | Docs (jetscii 0.4.3, the author's laptop, 5 MiB of 'a's with the match at the end): set of 5 characters 11504 MB/s vs 538 MB/s for s.find(&[...][..]) and 1082 MB/s for a closure; set of 3 11513 MB/s vs 1079 MB/s; substring "xyzzy" 11475 MB/s vs 5391 MB/s for s.find; single space 11504 MB/s vs 14600 MB/s for s.find(' ') (slower). memchr's rebar record (prebuilt searchers, jetscii 0.5.3 ByteSubstring, std 1.99.0-nightly, memchr 2.8.3): rust-library-never-fn-strength 87.80us vs 758.33us for std and 21.63us for memchr; huge-ru-that 39.12us vs 389.91us for std; defeat-simple-vector-repeated-alphabet 3.18ms vs 333.17us for std (slower); huge-ru-sherlock-holmes 58.11us vs 5.26us for memchr (slower). About 21x faster than a char-slice find in the docs table, about 1.7x faster than current std by geometric mean over the 53 rebar benchmarks both ran, and about 2.7x slower than memchr::memmem over 54 (derived from page data) |
| **Workload** | Docs: finding the first of one, three or five ASCII characters, or a 5-byte substring, at the end of a 5 MiB string. rebar: memchr's memmem suite (Rust source, subtitles in English, Russian and Chinese, pathological inputs), counting all matches of one needle with a searcher built in advance. |
| **Metric** | throughput; time (median per iteration) in rebar |
| **Hardware** | x86_64, CPU model not stated (rebar record); the author's laptop (docs) |
| **Toolchain** | rebar: std side rustc 1.99.0-nightly (1a833e165); jetscii engine built with lto = "fat", codegen-units = 1, without target-cpu, so SSE4.2 is detected at runtime. Docs: not stated |
| **Measured** | 2026-07-30 |
| **Last commit** | 2023-10-17 |
| **Platforms** | x86/x86_64 with SSE4.2 (detected at runtime unless enabled at compile time); a scalar fallback elsewhere |
| **Install** | cargo add jetscii |
| **Links** | [repository](https://github.com/shepmaster/jetscii) · [documentation](https://docs.rs/jetscii) · [benchmark](https://github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b047d07597/benchmarks/record/x86_64/2026-07-30.csv) |

## Verdict

Its substring search still beats std in memchr's July 2026 rebar record, about 1.7x by geometric mean and up to 10x on one subtitle search (huge-ru-that 39.12us vs 389.91us), but it loses 14 of 53 benchmarks (up to 9.5x slower on a pathological input), and memchr::memmem is about 2.7x faster than jetscii overall and faster on 47 of 54. The byte-set numbers that motivate the crate (up to 21x over a char-slice find) are from 2018 and have not been re-measured, and for a single byte std's own find was already faster then.

**Why tier B:** Independent rebar record from memchr's suite with public engine code and the std toolchain stated, but no CPU model; the first-party docs table states only 'my personal laptop' and dates from 2018.

## Use it when

- Finding the first of 4 to 16 different ASCII bytes (delimiters, characters to escape) in long x86 buffers, where memchr's memchr2/memchr3 stop at three bytes; benchmark first, as the numbers are from 2018

## Skip it when

- Substring search: memchr::memmem was faster on 47 of 54 rebar benchmarks, by up to 11x (huge-ru-sherlock-holmes 5.26us vs 58.11us)
- One to three bytes: std's find(char) was already faster in the 2018 table (14600 vs 11504 MB/s), and the memchr crate's memchr2/memchr3 cover two or three bytes
- Non-x86 targets, where it falls back to scalar code
- Repetitive or adversarial haystacks: defeat-simple-vector-repeated-alphabet took 3.18ms vs 333.17us for std

## How it is fast

It uses the SSE4.2 string instructions PCMPESTRI and PCMPESTRM, which compare 16 haystack bytes against up to 16 needle bytes in one instruction: in 'equal any' mode for byte sets, so a set of 5 costs the same as a set of 1, and in 'equal ordered' mode to find substring candidates, which are then verified. Std's char-slice and closure searches test one character at a time. memchr::memmem instead uses plain SSE2/AVX2 compares on two rarely occurring needle bytes as a prefilter, and falls back to Two-Way on hard inputs.

## What it costs

- unsafe SIMD code with a history of memory-safety fixes: 0.5.1 fixed reads of invalid memory and 0.5.3 fixed buffer overflows in find
- The Pattern trait integration (str::split and friends) needs nightly
- Byte sets are limited to 16 bytes and AsciiChars to ASCII

## Problems with the evidence

- The docs table dates from 2018 (commit 'Update benchmarks with new computer'), before std's SSE2 substring path in Rust 1.67, and names no CPU or rustc
- The rebar record was produced by memchr's author, a competing implementation, and does not state the CPU; the geometric means and win counts here were computed from the record's medians and are not published by either project
- rebar only measures ByteSubstring; the byte-set search that is the crate's main purpose has no recent or independent numbers
- Many rebar inputs are tiny (20 ns per search), where differences are at the timer's resolution

## Evidence

<details>
<summary>26 quotes from the sources, checked 2026-12-08</summary>

> We use a particular set of SSE 4.2 instructions (`PCMPESTRI`
>
> — [github.com/shepmaster/jetscii/blob/c02c240ade4da05274e7718261e24fe5…](https://github.com/shepmaster/jetscii/blob/c02c240ade4da05274e7718261e24fe52d5974df/src/lib.rs)

> These numbers come from running on my personal laptop; always
>
> — [github.com/shepmaster/jetscii/blob/c02c240ade4da05274e7718261e24fe5…](https://github.com/shepmaster/jetscii/blob/c02c240ade4da05274e7718261e24fe52d5974df/src/lib.rs)

> Searching a 5MiB string of `a`s with a single ampersand at the end for `<`, `>`, `&`, `'`, and `"`:
>
> — [github.com/shepmaster/jetscii/blob/c02c240ade4da05274e7718261e24fe5…](https://github.com/shepmaster/jetscii/blob/c02c240ade4da05274e7718261e24fe52d5974df/src/lib.rs)

> | **<code>ascii_chars!(/\* ... \*/).find(s)</code>**          | **11504 MB/s** |
>
> — [github.com/shepmaster/jetscii/blob/c02c240ade4da05274e7718261e24fe5…](https://github.com/shepmaster/jetscii/blob/c02c240ade4da05274e7718261e24fe52d5974df/src/lib.rs)

> | <code>s.find(&[/* ... */][..]))</code>                      | 538 MB/s       |
>
> — [github.com/shepmaster/jetscii/blob/c02c240ade4da05274e7718261e24fe5…](https://github.com/shepmaster/jetscii/blob/c02c240ade4da05274e7718261e24fe52d5974df/src/lib.rs)

> | <code>s.find(\|c\| /* ... */)</code>                        | 1082 MB/s      |
>
> — [github.com/shepmaster/jetscii/blob/c02c240ade4da05274e7718261e24fe5…](https://github.com/shepmaster/jetscii/blob/c02c240ade4da05274e7718261e24fe52d5974df/src/lib.rs)

> | **<code>ascii_chars!(/\* ... \*/).find(s)</code>**          | **11513 MB/s** |
>
> — [github.com/shepmaster/jetscii/blob/c02c240ade4da05274e7718261e24fe5…](https://github.com/shepmaster/jetscii/blob/c02c240ade4da05274e7718261e24fe52d5974df/src/lib.rs)

> | <code>s.find(&[/* ... */][..])</code>                       | 1079 MB/s      |
>
> — [github.com/shepmaster/jetscii/blob/c02c240ade4da05274e7718261e24fe5…](https://github.com/shepmaster/jetscii/blob/c02c240ade4da05274e7718261e24fe52d5974df/src/lib.rs)

> | **<code>Substring::new("xyzzy").find(s)</code>** | **11475 MB/s** |
>
> — [github.com/shepmaster/jetscii/blob/c02c240ade4da05274e7718261e24fe5…](https://github.com/shepmaster/jetscii/blob/c02c240ade4da05274e7718261e24fe52d5974df/src/lib.rs)

> | <code>s.find("xyzzy")</code>                     | 5391 MB/s      |
>
> — [github.com/shepmaster/jetscii/blob/c02c240ade4da05274e7718261e24fe5…](https://github.com/shepmaster/jetscii/blob/c02c240ade4da05274e7718261e24fe52d5974df/src/lib.rs)

> | <code>ascii_chars!(' ').find(s)</code>                      | 11504 MB/s     |
>
> — [github.com/shepmaster/jetscii/blob/c02c240ade4da05274e7718261e24fe5…](https://github.com/shepmaster/jetscii/blob/c02c240ade4da05274e7718261e24fe52d5974df/src/lib.rs)

> | **<code>s.find(' ')</code>**                                | **14600 MB/s** |
>
> — [github.com/shepmaster/jetscii/blob/c02c240ade4da05274e7718261e24fe5…](https://github.com/shepmaster/jetscii/blob/c02c240ade4da05274e7718261e24fe52d5974df/src/lib.rs)

> ## [0.5.3] - 2022-07-06 - Fix buffer overflows in find. (#55)
>
> — [github.com/shepmaster/jetscii/blob/c02c240ade4da05274e7718261e24fe5…](https://github.com/shepmaster/jetscii/blob/c02c240ade4da05274e7718261e24fe52d5974df/CHANGELOG.md)

> - Avoid accessing invalid memory when the search string isn't found
>
> — [github.com/shepmaster/jetscii/blob/c02c240ade4da05274e7718261e24fe5…](https://github.com/shepmaster/jetscii/blob/c02c240ade4da05274e7718261e24fe52d5974df/CHANGELOG.md)

> jetscii = "=0.5.3"
>
> — [github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b04…](https://github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b047d07597/benchmarks/engines/rust-jetscii/Cargo.toml)

> lto = "fat"
>
> — [github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b04…](https://github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b047d07597/benchmarks/engines/rust-jetscii/Cargo.toml)

> jetscii::ByteSubstring::new(needle)
>
> — [github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b04…](https://github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b047d07597/benchmarks/engines/rust-jetscii/main.rs)

> memmem/code/rust-library-never-fn-strength,count,0.1.0 (rev 463d00f318),rust/jetscii/memmem/prebuilt,0.5.3,,1648109,34092,4.56s,87.80us,110.00ns,87.96us,589.00ns,87.12us,104.22us
>
> — [github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b04…](https://github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b047d07597/benchmarks/record/x86_64/2026-07-30.csv)

> memmem/code/rust-library-never-fn-strength,count,0.1.0 (rev 463d00f318),rust/memchr/memmem/prebuilt,2.8.3,,1648109,138034,4.56s,21.63us,80.00ns,21.69us,309.00ns,20.88us,37.37us
>
> — [github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b04…](https://github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b047d07597/benchmarks/record/x86_64/2026-07-30.csv)

> memmem/code/rust-library-never-fn-strength,count,0.1.0 (rev 463d00f318),rust/std/memmem/prebuilt,1.99.0-nightly 1a833e165,,1648109,3950,4.50s,758.33us,4.58us,759.45us,6.23us,747.78us,797.48us
>
> — [github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b04…](https://github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b047d07597/benchmarks/record/x86_64/2026-07-30.csv)

> memmem/subtitles/common/huge-ru-that,count,0.1.0 (rev 463d00f318),rust/jetscii/memmem/prebuilt,0.5.3,,613402,76421,4.56s,39.12us,50.00ns,39.21us,3.08us,38.85us,881.86us
>
> — [github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b04…](https://github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b047d07597/benchmarks/record/x86_64/2026-07-30.csv)

> memmem/subtitles/common/huge-ru-that,count,0.1.0 (rev 463d00f318),rust/std/memmem/prebuilt,1.99.0-nightly 1a833e165,,613402,7689,4.50s,389.91us,1.18us,390.16us,2.11us,384.75us,408.84us
>
> — [github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b04…](https://github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b047d07597/benchmarks/record/x86_64/2026-07-30.csv)

> memmem/pathological/defeat-simple-vector-repeated-alphabet,count,0.1.0 (rev 463d00f318),rust/jetscii/memmem/prebuilt,0.5.3,,720057,943,4.56s,3.18ms,1.52us,3.18ms,26.76us,3.18ms,4.00ms
>
> — [github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b04…](https://github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b047d07597/benchmarks/record/x86_64/2026-07-30.csv)

> memmem/pathological/defeat-simple-vector-repeated-alphabet,count,0.1.0 (rev 463d00f318),rust/std/memmem/prebuilt,1.99.0-nightly 1a833e165,,720057,8592,4.50s,333.17us,1.46us,349.12us,25.60us,327.28us,880.89us
>
> — [github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b04…](https://github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b047d07597/benchmarks/record/x86_64/2026-07-30.csv)

> memmem/subtitles/rare/huge-ru-sherlock-holmes,count,0.1.0 (rev 463d00f318),rust/jetscii/memmem/prebuilt,0.5.3,,613402,51400,4.56s,58.11us,820.00ns,58.32us,1.18us,56.49us,73.31us
>
> — [github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b04…](https://github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b047d07597/benchmarks/record/x86_64/2026-07-30.csv)

> memmem/subtitles/rare/huge-ru-sherlock-holmes,count,0.1.0 (rev 463d00f318),rust/memchr/memmem/prebuilt,2.8.3,,613402,533905,4.61s,5.26us,10.00ns,5.58us,668.00ns,5.21us,20.25us
>
> — [github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b04…](https://github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b047d07597/benchmarks/record/x86_64/2026-07-30.csv)

</details>
