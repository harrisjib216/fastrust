# Archives (zip, tar)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md)</sub>

**The default:** The zip crate (zip2) and tar.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**rarpar (RAR extraction and PAR2/PAR3 repair CLI, with the par2-rs and reedsolomon-rs crates)**](scryer-media-rarpar.md) | RAR extractor and PAR2/PAR3 repair tool; 1.3x to 3.1x faster than UnRAR and 1.4x to 3.1x faster than par2cmdline-turbo on heavy repairs across ten machines, with a few PAR2 shapes still slower. | A | ✅ Holds up |
| [**sevenz-turbo (7z archive reader and writer; fork of sevenz-rust2)**](scryer-media-sevenz-turbo.md) | Performance fork of sevenz-rust2: 1.5x to 3.1x faster than it, LZMA2 decode at 7-Zip parity, with C, assembly and unsafe code. | A | ✅ Holds up |
| [**@electron-internal/extract-zip (Rust zip extraction for Electron's tooling, against extract-zip)**](electron-extract-zip.md) | Electron's Rust replacement for the extract-zip npm package, about 1.9x faster on archives with many entries and up to 9.4x on large compressible files. | C | ✅ Holds up |
| [**node-zip-rs (zip reading and writing for Node.js on the Rust zip crate via napi-rs)**](seokju-na-node-zip-rs.md) | A napi-rs zip reader that reads a whole archive about 1.9x faster than yauzl in its one benchmark. | C | ✅ Holds up |
| [**rarchive (pure-Rust RAR 1.5-5, ZIP and 7z reader with parallel, low-priority decoding)**](gelenmedya-rarchive.md) | A pure-Rust RAR/ZIP/7z reader that decodes RAR 5 1.8-4.5x faster than UnRAR on one thread and up to 16x with its parallel mode. | C | ✅ Holds up |
| [**@jvitormelo/anyzip (in-memory zip/7z/rar extraction in Rust for Node and Bun, against fflate, libarchive-wasm and bsdtar)**](jvitormelo-anyzip.md) | Hardened in-memory zip, 7z and rar extraction in Rust for Node and Bun: about 3x fflate on zips under Node, 4x libarchive-wasm on 7z, without spawning bsdtar. | A | 🟡 Holds up in part |
| [**backhand (unsquashfs-backhand, SquashFS extraction)**](wcampbell0x2a-backhand.md) | Pure-Rust SquashFS reader/writer whose unsquashfs is up to 1.7x faster than squashfs-tools on small firmware images and uses about 40-50% less heap, but slower on an AppImage. | A | 🟡 Holds up in part |
| [**Cram (multi-format archiver with a deduplicating .cram format)**](lukr54-cram.md) | Archiver with a deduplicating native format: 6-11x faster than 7-Zip's default to create, smaller only when the data repeats. | A | 🟡 Holds up in part |
| [**tar-codec (Astral's tar reader and writer)**](astral-sh-astral-codec.md) | Strict tar parser and writer used by uv; about 2x to 8x faster than astral-tokio-tar, but against the tar crate only faster on many small files and slower on a single large one. | A | 🟡 Holds up in part |
| [**arx (mountable, random-access file archive on the Jubako container format)**](jubako-arx.md) | tar alternative whose archives list and extract single files 10x to 75x faster than tar.zst and mount directly, but take longer to create. | C | 🟡 Holds up in part |
| [**LRGEX Compress (Windows right-click zstd archiver)**](lrgex-compress.md) | Explorer right-click zstd archiver; 1.7x 7-Zip's fastest preset on average, but only ahead on data that does not compress. | C | 🟡 Holds up in part |
| [**rawzip (zip archive reader and writer)**](nickbabcock-rawzip.md) | Zero-dependency zip archive reader and writer; 9x faster than the zip crate at reading 100,000 tiny entries and 5.3x at writing, in its author's benchmark. | C | 🟡 Holds up in part |
| [**rust-par2 (PAR2 verify and repair)**](thedancingdeveloper-org-rust-par2.md) | Pure-Rust PAR2 verify and repair library; verifies damaged sets 1.5x faster than par2cmdline-turbo, but a full repair is slower unless verify was already run. | C | 🟡 Holds up in part |
| [**exarch (secure archive extraction in Rust, with Python and Node bindings)**](bug-ops-exarch.md) | Rust archive extractor with built-in zip-bomb and path-traversal checks; about as fast as Python's tarfile/zipfile (1.10x on average), not meaningfully faster. | D | 🟡 Holds up in part |
