# Audio

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md)</sub>

**The default:** FFmpeg (libavcodec) through bindings, or the platform's decoders.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**opus-rs (pure-Rust Opus encoder and decoder)**](restsend-opus-rs.md) | Pure-Rust, unsafe-free port of libopus; on one AMD Zen 5 it encoded in 0.805 and decoded in 0.911 of libopus's time, per its maintainers. | C | 🟡 Holds up in part |
| [**rusty-opus (pure-Rust Opus encoder, fork of opus-rs)**](remade-with-rust-rusty-opus.md) | Pure-Rust Opus codec forked from opus-rs; its CELT encoder is 1.5-1.8x libopus's speed, but its own benchmarks contradict each other on speech. | C | 🟡 Holds up in part |
| [**Symphonia (pure-Rust audio decoding)**](pdeljanov-symphonia.md) | Pure-Rust audio demuxing and decoding; faster than FFmpeg on FLAC, ALAC and MP1/MP2 in its author's 2023 run, slower on AAC and Vorbis. | C | 🟡 Holds up in part |
