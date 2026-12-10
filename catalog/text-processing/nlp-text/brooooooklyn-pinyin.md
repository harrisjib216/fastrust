# @napi-rs/pinyin (Chinese-to-pinyin for Node.js, against pinyin and pinyin-pro)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Language detection, tokenization, spelling and hyphenation](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Rust Chinese-to-pinyin converter for Node.js that wins by 2x on long text and 100x with segmentation, but lost to the pure-JavaScript pinyin package on a short phrase without segmentation.

| | |
|---|---|
| **Beats** | pinyin 4 (hotoo/pinyin, the long-standing pure-JavaScript package, with segmentation) and pinyin-pro 3.29 |
| **Claimed result** | Apple M5 Max, mean latency per call: short input without segmentation 252.81 ns against pinyin-pro 483.06 ns and pinyin 185.26 ns (4036817, 2199830 and 5814055 ops/s); long input without segmentation 484810 ns against 2538670 ns and 1115280 ns; short input with segmentation 565.64 ns against pinyin 1274.4 ns; long input with segmentation 806677 ns against 85591557 ns. That is 0.73x, 2.3x, 2.25x and 106x against pinyin, and 1.9x and 5.2x against pinyin-pro (derived from page data) |
| **Workload** | pinyin() on the four-character string 你好拼音 and on a long Chinese text file (benchmark/long.txt), with and without word segmentation (jieba-rs in the Rust package, the segmenter in pinyin 4) |
| **Metric** | mean and median latency per call, throughput (tinybench) |
| **Hardware** | Apple M5 Max (Mac17,6), 128 GB |
| **OS** | macOS 26.6.2 (arm64) |
| **Toolchain** | @napi-rs/pinyin 1.8 (napi-pinyin-core); pinyin ^4.0.0; pinyin-pro ^3.29.4; tinybench; Node.js version not stated |
| **Measured** | 2026-09-13 |
| **Last commit** | 2026-12-06 |
| **Platforms** | Node.js addon (napi-rs) with prebuilt binaries for Windows, macOS, Linux (glibc and musl), FreeBSD, Android and OpenHarmony, plus a WebAssembly build |
| **Install** | npm install @napi-rs/pinyin |
| **Links** | [repository](https://github.com/Brooooooklyn/pinyin) · [documentation](https://www.npmjs.com/package/@napi-rs/pinyin) · [benchmark](https://github.com/Brooooooklyn/pinyin/blob/2b0731aa141dc4f8901ecb2375ff6e2ac6da33c1/README.md) |

## Verdict

The README calls it ultra-high-performance, and with segmentation it was 2.2x faster than pinyin on a short phrase and 106x on a long text. Without segmentation the pure-JavaScript pinyin package was faster on a four-character input (5.8M vs 4.0M ops/s), and the Rust binding led pinyin-pro by 1.9x-5.2x and pinyin by 2.3x only on long input.

**Why tier B:** First-party tinybench run with the script and fixture in the repository and the machine stated (Apple M5 Max, macOS 26.6.2), plus an independent long-text-with-segmentation timing in the README of competitor pinyin-pro that also finds it far ahead of pinyin and ahead of pinyin-pro up to 1M characters (single runs, machine not stated).

## Use it when

- You convert long Chinese texts or whole documents, especially with word segmentation for polyphonic characters
- You want the conversion off the main thread (asyncPinyin)

## Skip it when

- You convert short names or labels one at a time without segmentation: pinyin was 1.4x faster on a four-character input
- You need browser support without loading a Wasm module; pinyin-pro is pure JavaScript

## How it is fast

Lookups go through a static dictionary compiled into the binary, with phrase-level reading selection and optional jieba-rs segmentation in native code; async calls do the lookup and encoding on the libuv thread pool. The pinyin package's segmenter is a JavaScript port that is very slow on long text, which is where the 106x comes from. On a four-character string the fixed cost of crossing into native code and building the result array outweighs the work, so a JavaScript table lookup wins.

## What it costs

- A native addon per platform with the dictionary compiled in, against pure-JavaScript packages that run anywhere

## Problems with the evidence

- pinyin-pro is excluded from the segmentation suites because it does not support segmentation
- Segmenters differ between packages, so the 'with segment' outputs are not guaranteed identical
- Node.js version not recorded; one machine
- Independent check: the README of competitor pinyin-pro (zh-lx, read at its 3.29.5 release commit, October 2026, @napi-rs/pinyin 1.7.7 in its lockfile) times one console.time run per size of a Les Miserables translation with segmentation on in all three packages, on an unstated machine; @napi-rs/pinyin took 4.298 ms, 29.32 ms and 297.41 ms for 10k, 100k and 1M characters against pinyin-pro's 7.216, 45.471 and 328.338 ms and pinyin's 74.442 and 6287.332 ms (pinyin ran out of memory at 1M), but pinyin-pro was faster at 10M characters (3375.192 vs 3907.278 ms) and @napi-rs/pinyin's first-use dictionary initialisation took 160.769 ms against 8.412 ms and 14.261 ms; the measurer competes with the project, so the verdict is unchanged.

## Evidence

<details>
<summary>18 quotes from the sources, checked 2026-12-10</summary>

> - 超高性能
>
> — [github.com/Brooooooklyn/pinyin/blob/2b0731aa141dc4f8901ecb2375ff6e2…](https://github.com/Brooooooklyn/pinyin/blob/2b0731aa141dc4f8901ecb2375ff6e2ac6da33c1/README.md)

> OS: macOS 26.6.2 25G83 arm64 Host: Mac17,6
>
> — [github.com/Brooooooklyn/pinyin/blob/2b0731aa141dc4f8901ecb2375ff6e2…](https://github.com/Brooooooklyn/pinyin/blob/2b0731aa141dc4f8901ecb2375ff6e2ac6da33c1/README.md)

> CPU: Apple M5 Max
>
> — [github.com/Brooooooklyn/pinyin/blob/2b0731aa141dc4f8901ecb2375ff6e2…](https://github.com/Brooooooklyn/pinyin/blob/2b0731aa141dc4f8901ecb2375ff6e2ac6da33c1/README.md)

> │ 0       │ '@napi-rs/pinyin' │ '252.81 ± 0.09%' │ '250.00 ± 0.00'  │ '4036817 ± 0.01%'      │ '4000000 ± 0'          │ 3955576 │ │ 1       │ 'pinyin-pro'      │ '483.06 ± 5.03%' │ '458.00 ± 1.00'  │ '2199830 ± 0.01%'      │ '2183406 ± 4757'       │ 2070133 │ │ 2       │ 'node-pinyin'     │ '185.26 ± 3.34%' │ '167.00 ± 0.00'  │ '5814055 ± 0.01%'      │ '5988024 ± 0'          │ 5397793 │
>
> — [github.com/Brooooooklyn/pinyin/blob/2b0731aa141dc4f8901ecb2375ff6e2…](https://github.com/Brooooooklyn/pinyin/blob/2b0731aa141dc4f8901ecb2375ff6e2ac6da33c1/README.md)

> │ 0       │ '@napi-rs/pinyin' │ '484810 ± 1.92%'  │ '464750 ± 8958.0' │ '2130 ± 0.34%'         │ '2152 ± 41'            │ 2069    │ │ 1       │ 'pinyin-pro'      │ '2538670 ± 1.24%' │ '2438917 ± 65646' │ '399 ± 0.95%'          │ '410 ± 11'             │ 394     │ │ 2       │ 'node-pinyin'     │ '1115280 ± 0.98%' │ '1053000 ± 24834' │ '911 ± 0.71%'          │ '950 ± 23'             │ 897     │
>
> — [github.com/Brooooooklyn/pinyin/blob/2b0731aa141dc4f8901ecb2375ff6e2…](https://github.com/Brooooooklyn/pinyin/blob/2b0731aa141dc4f8901ecb2375ff6e2ac6da33c1/README.md)

> │ 0       │ '@napi-rs/pinyin' │ '565.64 ± 2.77%' │ '542.00 ± 1.00'  │ '1828665 ± 0.01%'      │ '1845018 ± 3410'       │ 1767902 │ │ 1       │ 'node-pinyin'     │ '1274.4 ± 3.91%' │ '1208.0 ± 83.00' │ '832284 ± 0.03%'       │ '827815 ± 53221'       │ 784685  │
>
> — [github.com/Brooooooklyn/pinyin/blob/2b0731aa141dc4f8901ecb2375ff6e2…](https://github.com/Brooooooklyn/pinyin/blob/2b0731aa141dc4f8901ecb2375ff6e2ac6da33c1/README.md)

> │ 0       │ '@napi-rs/pinyin' │ '806677 ± 1.60%'   │ '781937 ± 11562'     │ '1264 ± 0.40%'         │ '1279 ± 19'            │ 1240    │ │ 1       │ 'node-pinyin'     │ '85591557 ± 1.14%' │ '84388751 ± 1751896' │ '12 ± 1.05%'           │ '12 ± 0'               │ 64      │
>
> — [github.com/Brooooooklyn/pinyin/blob/2b0731aa141dc4f8901ecb2375ff6e2…](https://github.com/Brooooooklyn/pinyin/blob/2b0731aa141dc4f8901ecb2375ff6e2ac6da33c1/README.md)

> > [`pinyin-pro`](https://github.com/zh-lx/pinyin-pro) doesn't support segment feature.
>
> — [github.com/Brooooooklyn/pinyin/blob/2b0731aa141dc4f8901ecb2375ff6e2…](https://github.com/Brooooooklyn/pinyin/blob/2b0731aa141dc4f8901ecb2375ff6e2ac6da33c1/README.md)

> "pinyin": "^4.0.0",     "pinyin-pro": "^3.29.4",
>
> — [github.com/Brooooooklyn/pinyin/blob/2b0731aa141dc4f8901ecb2375ff6e2…](https://github.com/Brooooooklyn/pinyin/blob/2b0731aa141dc4f8901ecb2375ff6e2ac6da33c1/package.json)

> const short = '你好拼音'
>
> — [github.com/Brooooooklyn/pinyin/blob/2b0731aa141dc4f8901ecb2375ff6e2…](https://github.com/Brooooooklyn/pinyin/blob/2b0731aa141dc4f8901ecb2375ff6e2ac6da33c1/benchmark/bench.ts)

> 以下是 `pinyin-pro`、`pinyin` 及 `@napi-rs/pinyin` 包对于汉字转换的速度及准确率对比
>
> — [github.com/zh-lx/pinyin-pro/blob/0785234b4dc0fa3ea9f244e3d77703b2df…](https://github.com/zh-lx/pinyin-pro/blob/0785234b4dc0fa3ea9f244e3d77703b2df6a9db4/packages/pinyin-pro/README.md)

> <td>首次使用字典初始化时长</td>         <td>🚀 14.261ms</td>         <td>🐢 160.769ms</td>         <td>🚀 8.412ms</td>
>
> — [github.com/zh-lx/pinyin-pro/blob/0785234b4dc0fa3ea9f244e3d77703b2df…](https://github.com/zh-lx/pinyin-pro/blob/0785234b4dc0fa3ea9f244e3d77703b2df6a9db4/packages/pinyin-pro/README.md)

> <td>10k字转换耗时</td>         <td>🚲 74.442ms</td>         <td>🚀 4.298ms</td>         <td>🚀 7.216ms</td>
>
> — [github.com/zh-lx/pinyin-pro/blob/0785234b4dc0fa3ea9f244e3d77703b2df…](https://github.com/zh-lx/pinyin-pro/blob/0785234b4dc0fa3ea9f244e3d77703b2df6a9db4/packages/pinyin-pro/README.md)

> <td>100k字转换耗时</td>         <td>🐢 6287.332ms</td>         <td>🚀 29.32ms</td>         <td>🚀 45.471ms</td>
>
> — [github.com/zh-lx/pinyin-pro/blob/0785234b4dc0fa3ea9f244e3d77703b2df…](https://github.com/zh-lx/pinyin-pro/blob/0785234b4dc0fa3ea9f244e3d77703b2df6a9db4/packages/pinyin-pro/README.md)

> <td>1m字转换耗时</td>         <td>⛔ 内存溢出转换失败</td>         <td>🚀 297.41ms</td>         <td>🚀 328.338ms</td>
>
> — [github.com/zh-lx/pinyin-pro/blob/0785234b4dc0fa3ea9f244e3d77703b2df…](https://github.com/zh-lx/pinyin-pro/blob/0785234b4dc0fa3ea9f244e3d77703b2df6a9db4/packages/pinyin-pro/README.md)

> <td>10m字转换耗时</td>         <td>⛔ 内存溢出转换失败</td>         <td>🚀 3907.278ms</td>         <td>🚀 3375.192ms</td>
>
> — [github.com/zh-lx/pinyin-pro/blob/0785234b4dc0fa3ea9f244e3d77703b2df…](https://github.com/zh-lx/pinyin-pro/blob/0785234b4dc0fa3ea9f244e3d77703b2df6a9db4/packages/pinyin-pro/README.md)

> name: "@napi-rs/pinyin",     fn: (text: string) => nApiPinyin(text, { segment: true }),
>
> — [github.com/zh-lx/pinyin-pro/blob/0785234b4dc0fa3ea9f244e3d77703b2df…](https://github.com/zh-lx/pinyin-pro/blob/0785234b4dc0fa3ea9f244e3d77703b2df6a9db4/packages/pinyin-pro/scripts/benchmark/speed.ts)

> console.time(label);
>
> — [github.com/zh-lx/pinyin-pro/blob/0785234b4dc0fa3ea9f244e3d77703b2df…](https://github.com/zh-lx/pinyin-pro/blob/0785234b4dc0fa3ea9f244e3d77703b2df6a9db4/packages/pinyin-pro/scripts/benchmark/speed.ts)

</details>
