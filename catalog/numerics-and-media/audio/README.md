# Audio

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md)</sub>

**The default:** FFmpeg (libavcodec) through bindings, or the platform's decoders.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**chromaprint-next (pure-Rust Chromaprint, against the C library)**](attilagyorffy-chromaprint-next.md) | Pure-Rust Chromaprint with bit-identical fingerprints for all five algorithms, about 2x faster than the C library on long audio and 4x on short clips. | A | ✅ Holds up |
| [**jbonsai (HMM speech synthesis engine, against HTS Engine)**](jpreprocess-jbonsai.md) | Rust rewrite of the HTS Engine speech synthesiser: identical audio 1.5-2.2x faster across x86, Apple M2 and Raspberry Pi. | A | ✅ Holds up |
| [**midly (MIDI file parser)**](kovaxis-midly.md) | Zero-copy MIDI file parser that read medium and large files 3x to 4x faster than nom-midi and augmented-midi, and the only one of four that parsed every test file. | C | ✅ Holds up |
| [**rusty_flac (pure-Rust FLAC encoder and decoder)**](remade-with-rust-rusty-flac.md) | Dependency-free Rust FLAC codec: 17% less CPU than FFmpeg to encode at level 8 and 23% less to decode, with smaller files; mixed against libFLAC. | C | ✅ Holds up |
| [**rusty_mp3 (pure-Rust MP3 decoder and encoder)**](remade-with-rust-remade-ffmpeg-rs-rusty-mp3.md) | Pure-Rust MP3 decoder and encoder, bit-exact with FFmpeg's decoder; about 2x FFmpeg's decode speed and 2x LAME's encode speed on one core. | C | ✅ Holds up |
| [**flacenc (pure-Rust FLAC encoder)**](yotarok-flacenc-rs.md) | Hackable pure-Rust FLAC encoder; it beats flac 1.4.3's speed only with threads or nightly SIMD, at compression between flac -5 and -8. | A | 🟡 Holds up in part |
| [**opus-pure (pure-Rust Opus codec)**](stephenberry-opus-pure.md) | A pure-Rust Opus encoder and decoder that encodes 1.09-1.76x faster than libopus 1.6.1 but decodes at 0.84-1.02x of its speed, in its own published comparison. | A | 🟡 Holds up in part |
| [**Sonora (WebRTC audio processing)**](dignifiedquire-sonora.md) | Pure-Rust port of WebRTC's echo cancellation, noise suppression and gain control that runs within about 25% of the C++ original either way. | A | 🟡 Holds up in part |
| [**sound_rs (Rust audio decode, playback and metadata for Python)**](neksand-sound-rs.md) | A Rust audio I/O package for Python with near-instant import and streaming playback; once import time is excluded, decode speed is mixed against libsndfile and miniaudio. | A | 🟡 Holds up in part |
| [**@ndqp/bun-rusty-opus (Bun/Node binding of the pure-Rust rusty-opus codec, against @discordjs/opus on libopus)**](nemesisqp-bun-rusty-opus.md) | A drop-in @discordjs/opus replacement on the pure-Rust rusty-opus codec: encode about 1.5x faster than libopus, decode about 10% slower, 1.3x overall. | C | 🟡 Holds up in part |
| [**Claxon (pure-Rust FLAC decoder)**](ruuda-claxon.md) | Pure-Rust FLAC decoder that claims libFLAC-like speed; its 2018 measurement has it 10% slower than libFLAC 1.3.2. | C | 🟡 Holds up in part |
| [**earshot (voice activity detection)**](pykeio-earshot.md) | Tiny integer neural voice activity detector claimed to be ~15% faster than WebRTC's VAD and over 100x faster than Silero and TEN VAD at near-Silero accuracy; competitor timings unpublished. | C | 🟡 Holds up in part |
| [**nanomp3 (pure-Rust port of minimp3)**](robbie01-nanomp3.md) | Safe, bit-exact Rust port of minimp3; 6% to 21% faster than minimp3's SIMD build on three streams on one Windows x86-64 machine. | C | 🟡 Holds up in part |
| [**opus-rs (pure-Rust Opus encoder and decoder)**](restsend-opus-rs.md) | Pure-Rust, unsafe-free port of libopus; on one AMD Zen 5 it encoded in 0.805 and decoded in 0.911 of libopus's time, per its maintainers. | C | 🟡 Holds up in part |
| [**rusty-opus (pure-Rust Opus encoder, fork of opus-rs)**](remade-with-rust-rusty-opus.md) | Pure-Rust Opus codec forked from opus-rs; its CELT encoder is 1.5-1.8x libopus's speed, but its own benchmarks contradict each other on speech. | C | 🟡 Holds up in part |
| [**Symphonia (pure-Rust audio decoding)**](pdeljanov-symphonia.md) | Pure-Rust audio demuxing and decoding; faster than FFmpeg on FLAC, ALAC and MP1/MP2 in its author's 2023 run, slower on AAC and Vorbis. | C | 🟡 Holds up in part |
| [**WaveRs (WAV reader and writer)**](jmg049-wavers.md) | A WAV reader and writer whose own benchmark reads 16-bit files about 60x faster than hound but writes them about 2.8x slower. | C | 🟡 Holds up in part |
| [**@yortyrh/tagpilot-lib (audio tag and cover-art reader/writer for Node.js on the lofty crate via napi-rs)**](yortyrh-tagpilot-lib.md) | Audio tag reading and writing for Node.js on Rust's lofty crate; claims 12.3x over music-metadata, with no environment stated and latency figures that do not match its throughput. | D | 🟡 Holds up in part |
| [**fast-vad (FFT band-energy + logistic-regression voice activity detection)**](atharvbhat-fast-vad.md) | Tiny logistic-regression VAD in Rust; its streaming mode is reported about 2x faster than WebRTC VAD and 129x faster than Silero ONNX, at lower accuracy than Silero on real-world audio. | D | 🟡 Holds up in part |
| [**Hearth (Discord audio streaming server)**](hearth-industries-hearth.md) | Rust alternative to the Java LavaLink audio server for Discord bots, claimed to use 30x less memory but slightly more CPU, with no figures published. | D | 🟡 Holds up in part |
| [**nnnoiseless (RNNoise port)**](jneem-nnnoiseless.md) | Safe-Rust port of Xiph's RNNoise denoiser, reported 15% faster than the C original in 2020; upstream has since added AVX2/SSE4.1 builds. | D | 🟡 Holds up in part |
| [**espeak-ng-rs (pure-Rust port of eSpeak NG)**](eugenehp-espeak-ng-rs.md) | A pure-Rust port of the eSpeak NG speech synthesizer whose '9,000x faster' claim is a comparison with launching the C program in a subprocess, and does not match its own benchmark report. | D | ❌ Doesn't hold up |
| [**pure_vorbis (pure-Rust Vorbis decoder)**](pingw33n-pure-vorbis.md) | Early pure-Rust Vorbis decoder that its author says runs about 2x slower than the reference libvorbis. | D | ❌ Doesn't hold up |
