# @fusionstrings/swisseph-wasm

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered npm packages (napi-rs and WebAssembly)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust, C (WebAssembly)` · `MIT for the bindings; the bundled Swiss Ephemeris is dual-licensed AGPL or Swiss Ephemeris Professional License` · 🟡 stale

> Swiss Ephemeris compiled to WebAssembly: 1.44x faster than astronomy-engine for the Moon, 1.8x-2.4x slower for the Sun.

| | |
|---|---|
| **Beats** | astronomy-engine (the common pure-JavaScript ephemeris package) |
| **Claimed result** | Moon position, Deno bench: ~182,000 iter/s vs astronomy-engine ~126,000 (1.44x). Sun position: Chrome ~319,000 vs ~577,000 ops/sec and Deno ~178,000 vs ~434,000 ops/sec, so astronomy-engine is faster (derived from page data: 1.8x and 2.4x) |
| **Workload** | One geocentric Sun or Moon position for 2000-01-01 12:00 per call: swe_julday + swe_calc_ut(SEFLG_SWIEPH \| SEFLG_SPEED) vs astronomy-engine GeoVector |
| **Metric** | iterations (operations) per second |
| **Toolchain** | Deno bench; browser bench page in Chrome; Swiss Ephemeris C 2.10.03 compiled to wasm32 through Rust bindings |
| **Last commit** | 2026-01-12 |
| **Platforms** | WebAssembly: Node.js, Deno, Bun and browsers |
| **Install** | npm install @fusionstrings/swisseph-wasm |
| **Links** | [repository](https://github.com/fusionstrings/swisseph-wasm) · [documentation](https://jsr.io/@fusionstrings/swisseph-wasm) · [benchmark](https://github.com/fusionstrings/swisseph-wasm/blob/46366b1267eccde6c3f21c0a115bd59cff996bfa/README.md) |

## Verdict

The 'faster than pure JS' headline holds only for the Moon: 1.44x in a Deno bench. For the Sun the same table has astronomy-engine 1.8x faster in Chrome and 2.4x faster in Deno. The computation is the Swiss Ephemeris C library compiled to WebAssembly; Rust only provides the bindings.

**Why tier C:** First-party Deno.bench script in the repository; no hardware, versions or date, and each library computes a different quantity (swe_calc_ut with speeds vs astronomy-engine GeoVector with aberration).

## Use it when

- You need Swiss Ephemeris precision and API compatibility in a browser or Deno
- Your workload is dominated by lunar or other expensive positions

## Skip it when

- You compute many cheap positions (Sun) for visualisation: astronomy-engine is faster
- You cannot meet the AGPL or buy the Swiss Ephemeris professional licence

## How it is fast

The Swiss Ephemeris C code runs as WebAssembly; for a complex body like the Moon its compiled series evaluation beats astronomy-engine's JavaScript, while for a cheap body like the Sun the cost of crossing into WebAssembly dominates.

## What it costs

- WebAssembly call overhead on every position
- Licensing of the vendored Swiss Ephemeris

## Problems with the evidence

- The two libraries do not compute the same thing per call, so the comparison is approximate
- No ephemeris files are shipped in the module; with SEFLG_SWIEPH the C library falls back to its built-in analytical ephemeris when files are missing, which affects the accuracy claim
- MIT applies to the bindings only; the vendored C code carries the AGPL / professional dual licence

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> | **Deno (Bench)** | **~182,000 iter/s** | ~126,000 iter/s  | **1.44x Faster** 🚀 |
>
> — [github.com/fusionstrings/swisseph-wasm/blob/46366b1267eccde6c3f21c0…](https://github.com/fusionstrings/swisseph-wasm/blob/46366b1267eccde6c3f21c0a115bd59cff996bfa/README.md)

> | **Browser (Chrome)** | ~319,000 ops/sec | **~577,000 ops/sec** | Inlined WASM vs Pure JS | | **Deno (Native)**    | ~178,000 ops/sec | **~434,000 ops/sec** | Default Loader          |
>
> — [github.com/fusionstrings/swisseph-wasm/blob/46366b1267eccde6c3f21c0…](https://github.com/fusionstrings/swisseph-wasm/blob/46366b1267eccde6c3f21c0a115bd59cff996bfa/README.md)

> Faster, smaller, and more accurate than pure JS
>
> — [github.com/fusionstrings/swisseph-wasm/blob/46366b1267eccde6c3f21c0…](https://github.com/fusionstrings/swisseph-wasm/blob/46366b1267eccde6c3f21c0a115bd59cff996bfa/README.md)

> swe_calc_ut(jd, SE_SUN, SEFLG_SWIEPH | SEFLG_SPEED);
>
> — [github.com/fusionstrings/swisseph-wasm/blob/46366b1267eccde6c3f21c0…](https://github.com/fusionstrings/swisseph-wasm/blob/46366b1267eccde6c3f21c0a115bd59cff996bfa/benches/comparison.ts)

> a) GNU Affero General Public License (AGPL)   b) Swiss Ephemeris Professional License
>
> — [github.com/fusionstrings/swisseph-wasm/blob/46366b1267eccde6c3f21c0…](https://github.com/fusionstrings/swisseph-wasm/blob/46366b1267eccde6c3f21c0a115bd59cff996bfa/vendor/swisseph/swedate.c)

</details>
