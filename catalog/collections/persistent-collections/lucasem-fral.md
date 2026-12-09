# fral (functional random-access lists)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Persistent collections](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

> Okasaki's purely functional random-access list (O(1) cons, O(log n) get); in 2018 it beat im 10's Vector at the front but lost on lookups, and im has since replaced that Vector.

| | |
|---|---|
| **Beats** | im 10.0 (March 2018): Vector, then a Hickey trie, and the CatList and ConsList types that im has since removed |
| **Claimed result** | ns/iter. 1000 random get on a 2048-item list: im::Vector 25,968, fral 37,356, im::CatList 15,397,279, im::ConsList 36,834,300. cons 2048 items: im::ConsList 170,603, fral 294,475, im::CatList 641,423, im::Vector 949,886. One uncons: im::ConsList 17, fral 52, im::CatList 149, im::Vector 454. Against im::Vector: 1.44x slower get, 3.2x faster cons, 8.7x faster uncons (derived from page data) |
| **Workload** | Lists of 2048 random u8-derived usize values: building the list by repeated cons (push_front for Vector), popping one element from the front (rebuilt from a saved copy when empty), and 1000 lookups at random indices; CatList and ConsList are indexed by iterating |
| **Metric** | time (ns/iter) |
| **Toolchain** | nightly Rust (#![feature(test)]); version not stated |
| **Measured** | 2018-04 |
| **Last commit** | 2018-04-06 |
| **Platforms** | Any Rust target; no dependencies |
| **Install** | cargo add fral |
| **Links** | [repository](https://github.com/lucasem/fral) · [documentation](https://docs.rs/fral) · [benchmark](https://github.com/lucasem/fral/blob/9a26b12a3e5a85bfd528f3845fb2e38439d33902/README.md) |

## Verdict

Against im 10.0's Vector, fral was 3.2x faster to cons 2048 items and 8.7x faster to uncons one, but 1.44x slower on random lookups (derived from page data); im's ConsList beat it on cons and uncons. The comparison is with an im that no longer exists: im 11 (July 2018) replaced Vector with an RRB tree with amortised O(1) push and pop at the front and dropped CatList and ConsList, and these benchmarks were never rerun.

**Why tier C:** First-party libtest benches in the repository, run against im 10.0; no CPU, OS or rustc version is given, and the numbers are from April 2018.

## Use it when

- A persistent stack with indexed access, where cons and uncons dominate and old versions must stay valid

## Skip it when

- You want a general persistent sequence: im or imbl Vector (an RRB tree since im 11) also has amortised O(1) front operations plus O(log n) split and concatenation
- You need updates in the middle, iteration from the back or concatenation, which fral does not offer efficiently

## How it is fast

Okasaki's skew-binary random-access list: a list of complete binary trees whose sizes follow the skew-binary number system, so cons and uncons touch at most the first two trees (O(1)) and a lookup walks the tree list and then down one tree (O(log n)). im 10's Vector was a Hickey trie, where every push_front or pop_front was O(log n) with path copying.

## What it costs

- Lookups are O(log n), slower than im::Vector's in this run
- Items come back as Arc<T>, so reading a value means a pointer chase

## Problems with the evidence

- Benchmarked against im 10.0; im 11 replaced Vector's Hickey trie with an RRB tree and removed CatList and ConsList, so none of the im numbers describe current im
- fral stores items as Arc<T> (or Rc<T> in fral::rc), one allocation per item, whereas im since 11 stores values inline
- Untouched since April 2018

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> The following are benchmark results against [`Fral`], [`im::Vector`], [`im::CatList`], and [`im::ConsList`] (`im` version `10.0.0`) with the `get`, `cons`, and `uncons` operations (which are `push_front` and `pop_front` for `im::Vector`). Results are sorted by efficiency.
>
> — [github.com/lucasem/fral/blob/9a26b12a3e5a85bfd528f3845fb2e38439d339…](https://github.com/lucasem/fral/blob/9a26b12a3e5a85bfd528f3845fb2e38439d33902/README.md)

> test get_im_vector      ... bench:      25,968 ns/iter (+/- 113) test get_fral           ... bench:      37,356 ns/iter (+/- 124) test get_im_catlist     ... bench:  15,397,279 ns/iter (+/- 375,877) test get_im_conslist    ... bench:  36,834,300 ns/iter (+/- 1,073,303)
>
> — [github.com/lucasem/fral/blob/9a26b12a3e5a85bfd528f3845fb2e38439d339…](https://github.com/lucasem/fral/blob/9a26b12a3e5a85bfd528f3845fb2e38439d33902/README.md)

> test cons_im_conslist   ... bench:     170,603 ns/iter (+/- 461) test cons_fral          ... bench:     294,475 ns/iter (+/- 195) test cons_im_catlist    ... bench:     641,423 ns/iter (+/- 2,625) test cons_im_vector     ... bench:     949,886 ns/iter (+/- 6,663)
>
> — [github.com/lucasem/fral/blob/9a26b12a3e5a85bfd528f3845fb2e38439d339…](https://github.com/lucasem/fral/blob/9a26b12a3e5a85bfd528f3845fb2e38439d33902/README.md)

> test uncons_im_conslist ... bench:          17 ns/iter (+/- 0) test uncons_fral        ... bench:          52 ns/iter (+/- 0) test uncons_im_catlist  ... bench:         149 ns/iter (+/- 0) test uncons_im_vector   ... bench:         454 ns/iter (+/- 2)
>
> — [github.com/lucasem/fral/blob/9a26b12a3e5a85bfd528f3845fb2e38439d339…](https://github.com/lucasem/fral/blob/9a26b12a3e5a85bfd528f3845fb2e38439d33902/README.md)

> We provide [`Arc`]-based and [`Rc`]-based implementations in [`Fral`] and [`rc::Fral`], depending on your use-case.
>
> — [github.com/lucasem/fral/blob/9a26b12a3e5a85bfd528f3845fb2e38439d339…](https://github.com/lucasem/fral/blob/9a26b12a3e5a85bfd528f3845fb2e38439d33902/README.md)

> for n in (0..1000).map(|_| between.ind_sample(&mut rng)) {
>
> — [github.com/lucasem/fral/blob/9a26b12a3e5a85bfd528f3845fb2e38439d339…](https://github.com/lucasem/fral/blob/9a26b12a3e5a85bfd528f3845fb2e38439d33902/benches/bench.rs)

> for n in (0..2048).map(|_| rng.gen::<u8>() as usize) {
>
> — [github.com/lucasem/fral/blob/9a26b12a3e5a85bfd528f3845fb2e38439d339…](https://github.com/lucasem/fral/blob/9a26b12a3e5a85bfd528f3845fb2e38439d33902/benches/bench.rs)

> ## [11.0.0] - 2018-07-10
>
> — [github.com/bodil/im-rs/blob/71331eadac64654bc56f598647ab544197cb131…](https://github.com/bodil/im-rs/blob/71331eadac64654bc56f598647ab544197cb1319/CHANGELOG.md)

> `CatList` has been superseded by `Vector`, and `ConsList` was generally not very useful except in the more peculiar edge cases where memory consumption matters more than performance
>
> — [github.com/bodil/im-rs/blob/71331eadac64654bc56f598647ab544197cb131…](https://github.com/bodil/im-rs/blob/71331eadac64654bc56f598647ab544197cb1319/CHANGELOG.md)

> | Push front      | O(1)\*   | O(log n)    | O(n)   | O(1)\*   |
>
> — [github.com/bodil/im-rs/blob/71331eadac64654bc56f598647ab544197cb131…](https://github.com/bodil/im-rs/blob/71331eadac64654bc56f598647ab544197cb1319/CHANGELOG.md)

> All data structures have been reworked to take values of `A: Clone` instead of `Arc<A>`
>
> — [github.com/bodil/im-rs/blob/71331eadac64654bc56f598647ab544197cb131…](https://github.com/bodil/im-rs/blob/71331eadac64654bc56f598647ab544197cb1319/CHANGELOG.md)

</details>
