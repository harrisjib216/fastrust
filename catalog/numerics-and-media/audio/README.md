# Audio

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md)</sub>

**The default:** FFmpeg (libavcodec) through bindings, or the platform's decoders.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**Symphonia (pure-Rust audio decoding)**](pdeljanov-symphonia.md) | Pure-Rust audio demuxing and decoding; faster than FFmpeg on FLAC, ALAC and MP1/MP2 in its author's 2023 run, slower on AAC and Vorbis. | C | 🟡 Holds up in part |
