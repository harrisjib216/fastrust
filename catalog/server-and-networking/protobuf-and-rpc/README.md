# Protocol Buffers and RPC

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md)</sub>

**The default:** prost and tonic.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**Rustwire (read or replace one protobuf field without decoding, against prost)**](basis-health-rustwire.md) | Reads or swaps single protobuf fields in the encoded bytes: 1.2x faster than prost on tiny messages, 7.7x at 4 KB, 17x for a rewrite. | C | ✅ Holds up |
| [**buffa (protobuf with zero-copy view types)**](anthropics-buffa.md) | Pure-Rust protobuf with editions support; about even with prost on owned types, 1.1-2.8x faster decode through zero-copy views. | A | 🟡 Holds up in part |
| [**pajamax (synchronous gRPC server)**](wubingzheng-pajamax.md) | Thread-per-connection gRPC server with a gRPC-specific HTTP/2 parser; 3-30% faster than tonic in a third-party run, not the 10x its author cites. | A | 🟡 Holds up in part |
| [**wtx (gRPC server)**](c410-f3r-wtx.md) | Collection of web transports with its own HTTP/2 and gRPC stack; beat tonic in its author's grpc_bench run, lost by ~1.8x in the maintainer's. | A | 🟡 Holds up in part |
| [**connectrpc (connect-rust)**](connectrpc-connect-rust.md) | ConnectRPC (Connect, gRPC and gRPC-Web) for Rust on hyper and Tower; matches tonic on ordinary RPCs and beats it on decode-heavy messages thanks to buffa's zero-copy protobuf. | C | 🟡 Holds up in part |
| [**drpc (async RPC framework on Tokio)**](darkrpc-drpc.md) | Small Tokio RPC framework with a tag-length-value frame and pluggable serde codecs, measured at twice tarpc's sequential call rate in a benchmark that gives tarpc JSON and drpc bincode. | C | 🟡 Holds up in part |
| [**gin-tonic (protobuf with native Rust field types)**](codeberg-org-cemoktra-gin-tonic.md) | Protobuf code generator and tonic codec that maps fields straight to your own Rust types; 2.1x faster encode and 1.1x faster decode than prost once prost's type conversions are counted. | C | 🟡 Holds up in part |
| [**quick-protobuf (borrowing protobuf decoder)**](tafia-quick-protobuf.md) | Protobuf crate whose generated types borrow strings and bytes from the input; 2018 numbers show faster reads than prost, slower writes. | C | 🟡 Holds up in part |
| [**thriftrs2 (Rust Apache Thrift toolkit for Python)**](cherrylemon-thriftrs2.md) | A Rust Thrift codec and RPC stack for Python; its big wins over thriftpy2 come from pure-Python JSON and a TCP_NODELAY difference, and framed binary RPC is about 1.4-1.7x faster. | C | 🟡 Holds up in part |
| [**norpc (in-process microservices over async channels)**](akiradeveloper-norpc.md) | Trait-based in-process service framework over async channels; its README measures a no-op request at 9.0 us vs tarpc's 15.5 us (1.7x), billed as about 2x. | D | 🟡 Holds up in part |
| [**grpcio (gRPC-rs, Rust bindings to gRPC's C core)**](tikv-grpc-rs.md) | Rust bindings to gRPC's C core; led tonic by up to 1.5x in 2021, but tonic 0.7 matched or beat it in grpc_bench's last wiki run (2022). | A | ❌ Doesn't hold up |
| [**Helix RPC (multi-protocol RPC framework with Go, Rust and Python runtimes, against FastAPI)**](helixrpc-helix-rpc.md) | Multi-protocol RPC framework whose 16.8x-over-FastAPI claim benchmarks its Go runtime against one Uvicorn worker; the Rust crate is never measured. | C | ❌ Doesn't hold up |
