# suffix (suffix tables)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [String and byte search](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Unlicense/MIT` · 🟡 stale

> Suffix array for many substring queries over one fixed text in logarithmic time; its 478x lead over str::contains is a 2016 number, before std's scan gained memchr and SIMD paths.

| | |
|---|---|
| **Beats** | str::contains (a linear scan of the text per query) |
| **Claimed result** | 100,000-byte DNA text, table construction excluded: absent one-letter needle 84,645 ns/iter with str::contains vs 177 ns for SuffixTable::positions and 50 ns for SuffixTable::contains; a longer needle that occurs 2,964 ns vs 228 ns (all positions) and 102 ns (contains); a one-letter needle found at the start 19 ns for the scan vs 162 ns (positions) and 8 ns (contains) |
| **Workload** | Searching a 100,000-character FASTA string for 'H' (absent), 'C' and 'ACTTACGTGTCTGC' with str::contains vs a prebuilt SuffixTable |
| **Metric** | time per query (ns/iter) |
| **Toolchain** | Nightly rustc of 2016 (version not stated) |
| **Measured** | 2016-12 |
| **Last commit** | 2023-10-10 |
| **Platforms** | All Rust targets with std |
| **Install** | cargo add suffix |
| **Links** | [repository](https://github.com/BurntSushi/suffix) · [documentation](https://docs.rs/suffix) · [benchmark](https://github.com/BurntSushi/suffix/blob/166a975bc9e85a9340567cef86c7c11c08a0860e/README.md) |

## Verdict

Once the table is built, a lookup is a binary search, so on a 100,000-byte text an absent needle took 177 ns (50 ns for contains) against 84,645 ns for str::contains, and a repeated longer needle 102-228 ns against 2,964 ns. The index advantage is real for many queries over one text, but the scan numbers are from 2016 and std's str::contains has since gained a memchr path for one-byte needles and a SIMD search for needles up to 32 bytes, so today's gap is smaller. Building the table is excluded from every number, and a needle that occurs at the very start is found by the scan in 19 ns, between the table's contains (8 ns) and positions (162 ns).

**Why tier C:** First-party cargo bench output with the benchmark code in the repository; no hardware or compiler version, and the author calls the numbers very rough.

## Use it when

- You run many substring queries against the same large, fixed text and can pay construction time and memory once.
- Most queries miss, which is the worst case for a scan.

## Skip it when

- You search a text once or a few times: building the table costs far more than a scan.
- Memory is tight: the table holds a u32 per byte of text, four times the text size.
- You need searches over byte strings larger than 4 GiB (u32 indices).

## How it is fast

SuffixTable stores the sorted starting positions of every suffix (built in linear time with SA-IS), so finding a needle is a binary search over the table that compares the needle with at most O(log n) suffixes, instead of reading the whole text. Absent needles are found absent as quickly as present ones.

## What it costs

- Four bytes of index per byte of text.
- The text is fixed once the table is built.

## Problems with the evidence

- Construction time is excluded from every search number.
- The scan baseline was measured in 2016; std's str::contains now calls memchr for one-byte needles and a SIMD search for needles up to 32 bytes on x86_64 and aarch64.
- positions() returns all matches while the scan stops at the first, so the 'exists_many' rows compare different work; the contains() rows are the like-for-like ones.

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> Note that these benchmarks explicitly do not include the construction of the suffix table.
>
> — [github.com/BurntSushi/suffix/blob/166a975bc9e85a9340567cef86c7c11c0…](https://github.com/BurntSushi/suffix/blob/166a975bc9e85a9340567cef86c7c11c08a0860e/README.md)

> test search_scan_exists_many            ... bench:       2,964 ns/iter (+/- 180) test search_scan_exists_one             ... bench:          19 ns/iter (+/- 1) test search_scan_not_exists             ... bench:      84,645 ns/iter (+/- 3,558) test search_suffix_exists_many          ... bench:         228 ns/iter (+/- 65) test search_suffix_exists_many_contains ... bench:         102 ns/iter (+/- 1…
>
> — [github.com/BurntSushi/suffix/blob/166a975bc9e85a9340567cef86c7c11c0…](https://github.com/BurntSushi/suffix/blob/166a975bc9e85a9340567cef86c7c11c08a0860e/README.md)

> fn search_scan_not_exists(b: &mut Bencher) {     let s = include_str!("AP009048_100000.fasta");     b.iter(|| {         s.contains("H");
>
> — [github.com/BurntSushi/suffix/blob/166a975bc9e85a9340567cef86c7c11c0…](https://github.com/BurntSushi/suffix/blob/166a975bc9e85a9340567cef86c7c11c08a0860e/tests/bench.rs)

> table: Cow<'t, [u32]>,
>
> — [github.com/BurntSushi/suffix/blob/166a975bc9e85a9340567cef86c7c11c0…](https://github.com/BurntSushi/suffix/blob/166a975bc9e85a9340567cef86c7c11c08a0860e/src/table.rs)

> if self.len() == 1 {                     return haystack.as_bytes().contains(&self.as_bytes()[0]);                 }
>
> — [github.com/rust-lang/rust/blob/dc658f12508b07c607491bf9f8c9e63f441c…](https://github.com/rust-lang/rust/blob/dc658f12508b07c607491bf9f8c9e63f441c6832/library/core/src/str/pattern.rs)

> if self.len() <= 32 {                     if let Some(result) = simd_contains(self, haystack) {
>
> — [github.com/rust-lang/rust/blob/dc658f12508b07c607491bf9f8c9e63f441c…](https://github.com/rust-lang/rust/blob/dc658f12508b07c607491bf9f8c9e63f441c6832/library/core/src/str/pattern.rs)

</details>
