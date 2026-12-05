# TLS

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md)</sub>

**The default:** native-tls (OpenSSL on Linux, Secure Transport/SChannel elsewhere).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**rustls (with the aws-lc-rs provider)**](rustls-rustls.md) | Memory-safe TLS stack that out-handshakes OpenSSL 3.6 by 1.3x to 3.2x and moves 18-27% more TLS 1.3 data on x86_64; bulk transfer is at parity on arm64. | A | ✅ Holds up |
| [**boring (BoringSSL bindings)**](cloudflare-boring.md) | rust-openssl-style bindings to BoringSSL, which beats OpenSSL 3.6 by 1.3-2.1x on ECDSA handshakes and resumption but is 24-31% slower on RSA server handshakes. | B | 🟡 Holds up in part |
