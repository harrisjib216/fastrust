# WebSockets

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md)</sub>

**The default:** tokio-tungstenite.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**Ripple (Pusher-protocol WebSocket server)**](madisoheib-ripple.md) | Pusher-compatible WebSocket server in Rust: p99 32 ms against 254 ms for Laravel Reverb at 50k deliveries/s, with 40% less memory. | A | ✅ Holds up |
| [**fastwebsockets (Deno's frame-level WebSocket library)**](denoland-fastwebsockets.md) | Frame-level WebSocket library from Deno: 1.4x tokio-tungstenite's echo rate with one message in flight, but 2.3-2.8x slower when replies are pipelined. | B | 🟡 Holds up in part |
| [**web-socket (WebSocket protocol for client and server)**](nurmohammed840-websocket-rs.md) | Small WebSocket framing crate; one in-memory run of 100,000 tiny messages put it 3x ahead of tokio-tungstenite, unmaintained since 2024. | B | 🟡 Holds up in part |
| [**sockudo-ws**](sockudo-sockudo-ws.md) | WebSocket library from the Sockudo server; its README's 3.4x lead over tokio-tungstenite comes from an unpublished in-memory run against tokio-tungstenite 0.18. | C | 🟡 Holds up in part |
| [**webrockets (Rust WebSocket server for Python and Django)**](plomp4-webrockets.md) | A WebSocket server for Python built on axum and fastwebsockets that echoes up to 14x more messages than a single Django Channels/Daphne process and accepts connection bursts far faster. | C | 🟡 Holds up in part |
| [**yawc (Yet Another WebSocket Crate)**](infinitefield-yawc.md) | WebSocket library with compression and HTTP/2 support; 1.25-1.41x tokio-tungstenite's throughput in its authors' run, with tuned buffers and batched replies. | C | 🟡 Holds up in part |
