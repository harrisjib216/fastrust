# Browser engine components

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md)</sub>

**The default:** The browser's existing C++ component.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**adblock-rust (Brave's network ad-blocking engine)**](brave-adblock-rust.md) | Brave's Rust ad-block engine (ABP and uBlock syntax); 69x faster on average than the C++ engine it replaced in 2019, 5.7 μs per request with EasyList+EasyPrivacy. | C | ✅ Holds up |
| [**Stylo (Quantum CSS, Firefox's parallel style engine)**](servo-stylo.md) | Servo's CSS engine, which replaced Gecko's C++ style system in Firefox 57: 3% to 27% faster page loads on Talos and 1.46x faster on StyleBench single-threaded, for 2% to 8% more memory. | C | 🟡 Holds up in part |
| [**quinn-udp (Firefox's QUIC UDP I/O)**](quinn-rs-quinn-quinn-udp.md) | Quinn's UDP I/O crate, which replaced NSPR for Firefox's HTTP/3 traffic in 2025; Mozilla reports CPU-bound throughput rising from under 1 to 4 Gbit/s in extreme cases, with no details. | D | 🟡 Holds up in part |
