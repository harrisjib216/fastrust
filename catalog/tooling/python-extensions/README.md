# Rust-powered Python packages

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md)</sub>

**The default:** The Python standard library module, or the common pure-Python or C package for the job (json, msgpack, tomllib, uvicorn/gunicorn, bleach, jsonschema).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**css-inline (CSS inliner for HTML email, Python package)**](stranger6667-css-inline.md) | Rust-backed CSS inliner for HTML email; 16x-38x faster than premailer on emails and 993x on a large page, in its own reproducible benchmark. | A | ✅ Holds up |
| [**Granian (Python HTTP server for ASGI, WSGI and RSGI apps)**](emmett-framework-granian.md) | Rust HTTP server for Python web apps; 2.5x Uvicorn and 13.7x Gunicorn on small responses in its own benchmark, 1.2x-1.4x Uvicorn in TechEmpower. | A | ✅ Holds up |
| [**rsloop (asyncio event loop)**](rustedbytes-rsloop.md) | asyncio event loop in Rust on io_uring; by its own benchmarks 1.3x-3x stock asyncio and level with uvloop overall, behind it on TLS. | A | ✅ Holds up |
| [**orjson (JSON for Python)**](ijl-orjson.md) | Rust-implemented JSON library for Python; about 11-14x faster than the standard json module at serializing and 2-6x at parsing in its own tables, 6.8x and 2.0x in an independent run. | B | ✅ Holds up |
| [**rtoml (TOML for Python)**](samuelcolvin-rtoml.md) | Rust-backed TOML library for Python; independently about 4x faster than the standard library's tomllib at loading, and the fastest dumper measured. | B | ✅ Holds up |
| [**jsonschema-rs (JSON Schema validator, Python package)**](stranger6667-jsonschema-python.md) | Python bindings to the Rust jsonschema crate; hundreds of times faster than the pure-Python jsonschema on real API documents in its own benchmark. | C | ✅ Holds up |
| [**mappy-rs (multithreaded minimap2 for Python)**](adoni5-mappy-rs.md) | PyO3 binding to minimap2 through minimap2-rs with a multithreaded batch mapping API; 2.84x faster than mappy with 5 threads on a 4-core laptop, and no faster on one thread. | C | ✅ Holds up |
| [**nh3 (HTML sanitizer for Python, ammonia bindings)**](messense-nh3.md) | Python bindings to the Rust ammonia HTML sanitizer; about 20x faster than bleach on one page in its README. | C | ✅ Holds up |
| [**rapidvalidators**](vivekkalyanarangan30-rapidvalidators.md) | Drop-in Rust (PyO3) replacement for Python's validators package, 19-47x faster on the 10 validators benchmarked. | C | ✅ Holds up |
| [**ormsgpack (MessagePack for Python)**](ormsgpack-ormsgpack.md) | orjson-derived MessagePack library for Python; independently 2.5x faster than msgpack at packing but about even at unpacking. | B | 🟡 Holds up in part |
| [**pydantic-core (Pydantic V2's validation and serialization core)**](pydantic-pydantic-core.md) | The Rust core behind Pydantic V2; an independent benchmark has it about 6x faster than Pydantic V1, not the 17x its README states. | B | 🟡 Holds up in part |
| [**RLoop (asyncio event loop)**](gi0baro-rloop.md) | asyncio event loop in Rust on mio; independently 1.5x-2.9x stock asyncio on loop and echo microbenchmarks but 1.1x-1.2x in real HTTP servers, where uvloop was faster. | B | 🟡 Holds up in part |
| [**Robyn (Python web framework with a Rust runtime)**](sparckles-robyn.md) | Python web framework on a Rust HTTP runtime; 3.5x FastAPI in the TechEmpower round it cites, 1.3x on plaintext and slightly slower on JSON in the next one. | B | 🟡 Holds up in part |
| [**InterpN (N-dimensional interpolation, Rust with Python bindings)**](jlogan03-interpn.md) | Allocation-free N-dimensional grid interpolation; vs SciPy it is 20x to 234x faster per single point and 6x to 15x in batches for linear, but cubic falls level in 5 and 6 dimensions. | C | 🟡 Holds up in part |
| [**obstore (Python object storage client)**](developmentseed-obstore.md) | Python S3/GCS/Azure client built on Rust's object_store; 1.5x-2.9x the throughput of aioboto3 for many small concurrent async reads, about even for large ones. | C | 🟡 Holds up in part |
| [**sourmash_plugin_branchwater (multithreaded sourmash commands)**](sourmash-bio-sourmash-plugin-branchwater.md) | Multithreaded Rust versions of sourmash sketch, search and gather; the one published example is 20x faster gather on 64 cores, short of the 'hundreds to thousands of times' in its docs. | C | 🟡 Holds up in part |
| [**warp_cache (Python caching decorator)**](toloco-warp-cache.md) | Thread-safe SIEVE cache decorator for Python in Rust; 25x faster than cachetools but slower than functools.lru_cache on one thread. | C | 🟡 Holds up in part |
