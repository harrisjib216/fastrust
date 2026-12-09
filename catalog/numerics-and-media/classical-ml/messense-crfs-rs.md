# crfs (pure Rust port of CRFsuite tagging)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Classical machine learning (clustering, trees, regression)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Pure Rust reader and Viterbi tagger for CRFsuite models; 579 vs 1185 ns per call on a toy model, where the C side pays for its binding's string conversions.

| | |
|---|---|
| **Beats** | CRFsuite (C) through the crfsuite Rust binding 0.3.1 |
| **Claimed result** | tag/crfs 579 ns/iter vs tag/crfsuite 1185 ns/iter, about 2.0x (ratio derived from page data) |
| **Workload** | Create a tagger from the bundled tests/model.crfsuite and tag one 9-item sequence of weighted string attributes |
| **Metric** | Time per tagging call (Criterion, bencher output) |
| **Hardware** | MacBook Pro (13-inch, M4 MAX, 2024) |
| **OS** | macOS (implied by the machine) |
| **Measured** | 2026-02-01 |
| **Last commit** | 2026-10-15 |
| **Platforms** | Any Rust target; pure Rust |
| **Install** | cargo add crfs |
| **Links** | [repository](https://github.com/messense/crfs-rs) · [documentation](https://docs.rs/crfs) · [benchmark](https://github.com/messense/crfs-rs/blob/a8b5e9914629983b0cc0e6080e7e53a060673024/README.md) |

## Verdict

The README's only number is one micro-benchmark: tagging a nine-item sequence with the repository's tiny test model, 579 ns for crfs against 1185 ns for CRFsuite, about 2x. That measures per-call overhead more than CRF inference, and the CRFsuite side goes through a binding that allocates a CString for every attribute name on every call, so the gap is mostly FFI marshalling. It says little about tagging real feature-rich sequences with a production-sized model.

**Why tier C:** Runnable Criterion benchmark in the repository and the machine named, but one tiny model, no toolchain, first-party.

## Use it when

- You tag with existing CRFsuite models and want no C dependency
- Many short sequences where per-call overhead matters

## Skip it when

- You need to train models with the full set of CRFsuite algorithms
- You want a measured speedup on large models: none is published

## How it is fast

Reads the CRFsuite model file in place and runs Viterbi in Rust, so attribute lookups take &str directly instead of converting every attribute to a C string and crossing FFI.

## What it costs

- Feature coverage follows the port, not upstream CRFsuite

## Problems with the evidence

- The CRFsuite side converts every attribute to a CString per call inside the crfsuite binding
- Toy 9-item sequence and test model only
- First-party

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> Performance comparsion with CRFsuite on MacBook Pro (13-inch, M4 MAX, 2024)
>
> — [github.com/messense/crfs-rs/blob/a8b5e9914629983b0cc0e6080e7e53a060…](https://github.com/messense/crfs-rs/blob/a8b5e9914629983b0cc0e6080e7e53a060673024/README.md)

> test tag/crfs ... bench:         579 ns/iter (+/- 15) test tag/crfsuite ... bench:        1185 ns/iter (+/- 20)
>
> — [github.com/messense/crfs-rs/blob/a8b5e9914629983b0cc0e6080e7e53a060…](https://github.com/messense/crfs-rs/blob/a8b5e9914629983b0cc0e6080e7e53a060673024/README.md)

> Last updated on 2026-02-01.
>
> — [github.com/messense/crfs-rs/blob/a8b5e9914629983b0cc0e6080e7e53a060…](https://github.com/messense/crfs-rs/blob/a8b5e9914629983b0cc0e6080e7e53a060673024/README.md)

> let buf = fs::read("tests/model.crfsuite").unwrap();
>
> — [github.com/messense/crfs-rs/blob/a8b5e9914629983b0cc0e6080e7e53a060…](https://github.com/messense/crfs-rs/blob/a8b5e9914629983b0cc0e6080e7e53a060673024/benches/crf_bench.rs)

> let mut tagger = model.tagger().unwrap();             let _res = tagger.tag(black_box(&xseq)).unwrap();
>
> — [github.com/messense/crfs-rs/blob/a8b5e9914629983b0cc0e6080e7e53a060…](https://github.com/messense/crfs-rs/blob/a8b5e9914629983b0cc0e6080e7e53a060673024/benches/crf_bench.rs)

> let name_cstr = CString::new(&attr.name[..]).unwrap();
>
> — [docs.rs/crate/crfsuite/0.3.1/source/src/lib.rs](https://docs.rs/crate/crfsuite/0.3.1/source/src/lib.rs)

</details>
