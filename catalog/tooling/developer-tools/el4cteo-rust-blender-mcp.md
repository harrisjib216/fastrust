# rust-blender-mcp (Model Context Protocol server for Blender, in Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Blender MCP server with typed tools and transactions; tool calls 8.5x-212x faster than mcp-for-blender in the author's chart, though the two sides come from different runs.

| | |
|---|---|
| **Beats** | mcp-for-blender 2.4.1 (ahujasid's Python Blender MCP server) |
| **Claimed result** | rust-blender-mcp vs mcp-for-blender 2.4.1: startup 19 ms against 1.0 s; a line of Python 1.3 ms against 53 ms; reading the scene 0.25 ms against 53 ms; viewport screenshot 50 ms against 424 ms; 100 objects built in 440 ms against 5.5 s. |
| **Workload** | MCP tool calls from a client to Blender: server startup to tool list, executing one line of Python, reading the scene, taking a viewport screenshot, and creating 100 objects with one call each |
| **Metric** | latency per operation (ms), Rust rows median of 3 |
| **OS** | Windows 11 |
| **Toolchain** | Blender 5.3 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Windows, Linux, macOS; Blender 4.2 or newer |
| **Install** | cargo install rust-blender-mcp (or npm install -g @el4cteo/rust-blender-mcp), then rust-blender-mcp install |
| **Links** | [repository](https://github.com/EL4CTEO/rust-blender-mcp) · [documentation](https://github.com/EL4CTEO/rust-blender-mcp/blob/a54655ba1d94d91bd741008cbd6c3bf3ae7f8e13/README.md) · [benchmark](https://github.com/EL4CTEO/rust-blender-mcp/blob/a54655ba1d94d91bd741008cbd6c3bf3ae7f8e13/README.md) |

## Verdict

Measured over MCP stdio on the same Blender 5.3 under Windows 11, server start to tool list took 19 ms vs 1.0 s, running a line of Python 1.3 ms vs 53 ms, reading the scene 0.25 ms vs 53 ms, a viewport screenshot 50 ms vs 424 ms and building 100 objects 440 ms vs 5.5 s, i.e. 8.5x-212x per the chart. The direction is convincing, but the README says the Rust rows were re-measured for this release on a headless Blender while the Python server's rows come from an earlier run, so the two sides were not measured together; the '30x faster tool calls' headline matches no single row.

**Why tier C:** First-party; the harness (docs/bench.mjs) and chart data are public and versions are stated, but the compared rows come from different runs and Blender setups, and no hardware is given.

## Use it when

- An AI agent drives Blender through many small tool calls and per-call latency adds up

## Skip it when

- You depend on mcp-for-blender's specific tools or its third-party asset integrations

## How it is fast

A native server that starts in milliseconds and talks to a Blender extension over a local socket with a token handshake, exposing typed tools (and a batch of up to 200) so most operations avoid generating and executing Python scripts per call.

## What it costs

- Python execution is under a guarded policy (or disabled), which can block scripts an agent writes

## Problems with the evidence

- Rust rows re-measured on headless Blender for this release; Python-server rows are from an earlier run
- No hardware stated; Windows only
- The 30x headline is not one of the measured rows

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> <p align="center"><b>Blender MCP, in Rust. 30x faster tool calls.</b></p>
>
> — [github.com/EL4CTEO/rust-blender-mcp/blob/a54655ba1d94d91bd741008cbd…](https://github.com/EL4CTEO/rust-blender-mcp/blob/a54655ba1d94d91bd741008cbd6c3bf3ae7f8e13/README.md)

> Startup 19 ms against 1.0 s, a line of Python 1.3 ms against 53 ms, reading the scene 0.25 ms against 53 ms, a viewport screenshot 50 ms against 424 ms, 100 objects built in 440 ms against 5.5 s
>
> — [github.com/EL4CTEO/rust-blender-mcp/blob/a54655ba1d94d91bd741008cbd…](https://github.com/EL4CTEO/rust-blender-mcp/blob/a54655ba1d94d91bd741008cbd6c3bf3ae7f8e13/README.md)

> Measured against [mcp-for-blender](https://github.com/ahujasid/mcp-for-blender) 2.4.1 with both servers on the same Blender 5.3 (Windows 11).
>
> — [github.com/EL4CTEO/rust-blender-mcp/blob/a54655ba1d94d91bd741008cbd…](https://github.com/EL4CTEO/rust-blender-mcp/blob/a54655ba1d94d91bd741008cbd6c3bf3ae7f8e13/README.md)

> Startup, scripts, scene reads and building were re-measured for this release on a headless Blender; the screenshot and Python server rows are from the earlier run.
>
> — [github.com/EL4CTEO/rust-blender-mcp/blob/a54655ba1d94d91bd741008cbd…](https://github.com/EL4CTEO/rust-blender-mcp/blob/a54655ba1d94d91bd741008cbd6c3bf3ae7f8e13/README.md)

> ("Read the scene", 0.25, 53, PY, "53 ms", "0.25 ms", "212x"),     ("Viewport screenshot", 50, 424, PY, "424 ms", "50 ms", "8.5x"),
>
> — [github.com/EL4CTEO/rust-blender-mcp/blob/a54655ba1d94d91bd741008cbd…](https://github.com/EL4CTEO/rust-blender-mcp/blob/a54655ba1d94d91bd741008cbd6c3bf3ae7f8e13/docs/speed_chart.py)

> "Rust rows re-measured for this release on a headless Blender (median of 3 runs).",
>
> — [github.com/EL4CTEO/rust-blender-mcp/blob/a54655ba1d94d91bd741008cbd…](https://github.com/EL4CTEO/rust-blender-mcp/blob/a54655ba1d94d91bd741008cbd6c3bf3ae7f8e13/docs/speed_chart.py)

</details>
