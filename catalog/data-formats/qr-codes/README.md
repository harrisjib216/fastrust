# QR code generation

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md)</sub>

**The default:** The qrcode crate.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**fastqrjs (napi-rs and wasm QR code generator built on the fast_qr crate)**](sebbebroman-fastqrjs.md) | QR codes for Node and browsers from Rust (fast_qr): 2.3x faster SVG and 6-31x faster PNG than the qrcode npm package. | A | ✅ Holds up |
| [**fast_qr (QR code generator)**](erwanvivien-fast-qr.md) | QR code generator that built codes 6.51x to 7.85x faster than the qrcode crate in its own 2022 criterion run. | B | ✅ Holds up |
| [**QrBit**](jaredwray-qrbit.md) | QR generator with a Rust port of node-qrcode: about 1.3x faster for SVG; its PNG table's 2.9x contradicts its own latency column. | C | 🟡 Holds up in part |
