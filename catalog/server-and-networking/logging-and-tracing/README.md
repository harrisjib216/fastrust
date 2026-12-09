# Logging and tracing

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md)</sub>

**The default:** tracing with tracing-subscriber, or log with env_logger.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**low-latency-log (async logger, against fast_log, ftlog, spdlog-rs and C++ Quill)**](wang-lp-low-latency-log.md) | Async Rust logger with a 58 ns median call and 4.6M msgs/s, 4-6x lower latency than fast_log, ftlog and spdlog-rs; Quill is still faster. | A | ✅ Holds up |
| [**InqJet (low-latency logging, against tracing)**](abso1ut3zer0-inqjet.md) | Logging macros that copy raw arguments into a ring buffer and format on a background thread: 3-20x lower per-call latency than tracing's non-blocking appender. | C | ✅ Holds up |
| [**json-subscriber (JSON layer for tracing)**](mladedav-json-subscriber.md) | Drop-in JSON logging layer for tracing; in its own Criterion runs spans and events cost 48%-89% less time than tracing-subscriber's JSON formatter. | C | ✅ Holds up |
| [**LogXide (stdlib-compatible Python logging with Rust handlers)**](indosaram-logxide.md) | A drop-in replacement for Python's logging whose Rust file handlers write records about 5-14x faster than the stdlib's, falling back to stdlib behaviour for features it does not replicate. | C | ✅ Holds up |
| [**fast_log (asynchronous log backend)**](rbatis-fast-log.md) | Channel-based log-crate backend; its 'extreme speed' has no baseline, and an independent run puts it 2.8x ahead of tracing's non_blocking writer on average with large stalls. | A | 🟡 Holds up in part |
| [**fastrace (formerly minitrace)**](fast-fastrace.md) | Span-based tracing library whose '100x faster than tracing' comes from 2022 runs on the slowest of four VMs; elsewhere 29-36x at 100 spans and about 5x for one span. | A | 🟡 Holds up in part |
| [**spdlog-rs**](spriteovo-spdlog-rs.md) | spdlog-style logger whose 12x lead over tracing for file logging is buffered vs unbuffered writes; async to async it is 2.9x, and slower with logging off. | A | 🟡 Holds up in part |
| [**ticklog (deferred binary logging)**](tensorbinge-ticklog.md) | Deferred binary logger for hot paths; 39-50x lower per-call latency than env_logger in its own benchmark, by moving formatting to a background thread. | A | 🟡 Holds up in part |
| [**ftlog (asynchronous log backend)**](nonconvextech-ftlog.md) | Asynchronous log-crate backend that hands records to a logger thread; its 'few times faster' than env_logger times only the hand-off, and is 1.15-1.43x against a buffered env_logger on EPYC. | B | 🟡 Holds up in part |
| [**slog (structured logging, with the slog-async drain)**](slog-rs-slog.md) | Structured logging built from composable drains; 1.4-1.9x faster per call than tracing's fmt subscriber on a Xeon, but slower than env_logger. | B | 🟡 Holds up in part |
| [**fastlogging-rs (multi-language logging core)**](brmmm3-fastlogging-rs.md) | Rust logging core with Python, Java, Go and C bindings; about 8-12x faster than Python logging to files per its README, not the 147-207x of its launch post. | C | 🟡 Holds up in part |
| [**FlashLog (async logger, against tracing, slog, fern, ftlog and fast_log)**](junbeoml22-flashlog.md) | Lazy async logger with 30-40 ns caller-side cost; its 100x lead over tracing is against a synchronous file writer. | C | 🟡 Holds up in part |
| [**quicklog (deferred-formatting logger)**](ghpr-asia-quicklog.md) | Single-threaded logger that defers formatting and I/O to flush!(), cutting call-site latency to about 100 ns where formatting tracing takes about 22 µs. | C | 🟡 Holds up in part |
| [**log_nonblock**](ovr-log-nonblock.md) | log facade backend that hands records to a writer thread, so the caller returns 12x sooner than with simple_logger, though total output time is only about 1.5x better. | D | 🟡 Holds up in part |
| [**pino-rs (Rust pino-compatible logger with Node.js bindings, against pino)**](darwin808-pino-rs.md) | Rust reimplementation of pino with Node.js bindings whose 'faster than pino.js' headline is contradicted by its own with-fields result and by the repository's benchmark page, which has it 2.4x slower. | C | ❌ Doesn't hold up |
| [**rlg (near-lock-free structured logging)**](sebastienrousseau-rlg.md) | Structured logger that enqueues records into a 65,536-slot ring buffer for a flusher thread; costs the caller about what tracing::info! does. | C | ❌ Doesn't hold up |
| [**rust-loguru**](j-raghavan-rust-loguru.md) | Loguru-style logging API for Rust; its speed lead over log and tracing comes from benchmarking a handler that discards records unformatted. | C | ❌ Doesn't hold up |
