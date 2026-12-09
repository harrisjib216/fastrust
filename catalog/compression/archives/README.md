# Archives (zip, tar)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md)</sub>

**The default:** The zip crate (zip2) and tar.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**sevenz-turbo (7z archive reader and writer; fork of sevenz-rust2)**](scryer-media-sevenz-turbo.md) | Performance fork of sevenz-rust2: 1.5x to 3.1x faster than it, LZMA2 decode at 7-Zip parity, with C, assembly and unsafe code. | A | ✅ Holds up |
| [**rawzip (zip archive reader and writer)**](nickbabcock-rawzip.md) | Zero-dependency zip archive reader and writer; 9x faster than the zip crate at reading 100,000 tiny entries and 5.3x at writing, in its author's benchmark. | C | 🟡 Holds up in part |
