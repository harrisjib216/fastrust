# HTTP, DNS and wire-protocol parsing

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md)</sub>

**The default:** httparse for HTTP/1 heads, h2's built-in HPACK, hickory-proto for DNS messages.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**h11r (Sans-I/O HTTP/1.1 protocol library for Python, h11-style, in Rust)**](cnzakii-h11r.md) | A typed Sans-I/O HTTP/1.1 library for Python whose protocol work is 14-19x faster than h11 in requests per second. | A | ✅ Holds up |
| [**mail-parser (RFC 5322 and MIME e-mail parser)**](stalwartlabs-mail-parser.md) | Stalwart's zero-copy MIME parser: about 3x mailparse's throughput in its September 2026 benchmark, and 9x to 31x the C libraries GMime, VMime, libEtPan! and Dovecot. | A | ✅ Holds up |
| [**lorawan (lora-rs LoRaWAN frame encoding, formerly lorawan-encoding)**](lora-rs-lora-rs.md) | Zero-allocation LoRaWAN frame parser that reads, MIC-checks and decrypts an uplink 3x to 5.6x faster than ChirpStack's lrwn. | C | ✅ Holds up |
| [**rs1090 (Mode S / ADS-B decoder, with Python bindings)**](xoolive-jet1090-rs1090.md) | Mode S/ADS-B decoder: 2.2x Cython pyModeS on one core from Python, 21x pure-Python pyModeS with all cores in Rust. | C | ✅ Holds up |
| [**sse-core (Server-Sent Events parser)**](pizzasbear-sse-rs.md) | Resumable state-machine parser for Server-Sent Events; 4x to 246x eventsource-stream's throughput and far less sensitive to fragmented reads. | C | ✅ Holds up |
| [**tldextract-rs (tldextract crate, registered-domain extraction)**](dovahcrow-tldextract-rs.md) | Rust port of Python's tldextract; an independent user cut a day-long Python job to 33 minutes, though a hand-tuned extractor was about 8x faster again. | B | 🟡 Holds up in part |
| [**mailrs (Rust mail-server suite and its standalone RFC 5322, iCalendar, SMTP and IMAP parser crates)**](goliajp-mailrs.md) | Rust mail-protocol parsers: 4x libical on iCalendar and up to 12.5x smtp-codec, but '31x Go net/mail' compares a lazy scan with a full parse. | C | 🟡 Holds up in part |
| [**verilith-dns (Verus-verified DNS message parser and serializer)**](crates-io-crates-verilith-dns.md) | A formally verified DNS message parser and serializer whose own benchmark reads messages 2.9x to 4.9x and writes them 4.6x to 5x faster than hickory-proto. | C | 🟡 Holds up in part |
| [**verilith-hpack (Verus-verified HPACK encoder and decoder)**](crates-io-crates-verilith-hpack.md) | A formally verified HPACK codec whose encoder is about 3x faster than h2's on warm connections in its own benchmark, but which hyper and reqwest users cannot plug in. | C | 🟡 Holds up in part |
| [**verilith-http (Verus-verified HTTP/1.1 parser)**](crates-io-crates-verilith-http.md) | A formally verified HTTP/1.1 head parser whose own table has it 1.3x to 1.8x faster than httparse through its native API, but not through the httparse-compatible API hyper would use. | C | 🟡 Holds up in part |
| [**xtce-rs (XTCE spacecraft telemetry decoder)**](rustspacelab-xtce-rs.md) | Rust XTCE loader and CCSDS packet decoder; 10-100x faster than the Python space_packet_parser depending on which of its published tables you read. | C | 🟡 Holds up in part |
| [**psl2 (Public Suffix List lookups)**](karpeleslab-psl2.md) | A Public Suffix List crate using a data trie instead of generated code; its own benchmark shows lookups 3-6x slower than the psl crate, traded for unmeasured build-time savings. | C | ❌ Doesn't hold up |
| [**thhp (Totemo-Hayai HTTP/1 parser)**](kei10in-thhp.md) | A 2018 HTTP/1 head parser whose README shows it level with httparse in a default build and ahead only when SSE4.2 is forced at compile time. | C | ❌ Doesn't hold up |
