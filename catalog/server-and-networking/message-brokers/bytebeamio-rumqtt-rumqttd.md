# rumqttd (MQTT broker)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Message brokers and MQTT](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Embeddable MQTT broker in Rust; its only published comparison is from 2017, for an earlier codebase, and shows it level with Mosquitto.

| | |
|---|---|
| **Beats** | Mosquitto 1.4.11 and emqttd 2.1.2 (EMQX's predecessor), in 2017 |
| **Claimed result** | 2017, one million QoS 1 publishes to a wildcard subscriber on the same machine: publishes took 3m35.521259143s on rumqttd, 3m41.531635728s on Mosquitto 1.4.11 and 5m21.976169243s on emqttd 2.1.2. rumqttd was 1.03x faster than Mosquitto and 1.49x faster than emqttd (derived from page data). |
| **Workload** | Subscribe to a wildcard topic, then publish 1,000,000 QoS 1 messages and wait for their acknowledgements, against a broker on the same laptop; one run per broker. |
| **Metric** | time |
| **Hardware** | MacBook Air (13-inch, Early 2014), 1.4 GHz Intel Core i5, 4 GB DDR3 |
| **Measured** | 2017-07-23 |
| **Last commit** | 2026-05-01 |
| **Platforms** | Tokio; Linux, macOS, Windows |
| **Install** | cargo add rumqttd (library), or cargo install rumqttd |
| **Links** | [repository](https://github.com/bytebeamio/rumqtt) · [documentation](https://docs.rs/rumqttd) · [benchmark](https://github.com/tekjar/rumqttd/blob/15b8f9b4221d0e636a2b6393e743895fb0c976aa/README.md) |

## Verdict

The README calls rumqttd a high performance MQTT broker, but no comparison of the current broker with Mosquitto or EMQX has been published. The only head-to-head is from July 2017, for an earlier rumqttd in a repository that is no longer developed. In that test it was level with Mosquitto 1.4.11 (3% faster, one run on a 2014 MacBook Air) and 1.5x faster than emqttd 2.1.2. The broker was redesigned in bytebeamio/rumqtt from 2020, and no independent MQTT broker benchmark found includes it.

**Why tier C:** First-party log output from one run per broker, with the laptop stated but neither the load tool nor the broker configurations, for a codebase that has since been replaced.

## Use it when

- You want an MQTT broker embedded as a library in a Rust program; pick it for that, not for speed

## Skip it when

- You are choosing a broker for throughput: there is no current comparison with Mosquitto, EMQX or NanoMQ to back it

## How it is fast

Connection I/O runs on Tokio, and a router thread keeps published data in logs that subscribed connections read from, so the work spreads over several threads where Mosquitto runs one event loop. No published measurement shows what this buys over Mosquitto or EMQX.

## What it costs

- Smaller feature set than EMQX (no built-in rule engine or broad plugin ecosystem).

## Problems with the evidence

- The 2017 numbers are for tekjar/rumqttd, whose README now says there is no more development there; the rumqttd on crates.io (published from May 2020) was rebuilt in bytebeamio/rumqtt around a router that stores data in logs.
- Mosquitto 1.4.11 and emqttd 2.1.2 are many releases old; Mosquitto is now 2.x and emqttd became EMQX.
- One run per broker on a 4 GB laptop, with the load generator on the same machine and the broker settings not given.
- EMQX's and others' published MQTT broker benchmarks cover Mosquitto, NanoMQ, EMQX and VerneMQ but not rumqttd.

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-08</summary>

> Rumqttd is a high performance MQTT broker written in Rust.
>
> — [github.com/bytebeamio/rumqtt/blob/e886a788935d1b78a666b45124b9036cd…](https://github.com/bytebeamio/rumqtt/blob/e886a788935d1b78a666b45124b9036cd6d14002/rumqttd/README.md)

> ## No more development here. Follow [this](https://github.com/bytebeamio/rumqtt) repo for progress
>
> — [github.com/tekjar/rumqttd/blob/15b8f9b4221d0e636a2b6393e743895fb0c9…](https://github.com/tekjar/rumqttd/blob/15b8f9b4221d0e636a2b6393e743895fb0c976aa/README.md)

> High performance tokio based rust mqtt broker
>
> — [github.com/tekjar/rumqttd/blob/15b8f9b4221d0e636a2b6393e743895fb0c9…](https://github.com/tekjar/rumqttd/blob/15b8f9b4221d0e636a2b6393e743895fb0c976aa/README.md)

> Subscribe to a wildcard topic & publish 1 million qos1 messages (and wait for acks) to the broker on local machine
>
> — [github.com/tekjar/rumqttd/blob/15b8f9b4221d0e636a2b6393e743895fb0c9…](https://github.com/tekjar/rumqttd/blob/15b8f9b4221d0e636a2b6393e743895fb0c976aa/README.md)

> model: MacBook Air (13-inch, Early 2014) processor: 1.4 GHz Intel Core i5 memory: 4 GB 1600 MHz DDR3
>
> — [github.com/tekjar/rumqttd/blob/15b8f9b4221d0e636a2b6393e743895fb0c9…](https://github.com/tekjar/rumqttd/blob/15b8f9b4221d0e636a2b6393e743895fb0c976aa/README.md)

> **mosquitto (1.4.11)**
>
> — [github.com/tekjar/rumqttd/blob/15b8f9b4221d0e636a2b6393e743895fb0c9…](https://github.com/tekjar/rumqttd/blob/15b8f9b4221d0e636a2b6393e743895fb0c976aa/README.md)

> 2017/07/23 22:42:59 time taken for publishes = 3m41.531635728s
>
> — [github.com/tekjar/rumqttd/blob/15b8f9b4221d0e636a2b6393e743895fb0c9…](https://github.com/tekjar/rumqttd/blob/15b8f9b4221d0e636a2b6393e743895fb0c976aa/README.md)

> 2017/07/23 22:43:00 incoming pub count = 1000000. time taken for incoming pubs = 3m42.242271385s
>
> — [github.com/tekjar/rumqttd/blob/15b8f9b4221d0e636a2b6393e743895fb0c9…](https://github.com/tekjar/rumqttd/blob/15b8f9b4221d0e636a2b6393e743895fb0c976aa/README.md)

> 2017/07/23 22:35:12 time taken for publishes = 3m35.521259143s
>
> — [github.com/tekjar/rumqttd/blob/15b8f9b4221d0e636a2b6393e743895fb0c9…](https://github.com/tekjar/rumqttd/blob/15b8f9b4221d0e636a2b6393e743895fb0c976aa/README.md)

> 2017/07/23 22:35:13 incoming pub count = 1000000. time taken for incoming pubs = 3m36.247010478s
>
> — [github.com/tekjar/rumqttd/blob/15b8f9b4221d0e636a2b6393e743895fb0c9…](https://github.com/tekjar/rumqttd/blob/15b8f9b4221d0e636a2b6393e743895fb0c976aa/README.md)

> **emqttd (2.1.2)**
>
> — [github.com/tekjar/rumqttd/blob/15b8f9b4221d0e636a2b6393e743895fb0c9…](https://github.com/tekjar/rumqttd/blob/15b8f9b4221d0e636a2b6393e743895fb0c976aa/README.md)

> 2017/07/23 22:50:09 time taken for publishes = 5m21.976169243s
>
> — [github.com/tekjar/rumqttd/blob/15b8f9b4221d0e636a2b6393e743895fb0c9…](https://github.com/tekjar/rumqttd/blob/15b8f9b4221d0e636a2b6393e743895fb0c976aa/README.md)

> - Router: Data storage + routing logic. Connections (links) forward data to router
>
> — [github.com/bytebeamio/rumqtt/blob/e886a788935d1b78a666b45124b9036cd…](https://github.com/bytebeamio/rumqtt/blob/e886a788935d1b78a666b45124b9036cd6d14002/rumqttd/architecture.md)

</details>
