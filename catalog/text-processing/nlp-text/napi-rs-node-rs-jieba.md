# @node-rs/jieba (Chinese word segmentation for Node.js, against nodejieba)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Language detection, tokenization, spelling and hyphenation](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Node.js binding of jieba-rs that cut and tagged Chinese text about 2x faster than the C++ nodejieba binding in a September 2026 run.

| | |
|---|---|
| **Beats** | nodejieba 3.5.8, the C++ (cppjieba) binding that is the usual Chinese segmenter in Node.js |
| **Claimed result** | Apple M4 Max, Node.js v26.8.2, mean latency: cut 1,184 characters 61311 ns vs nodejieba 133632 ns (16342 vs 7497 ops/s); cut 246,568 characters 17941189 ns vs 39167640 ns; tag 1,184 characters 158515 ns vs 305060 ns; tag 246,568 characters 42167642 ns vs 86278741 ns. That is 2.18x, 2.18x, 1.92x and 2.05x (derived from page data) |
| **Workload** | Jieba cut and part-of-speech tag over a 1,184-character preface and over the full text of Qian Zhongshu's Fortress Besieged (weicheng.txt), with the default dictionary |
| **Metric** | mean and median latency per call, throughput (tinybench) |
| **Hardware** | Apple M4 Max |
| **OS** | macOS |
| **Toolchain** | Node.js v26.8.2; @node-rs/jieba 2.0.3 with jieba-rs 0.11.0; nodejieba 3.5.8; tinybench |
| **Measured** | 2026-09-18 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Node.js addon (napi-rs) with prebuilt binaries for Linux (glibc and musl), macOS, Windows, FreeBSD and Android, plus a wasm32-wasi build for browsers |
| **Install** | npm install @node-rs/jieba |
| **Links** | [repository](https://github.com/napi-rs/node-rs) · [documentation](https://www.npmjs.com/package/@node-rs/jieba) · [benchmark](https://github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b67004cbe2/packages/jieba/README.md) |

## Verdict

A September 2026 run on an Apple M4 Max with Node.js 26.8.2 has the jieba-rs 0.11 binding about 2x faster than nodejieba in all four cases: cutting and tagging a 1,184-character preface and the 246,568-character novel Fortress Besieged.

**Why tier C:** First-party run with hardware, Node.js and both library versions stated, but the committed benchmark script only times @node-rs/jieba, so the nodejieba side cannot be rerun from the repository.

## Use it when

- You segment or tag Chinese text in Node.js and currently use nodejieba
- You want prebuilt binaries instead of nodejieba's node-gyp build

## Skip it when

- Your text is a few characters per call; at that size call overhead dominates and the gap was not measured
- You need nodejieba's exact dictionary handling or API; results can differ between jieba ports on edge cases

## How it is fast

jieba-rs builds the segmentation DAG over a double-array trie of the dictionary and runs the dynamic-programming and HMM steps over flat arrays; its author measured it 33% faster than cppjieba, the C++ library nodejieba wraps. The README also credits Node-API being cheaper than the V8 C++ API nodejieba's binding was written against; that part is not measured separately.

## What it costs

- A native addon per platform; the dictionary is loaded explicitly (Jieba.withDict) rather than implicitly

## Problems with the evidence

- The benchmark script in the repository only times @node-rs/jieba; the nodejieba rows came from a run with a modified script
- Single machine; macOS version not recorded
- The workspace has since moved to jieba-rs 0.12 without re-running the table

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-08</summary>

> Benchmarked with `jieba-rs@0.11.0` vs `nodejieba@3.5.8` on Apple M4 Max, Node.js v26.8.2:
>
> — [github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b6700…](https://github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b67004cbe2/packages/jieba/README.md)

> │ 0       │ '@node-rs/jieba' │ '61311 ± 0.08%'  │ '61041 ± 416.00'  │ '16342 ± 0.06%'        │ '16382 ± 111'          │ 16311   │ │ 1       │ 'nodejieba'      │ '133632 ± 0.11%' │ '133875 ± 1667.0' │ '7497 ± 0.09%'         │ '7470 ± 92'            │ 7484    │
>
> — [github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b6700…](https://github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b67004cbe2/packages/jieba/README.md)

> │ 0       │ '@node-rs/jieba' │ '17941189 ± 1.06%' │ '17739146 ± 215874' │ '56 ± 0.98%'           │ '56 ± 1'               │ 64      │ │ 1       │ 'nodejieba'      │ '39167640 ± 1.22%' │ '38399145 ± 888271' │ '26 ± 1.15%'           │ '26 ± 1'               │ 64      │
>
> — [github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b6700…](https://github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b67004cbe2/packages/jieba/README.md)

> │ 0       │ '@node-rs/jieba' │ '158515 ± 0.09%' │ '157416 ± 1249.0' │ '6315 ± 0.07%'         │ '6353 ± 51'            │ 6309    │ │ 1       │ 'nodejieba'      │ '305060 ± 0.12%' │ '303375 ± 2541.0' │ '3281 ± 0.10%'         │ '3296 ± 27'            │ 3279    │
>
> — [github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b6700…](https://github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b67004cbe2/packages/jieba/README.md)

> │ 0       │ '@node-rs/jieba' │ '42167642 ± 1.49%' │ '41271917 ± 769729'  │ '24 ± 1.36%'           │ '24 ± 0'               │ 64      │ │ 1       │ 'nodejieba'      │ '86278741 ± 0.86%' │ '85348500 ± 1364291' │ '12 ± 0.83%'           │ '12 ± 0'               │ 64      │
>
> — [github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b6700…](https://github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b67004cbe2/packages/jieba/README.md)

> Benchmark Cut 1184 words result
>
> — [github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b6700…](https://github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b67004cbe2/packages/jieba/README.md)

> Benchmark Cut 246568 words result
>
> — [github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b6700…](https://github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b67004cbe2/packages/jieba/README.md)

>   suite.add('@node-rs/jieba', napi)
>
> — [github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b6700…](https://github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b67004cbe2/packages/jieba/benchmark/jieba.ts)

</details>
