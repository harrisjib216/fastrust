# mqtt5 (sans-I/O MQTTv5 packet serialization for Python, in Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (PyO3)` · `BSD-3-Clause` · 🟢 active

> Sans-I/O MQTTv5 packet reader/writer for Python written in Rust; 15x-17x faster to read and 5x-6x faster to write a publish packet than pure-Python mqttproto and zmqtt.

| | |
|---|---|
| **Beats** | mqttproto and zmqtt, pure-Python MQTTv5 packet encoders/decoders |
| **Claimed result** | QoS=1 publish, 256-byte payload: read mqtt5 132 ns vs mqttproto 2.19 μs and zmqtt 1.98 μs; write 224 ns vs 1.12 μs and 1.42 μs. README: serialization ~5x and deserialization ~20x faster; measured ratios 16.6x/15x read and 5x/6.3x write (ratios derived from page data) |
| **Workload** | Encoding and decoding one MQTTv5 PUBLISH packet (QoS 1, 256-byte payload) from Python |
| **Metric** | time per operation (pyperf) |
| **Measured** | 2026-04 |
| **Last commit** | 2026-08-09 |
| **Platforms** | CPython wheels from PyPI |
| **Install** | pip install mqtt5 |
| **Links** | [repository](https://github.com/empicano/mqtt5) · [documentation](https://github.com/empicano/mqtt5/blob/main/mqtt5/mqtt5.pyi) · [benchmark](https://github.com/empicano/mqtt5/blob/3868dae6bffab8bc26b521a653b272fefefd65e9/chart.vl.json) |

## Verdict

The chart data behind the README's claim shows a QoS 1 publish packet with a 256-byte payload read in 132 ns against 2.19 μs for mqttproto and 1.98 μs for zmqtt (16.6x and 15x), and written in 224 ns against 1.12 μs and 1.42 μs (5x and 6.3x). Writing matches the ~5x claim, but reading is 15x-17x rather than the README's ~20x, and only one packet type is charted.

**Why tier C:** First-party pyperf benchmark script in the repository; the chart has no hardware, Python version or date beyond its commit.

## Use it when

- You build an MQTT client or broker in Python and packet (de)serialization shows up in profiles
- You want strict validation of incoming and outgoing MQTTv5 packets

## Skip it when

- You need a full client with networking; mqtt5 only handles packets (see aiomqtt)
- Message rates are low enough that microseconds per packet do not matter

## How it is fast

Packet fields are validated and encoded or decoded in Rust into minimal wire format, avoiding per-field Python byte manipulation and object churn.

## What it costs

- Compiled wheel rather than pure Python

## Problems with the evidence

- One packet type in the published chart; no hardware or Python version
- The README rounds the read speedup up to ~20x

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> Serialization is ~5x faster and deserialization ~20x faster than comparable Python code:
>
> — [github.com/empicano/mqtt5/blob/3868dae6bffab8bc26b521a653b272fefefd…](https://github.com/empicano/mqtt5/blob/3868dae6bffab8bc26b521a653b272fefefd65e9/README.md)

> Reading/Writing a QoS=1 Publish packet with 256 bytes payload.
>
> — [github.com/empicano/mqtt5/blob/3868dae6bffab8bc26b521a653b272fefefd…](https://github.com/empicano/mqtt5/blob/3868dae6bffab8bc26b521a653b272fefefd65e9/README.md)

> "library": "mqtt5",         "group": "Read",         "operation": "mqtt5",         "time": 132,         "timeFormat": "132 ns"
>
> — [github.com/empicano/mqtt5/blob/3868dae6bffab8bc26b521a653b272fefefd…](https://github.com/empicano/mqtt5/blob/3868dae6bffab8bc26b521a653b272fefefd65e9/chart.vl.json)

> "library": "mqtt5",         "group": "Write",         "operation": "mqtt5",         "time": 224,         "timeFormat": "224 ns"
>
> — [github.com/empicano/mqtt5/blob/3868dae6bffab8bc26b521a653b272fefefd…](https://github.com/empicano/mqtt5/blob/3868dae6bffab8bc26b521a653b272fefefd65e9/chart.vl.json)

> "library": "mqttproto",         "group": "Read",         "operation": "mqttproto",         "time": 2190,         "timeFormat": "2.19 μs"
>
> — [github.com/empicano/mqtt5/blob/3868dae6bffab8bc26b521a653b272fefefd…](https://github.com/empicano/mqtt5/blob/3868dae6bffab8bc26b521a653b272fefefd65e9/chart.vl.json)

> "library": "mqttproto",         "group": "Write",         "operation": "mqttproto",         "time": 1120,         "timeFormat": "1.12 μs"
>
> — [github.com/empicano/mqtt5/blob/3868dae6bffab8bc26b521a653b272fefefd…](https://github.com/empicano/mqtt5/blob/3868dae6bffab8bc26b521a653b272fefefd65e9/chart.vl.json)

> "library": "zmqtt",         "group": "Read",         "operation": "zmqtt",         "time": 1980,         "timeFormat": "1.98 μs"
>
> — [github.com/empicano/mqtt5/blob/3868dae6bffab8bc26b521a653b272fefefd…](https://github.com/empicano/mqtt5/blob/3868dae6bffab8bc26b521a653b272fefefd65e9/chart.vl.json)

> "library": "zmqtt",         "group": "Write",         "operation": "zmqtt",         "time": 1420,         "timeFormat": "1.42 μs"
>
> — [github.com/empicano/mqtt5/blob/3868dae6bffab8bc26b521a653b272fefefd…](https://github.com/empicano/mqtt5/blob/3868dae6bffab8bc26b521a653b272fefefd65e9/chart.vl.json)

> runner = pyperf.Runner(add_cmdline_args=_add_cmdline_args)
>
> — [github.com/empicano/mqtt5/blob/3868dae6bffab8bc26b521a653b272fefefd…](https://github.com/empicano/mqtt5/blob/3868dae6bffab8bc26b521a653b272fefefd65e9/bench.py)

</details>
