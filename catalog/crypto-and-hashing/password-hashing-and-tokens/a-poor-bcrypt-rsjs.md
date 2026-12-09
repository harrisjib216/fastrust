# bcrypt-rsjs (Neon binding of the Rust bcrypt crate, against bcryptjs and node.bcrypt.js)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Password hashing and tokens](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

> A Rust bcrypt for Node that matches, but does not beat, the C++ bcrypt addon and is 1.3x (sync) to 4.7x (async) faster than bcryptjs.

| | |
|---|---|
| **Beats** | bcryptjs (pure JavaScript) and bcrypt (node.bcrypt.js, the C++ addon it was written to replace) |
| **Claimed result** | time per hash, bcrypt (C++) vs bcryptjs vs bcrypt-rsjs: hashSync cost 8 12.06 vs 16.22 vs 12.72 ms, cost 12 194.38 vs 253.74 vs 199.03 ms, cost 16 3,063.76 vs 3,968.55 vs 3,194.14 ms; async hash with Promise.all, cost 8 3.28 vs 15.71 vs 3.32 ms, cost 12 51.27 vs 248.47 vs 52.45 ms, cost 16 973.31 vs 3,992.19 vs 999.41 ms. That is 1.24x to 1.28x (sync) and 4.0x to 4.7x (async) over bcryptjs and 0.95x to 0.98x of the C++ addon (derived from page data) |
| **Workload** | Hashing a password n times at cost 8 (n = 1,000), 12 (100) and 16 (10), sequentially with hashSync and concurrently with Promise.all(hash) |
| **Metric** | milliseconds per hash |
| **Toolchain** | bcrypt crate 0.13 via Neon; bcrypt ^5.0.1, bcryptjs ^2.4.3; Node.js version not stated |
| **Measured** | 2022-08-23 |
| **Last commit** | 2022-08-23 |
| **Platforms** | Node.js addon (Neon), compiled from source at install time |
| **Install** | npm install @a-poor/bcrypt-rsjs (needs a Rust toolchain) |
| **Links** | [repository](https://github.com/a-poor/bcrypt-rsjs) · [documentation](https://www.npmjs.com/package/@a-poor/bcrypt-rsjs) · [benchmark](https://github.com/a-poor/bcrypt-rsjs/blob/5bc72ae50c6552d30c7d7dc179248e3729bcc88c/README.md) |

## Verdict

Against the C++ bcrypt addon it set out to replace, the Rust binding is 3% to 5% slower in every row. Against pure-JavaScript bcryptjs it is 1.24x to 1.28x faster hashing sequentially and 4.0x to 4.7x faster with 10 to 1,000 hashes in flight, the latter mostly because the native addons run hashes on the libuv thread pool while bcryptjs runs on the main thread.

**Why tier C:** First-party timings with the bench script named; no hardware, OS or Node.js version.

## Use it when

- You hash with bcryptjs on a server and want native speed and off-main-thread hashing without node-gyp

## Skip it when

- You already use the bcrypt C++ addon or @node-rs/bcrypt: this is no faster
- You cannot have a Rust toolchain at install time: the package builds from source

## How it is fast

The Rust bcrypt crate runs Blowfish's expensive key schedule as native code, which pure-JavaScript bcryptjs must do with 32-bit integer arithmetic in V8. The async API also moves each hash onto a worker thread, so many hashes run in parallel; that, not the Rust code, is most of the 4x async gap.

## What it costs

- Compiles with cargo on npm install instead of shipping prebuilt binaries

## Problems with the evidence

- No machine, OS or Node.js version given
- Version 0.1.0, untouched since August 2022
- The async gain over bcryptjs reflects thread-pool parallelism, not per-hash speed

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> Based on the results below, `bcrypt-rsjs` has comparable performance to the C++ library. Tests can be rerun via `npm run bench`.
>
> — [github.com/a-poor/bcrypt-rsjs/blob/5bc72ae50c6552d30c7d7dc179248e37…](https://github.com/a-poor/bcrypt-rsjs/blob/5bc72ae50c6552d30c7d7dc179248e3729bcc88c/README.md)

> | `bcrypt` | `hashSync` | 8 | 1,000 | 12,061.86 | 12.06 | | `bcryptjs` | `hashSync` | 8 | 1,000 | 16,220.78 | 16.22 | | `bcrypt-rsjs` | `hashSync` | 8 | 1,000 | 12,717.00 | 12.72 | | `bcrypt` | `hashSync` | 12 | 100 | 19,437.58 | 194.38 | | `bcryptjs` | `hashSync` | 12 | 100 | 25,373.67 | 253.74 | | `bcrypt-rsjs` | `hashSync` | 12 | 100 | 19,902.50 | 199.03 | | `bcrypt` | `hashSync` | 16 | 10 | 30…
>
> — [github.com/a-poor/bcrypt-rsjs/blob/5bc72ae50c6552d30c7d7dc179248e37…](https://github.com/a-poor/bcrypt-rsjs/blob/5bc72ae50c6552d30c7d7dc179248e3729bcc88c/README.md)

> | `bcrypt` | `hash` | 8 | 1,000 | 3,283.85 | 3.28 | | `bcryptjs` | `hash` | 8 | 1,000 | 15,711.48 | 15.71 | | `bcrypt-rsjs` | `hash` | 8 | 1,000 | 3,316.77 | 3.32 | | `bcrypt` | `hash` | 12 | 100 | 5,126.82 | 51.27 | | `bcryptjs` | `hash` | 12 | 100 | 24,846.76 | 248.47 | | `bcrypt-rsjs` | `hash` | 12 | 100 | 5,245.11 | 52.45 | | `bcrypt` | `hash` | 16 | 10 | 9733.09 | 973.31 | | `bcryptjs` | `has…
>
> — [github.com/a-poor/bcrypt-rsjs/blob/5bc72ae50c6552d30c7d7dc179248e37…](https://github.com/a-poor/bcrypt-rsjs/blob/5bc72ae50c6552d30c7d7dc179248e3729bcc88c/README.md)

> "install": "npm run build-release",
>
> — [github.com/a-poor/bcrypt-rsjs/blob/5bc72ae50c6552d30c7d7dc179248e37…](https://github.com/a-poor/bcrypt-rsjs/blob/5bc72ae50c6552d30c7d7dc179248e3729bcc88c/package.json)

> bcrypt = "0.13"
>
> — [github.com/a-poor/bcrypt-rsjs/blob/5bc72ae50c6552d30c7d7dc179248e37…](https://github.com/a-poor/bcrypt-rsjs/blob/5bc72ae50c6552d30c7d7dc179248e3729bcc88c/Cargo.toml)

</details>
