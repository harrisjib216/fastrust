# rumqttc (MQTT client)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Redis, Cassandra and message-queue clients](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Async and blocking MQTT client for Rust; its published 18x lead over Paho Go compares 100 in-flight publishes with one at a time.

| | |
|---|---|
| **Beats** | Eclipse Paho Go client (paho.mqtt.golang 1.2.0) |
| **Claimed result** | 100-byte QoS 1 publishes to a broker on localhost: rumqttc async 317000 msg/s over 1000000 messages, rumqttc sync 185644, Paho Go 17000 over 100000 messages. That is 18.6x and 10.9x Paho Go (derived from page data). |
| **Workload** | One connection publishing 100-byte QoS 1 messages to hello/world topics on a broker at localhost:1883 and counting acknowledgements: 1,000,000 messages for rumqttc with up to 100 in flight; 100,000 for Paho Go, one at a time (Publish, then Wait). |
| **Metric** | throughput |
| **Toolchain** | cargo run --release; Go with paho.mqtt.golang 1.2.0 |
| **Measured** | 2021-01 |
| **Last commit** | 2026-05-01 |
| **Platforms** | Tokio (async client) and a blocking client; Linux, macOS, Windows |
| **Install** | cargo add rumqttc |
| **Links** | [repository](https://github.com/bytebeamio/rumqtt) · [documentation](https://docs.rs/rumqttc) · [benchmark](https://github.com/bytebeamio/rumqtt/blob/e886a788935d1b78a666b45124b9036cd6d14002/benchmarks/results/clients.txt) |

## Verdict

The repository's client benchmark shows rumqttc's async client at 317,000 msg/s against 17,000 for Paho Go, but the two programs do different things. rumqttc keeps up to 100 QoS 1 publishes in flight, while the Paho program waits for each publish's acknowledgement before sending the next, so the gap measures pipelining, not client efficiency. The runs also used different message counts, and no machine or broker is stated. No comparison with the Paho Rust or C clients was published.

**Why tier C:** First-party benchmark code and a results file are in the repository, but no hardware, broker or toolchain is stated, and the result file dates from January 2021.

## Skip it when

- Don't choose it over Paho on the strength of this benchmark; compare with the same in-flight window and message count

## How it is fast

The async client's event loop pipelines publishes up to the configured in-flight limit and matches acknowledgements as they arrive. The Paho Go program in the comparison did not pipeline, so the benchmark does not separate this from per-message cost.

## Problems with the evidence

- Paho Go's Publish returns a token that can be waited on later, so it can pipeline too; the benchmark program waits on each one before sending the next.
- The Paho Go throughput is computed with integer division of messages by milliseconds, so it is rounded down to a multiple of 1,000.
- Paho Rust benchmarks (pahosync, pahoasync) are commented out of the benchmark script.
- Results date from January 2021 (rumqttc 0.x of that time); rumqttc and the Paho clients have changed since.

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-08</summary>

> "id": "rumqtt-async",   "messages": 1000000,   "payload_size": 100,   "throughput": 317000
>
> — [github.com/bytebeamio/rumqtt/blob/e886a788935d1b78a666b45124b9036cd…](https://github.com/bytebeamio/rumqtt/blob/e886a788935d1b78a666b45124b9036cd6d14002/benchmarks/results/clients.txt)

> "id": "rumqtt-sync",   "messages": 1000000,   "payload_size": 100,   "throughput": 185644
>
> — [github.com/bytebeamio/rumqtt/blob/e886a788935d1b78a666b45124b9036cd…](https://github.com/bytebeamio/rumqtt/blob/e886a788935d1b78a666b45124b9036cd6d14002/benchmarks/results/clients.txt)

> "id": "paho-go",     "messages": 100000,     "payload_size": 100,     "throughput": 17000
>
> — [github.com/bytebeamio/rumqtt/blob/e886a788935d1b78a666b45124b9036cd…](https://github.com/bytebeamio/rumqtt/blob/e886a788935d1b78a666b45124b9036cd6d14002/benchmarks/results/clients.txt)

> github.com/eclipse/paho.mqtt.golang v1.2.0
>
> — [github.com/bytebeamio/rumqtt/blob/e886a788935d1b78a666b45124b9036cd…](https://github.com/bytebeamio/rumqtt/blob/e886a788935d1b78a666b45124b9036cd6d14002/benchmarks/go.mod)

> token := c.client.Publish("hello/world", 1, false, text) 		token.Wait()
>
> — [github.com/bytebeamio/rumqtt/blob/e886a788935d1b78a666b45124b9036cd…](https://github.com/bytebeamio/rumqtt/blob/e886a788935d1b78a666b45124b9036cd6d14002/benchmarks/clients/paho.go)

> throughputMillis := int64(c.total) / timeTaken
>
> — [github.com/bytebeamio/rumqtt/blob/e886a788935d1b78a666b45124b9036cd…](https://github.com/bytebeamio/rumqtt/blob/e886a788935d1b78a666b45124b9036cd6d14002/benchmarks/clients/paho.go)

> mqttoptions.set_inflight(100);
>
> — [github.com/bytebeamio/rumqtt/blob/e886a788935d1b78a666b45124b9036cd…](https://github.com/bytebeamio/rumqtt/blob/e886a788935d1b78a666b45124b9036cd6d14002/benchmarks/clients/rumqttasync.rs)

> let qos = QoS::AtLeastOnce;
>
> — [github.com/bytebeamio/rumqtt/blob/e886a788935d1b78a666b45124b9036cd…](https://github.com/bytebeamio/rumqtt/blob/e886a788935d1b78a666b45124b9036cd6d14002/benchmarks/clients/rumqttasync.rs)

> MqttOptions::new(id, "localhost", 1883);
>
> — [github.com/bytebeamio/rumqtt/blob/e886a788935d1b78a666b45124b9036cd…](https://github.com/bytebeamio/rumqtt/blob/e886a788935d1b78a666b45124b9036cd6d14002/benchmarks/clients/rumqttasync.rs)

> # cargo run --bin pahoasync --release | tee -a results/clients.txt # cargo run -q --bin pahosync --release | tee -a results/clients.txt go run clients/paho.go | tee -a results/clients.txt
>
> — [github.com/bytebeamio/rumqtt/blob/e886a788935d1b78a666b45124b9036cd…](https://github.com/bytebeamio/rumqtt/blob/e886a788935d1b78a666b45124b9036cd6d14002/benchmarks/clients/clients.sh)

</details>
