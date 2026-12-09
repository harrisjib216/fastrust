# @node-rs/bcrypt (bcrypt for Node.js, against bcrypt and bcryptjs)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Password hashing and tokens](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Rust bcrypt for Node.js with prebuilt binaries; its own benchmark shows it tied with the C++ bcrypt addon and about 1.2x faster than pure-JavaScript bcryptjs, not the fastest by any margin.

| | |
|---|---|
| **Beats** | bcryptjs 2.4.3 (pure JavaScript) and bcrypt 5.1.1 (the node-gyp C++ addon), the two common Node.js bcrypt packages |
| **Claimed result** | tinybench on an Apple M3 Max, cost 10 hash: @node-rs/bcrypt 20 ops/s (49142200 ns), node bcrypt 20 ops/s (49259219 ns), bcryptjs 17 ops/s (58142116 ns), so 1.18x over bcryptjs and 1.00x against the C++ addon (derived from page data). Verify at cost 12: 5 ops/s (192946879 ns) against bcryptjs 4 ops/s (231329516 ns), 1.20x (derived from page data). genSalt: 4,421,897 ops/s against node bcrypt 4,477,408 and bcryptjs 821,556 |
| **Workload** | hashSync of a fixed 18-byte password at cost 10; verifySync against a cost-12 hash; genSaltSync at cost 12; one call at a time on the main thread |
| **Metric** | operations per second and mean time per call (tinybench) |
| **Hardware** | Apple M3 Max (16 cores), Mac15,9 |
| **OS** | macOS 15.0.1 Sequoia |
| **Toolchain** | @node-rs/bcrypt 1.10.5, bcrypt ^5.1.1, bcryptjs ^2.4.3, tinybench; Node.js version not stated |
| **Measured** | 2024-10-27 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Node.js addon (napi-rs) with prebuilt binaries for Linux (glibc and musl), macOS, Windows, FreeBSD and Android, plus a wasm32-wasi build for browsers |
| **Install** | npm install @node-rs/bcrypt |
| **Links** | [repository](https://github.com/napi-rs/node-rs) · [documentation](https://www.npmjs.com/package/@node-rs/bcrypt) · [benchmark](https://github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b67004cbe2/packages/bcrypt/README.md) |

## Verdict

The README says "Fastest bcrypt in Node.js", but its own October 2024 table has it tied with the C++ bcrypt addon (20 vs 20 hash ops/s, 49.1 ms vs 49.3 ms per hash) and 1.18x faster than pure-JavaScript bcryptjs at cost 10. The verify row for the C++ addon timed a fresh cost-12 hashSync plus an un-awaited compare, so it is not a verify measurement.

**Why tier C:** First-party tinybench run with the benchmark script in the repository and the machine named (Apple M3 Max, macOS 15.0.1), but no Node.js version, and the committed script has since been rewritten without re-publishing numbers.

## Use it when

- You want native bcrypt speed without node-gyp, a C++ toolchain or install-time compilation (prebuilt binaries, including musl and Windows arm64)
- You are replacing bcryptjs on a server and want about a fifth less CPU per hash

## Skip it when

- You already run the bcrypt C++ addon without install problems: the measured hash speed is the same
- You are choosing a password hash for a new system: Argon2id is the current recommendation, and @node-rs/argon2 exists

## How it is fast

Hashing runs the bcrypt crate's Eksblowfish key schedule as native code, so it avoids bcryptjs's JavaScript implementation of Blowfish with 32-bit integer emulation. bcrypt is deliberately slow by design (the cost factor), so once both sides are native the work per hash is the same and there is nothing left to win; the remaining advantage over the C++ addon is packaging (prebuilt binaries, no node-gyp).

## What it costs

- A native addon per platform instead of pure JavaScript; bcryptjs runs anywhere, including browsers without WASI threads
- Version 2 changed the API (options objects, verify argument order), so upgrades from 1.x need call-site changes

## Problems with the evidence

- The README table was recorded in October 2024 with @node-rs/bcrypt 1.10.5; the package is now 2.0.0 and the benchmark script was rewritten without republishing results
- In that 2024 script the C++ addon's verify task was compare(password, hashSync(password, 12)), timing a full cost-12 hash and an un-awaited async compare, so its verify row is not comparable
- No Node.js version is recorded, and the bcryptjs tested (2.4.3) predates bcryptjs 3
- The README headline claims 'Fastest bcrypt in Node.js'; its own table has the C++ addon slightly ahead on genSalt and tied on hashing

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-08</summary>

> 🚀 Fastest bcrypt in Node.js
>
> — [github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b6700…](https://github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b67004cbe2/packages/bcrypt/README.md)

> CPU         -  Apple M3 Max (16)
>
> — [github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b6700…](https://github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b67004cbe2/packages/bcrypt/README.md)

> OS          -  macOS 15.0.1 Sequoia
>
> — [github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b6700…](https://github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b67004cbe2/packages/bcrypt/README.md)

> │ 0       │ '@node-rs/bcrypt' │ '20'    │ 49142200.63636367 │ '±1.08%' │ 11      │ │ 1       │ 'node bcrypt'     │ '20'    │ 49259219.81818187 │ '±1.35%' │ 11      │ │ 2       │ 'bcryptjs'        │ '17'    │ 58142116.79999998 │ '±0.36%' │ 10      │
>
> — [github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b6700…](https://github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b67004cbe2/packages/bcrypt/README.md)

> │ 0       │ '@node-rs/bcrypt' │ '5'     │ 192946879.09999993 │ '±0.52%' │ 10      │ │ 1       │ 'node bcrypt'     │ '5'     │ 199806404.2        │ '±0.36%' │ 10      │ │ 2       │ 'bcryptjs'        │ '4'     │ 231329516.79999986 │ '±0.13%' │ 10      │
>
> — [github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b6700…](https://github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b67004cbe2/packages/bcrypt/README.md)

> │ 0       │ '@node-rs/bcrypt' │ '4,421,897' │ 226.14727567195578 │ '±0.08%' │ 2210949 │ │ 1       │ 'node bcrypt'     │ '4,477,408' │ 223.34345972377827 │ '±0.08%' │ 2238705 │ │ 2       │ 'bcryptjs'        │ '821,556'   │ 1217.2015511950851 │ '±0.39%' │ 410779  │
>
> — [github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b6700…](https://github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b67004cbe2/packages/bcrypt/README.md)

>   .add('node bcrypt', () => {     compare(password, hashSync(password, 12))   })
>
> — [github.com/napi-rs/node-rs/blob/50be77d07d3cfa6a0bc0c49e89c259416bf…](https://github.com/napi-rs/node-rs/blob/50be77d07d3cfa6a0bc0c49e89c259416bf99b58/packages/bcrypt/benchmark/bcrypt.ts)

> "bcrypt": "^5.1.1",     "bcryptjs": "^2.4.3",
>
> — [github.com/napi-rs/node-rs/blob/50be77d07d3cfa6a0bc0c49e89c259416bf…](https://github.com/napi-rs/node-rs/blob/50be77d07d3cfa6a0bc0c49e89c259416bf99b58/packages/bcrypt/package.json)

</details>
