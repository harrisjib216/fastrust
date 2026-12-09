# QrBit

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [QR code generation](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `TypeScript, Rust` · `MIT` · 🟢 active

> QR generator with a Rust port of node-qrcode: about 1.3x faster for SVG; its PNG table's 2.9x contradicts its own latency column.

| | |
|---|---|
| **Beats** | qrcode (node-qrcode 1.5.4), the standard JavaScript QR generator; @loskir/styled-qr-code-node 2.0.0 |
| **Claimed result** | SVG, no logo: QrBit 7K ops/s, 148µs vs qrcode toString 5K ops/s, 192µs (about 1.3x, derived from page data). PNG: QrBit 2K ops/s, 2ms, ±21.11%, 634 samples vs qrcode toBuffer 701 ops/s, 1ms, ±1.06%, 684 samples, so the throughput and latency columns point in opposite directions (derived from page data) |
| **Workload** | Generate a QR code for a random URL from a pool of 10,000 and render it to SVG or PNG; logo-embedding runs against styled-qr-code-node |
| **Metric** | operations per second and time per operation (tinybench) |
| **Toolchain** | tinybench ^6.2.0; qrcode ^1.5.4; QrBit tables generated at v3.0.0 |
| **Last commit** | 2026-12-06 |
| **Platforms** | Node.js native addon (napi-rs) for the usual desktop and server targets |
| **Install** | npm install qrbit |
| **Links** | [repository](https://github.com/jaredwray/qrbit) · [documentation](https://www.npmjs.com/package/qrbit) · [benchmark](https://github.com/jaredwray/qrbit/blob/ad38b15826b7457723dec58cdad92d8fdd878c7d/README.md) |

## Verdict

The SVG result is consistent: the Rust port of node-qrcode is about 1.3x faster (148 vs 192 µs per code). The PNG table's ops/sec column, which shows QrBit at about 2.9x, disagrees with its own time/op column (2 ms vs 1 ms for qrcode) and its sample counts, and carries a ±21% margin; it does not establish a PNG speedup over qrcode. The tables also name v3.0.0 while the package is at 3.2.0.

**Why tier C:** First-party tinybench scripts in the repository; no hardware, Node.js version or date, and the PNG rows have ±18-25% margins.

## Use it when

- You need QR codes with an embedded logo in Node.js without installing node-canvas
- You generate many SVG QR codes and want a modest speedup over qrcode with identical matrices

## Skip it when

- Plain PNG output is all you need: the published data does not show it beating qrcode
- You want a pure-JavaScript dependency

## How it is fast

The QR matrix is built by a byte-for-byte Rust port of node-qrcode, and PNG, JPEG and WebP are rasterised in Rust instead of through node-canvas. Results are cached by default (128 entries, one hour), which only helps when the same text repeats.

## What it costs

- A native addon per platform
- Buffer logos are slower than file paths because the image is copied into Rust

## Problems with the evidence

- tinybench's ops/sec is a mean of per-sample throughput; with ±21% variance it can diverge from mean latency, as it does in the PNG rows
- The 'Cached' rows draw from 10,000 random URLs against a 128-entry cache, so they mostly measure the same uncached path
- Tables were generated at v3.0.0; no hardware or Node.js version is given

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> |  QrBit toSvg (Native) (v3.0.0)          |    🥇     |       7K  |    148µs  |  ±0.24%  |       7K  | |  QRCode toString (v1.5.4)               |   -21%    |       5K  |    192µs  |  ±0.48%  |       5K  |
>
> — [github.com/jaredwray/qrbit/blob/ad38b15826b7457723dec58cdad92d8fdd8…](https://github.com/jaredwray/qrbit/blob/ad38b15826b7457723dec58cdad92d8fdd878c7d/README.md)

> |  QrBit toPng (v3.0.0)                   |   -36%    |       2K  |      2ms  |  ±21.11%  |     634   | |  QRCode toBuffer (v1.5.4)               |   -80%    |     701   |      1ms  |  ±1.06%   |     684   |
>
> — [github.com/jaredwray/qrbit/blob/ad38b15826b7457723dec58cdad92d8fdd8…](https://github.com/jaredwray/qrbit/blob/ad38b15826b7457723dec58cdad92d8fdd878c7d/README.md)

> QrBit renders SVG with its own Rust QR engine — a byte-for-byte port of `node-qrcode`
>
> — [github.com/jaredwray/qrbit/blob/ad38b15826b7457723dec58cdad92d8fdd8…](https://github.com/jaredwray/qrbit/blob/ad38b15826b7457723dec58cdad92d8fdd878c7d/README.md)

> const urls = Array.from({ length: 10000 }, () => faker.internet.url());
>
> — [github.com/jaredwray/qrbit/blob/ad38b15826b7457723dec58cdad92d8fdd8…](https://github.com/jaredwray/qrbit/blob/ad38b15826b7457723dec58cdad92d8fdd878c7d/benchmark/qrcode-png.ts)

> Caching is enabled by default. The default cache keeps 128 entries for one hour.
>
> — [github.com/jaredwray/qrbit/blob/ad38b15826b7457723dec58cdad92d8fdd8…](https://github.com/jaredwray/qrbit/blob/ad38b15826b7457723dec58cdad92d8fdd878c7d/src/qrbit.ts)

> "version": "3.2.0",
>
> — [github.com/jaredwray/qrbit/blob/ad38b15826b7457723dec58cdad92d8fdd8…](https://github.com/jaredwray/qrbit/blob/ad38b15826b7457723dec58cdad92d8fdd878c7d/package.json)

</details>
