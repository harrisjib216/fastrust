# Message brokers and MQTT

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md)</sub>

**The default:** Mosquitto or EMQX for MQTT; Apache Kafka for logs.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**Apache Iggy (message streaming server)**](apache-iggy.md) | Rust, io_uring, thread-per-core log streaming server; a VeloDB/LaserData run measured about 3x Kafka's throughput and a 2.5 ms vs ~40 ms p99 on one tuned node. | C | 🟡 Holds up in part |
| [**ChasquiMQ (Rust Redis Streams job queue with Node.js and Python bindings)**](jotarios-chasquimq.md) | Rust Redis Streams job queue that enqueues about 3.5x faster than BullMQ; consumption with Python handlers is roughly BullMQ's speed. | C | 🟡 Holds up in part |
| [**Fluvio (distributed streaming engine)**](fluvio-community-fluvio.md) | Rust streaming engine with WebAssembly stream processing; its vendor measured 1.5x Kafka's producer throughput and far lower P99, against an untuned single-node Kafka. | C | 🟡 Holds up in part |
| [**krabka (Kafka-compatible broker, formerly Crabka)**](krabka-io-krabka-broker.md) | Kafka-wire-compatible broker with its own KRaft quorum; its authors measure 131% of Apache Kafka 4.3.1's median max-rate throughput on one VM, with most of the gain on 100-byte messages. | C | 🟡 Holds up in part |
| [**RocketMQ-Rust (broker and gRPC proxy)**](mxsm-rocketmq-rust.md) | Rust reimplementation of Apache RocketMQ; matched or beat the Java broker in 23 of 26 cloud workloads, mostly by 1.0-1.7x, slower on replicated async sends. | C | 🟡 Holds up in part |
| [**RustKafka (Kafka-compatible broker)**](yuhuotech-rustkafka.md) | Very new Kafka-protocol broker in safe Rust; its author's single-VM run puts it 2% to 48% ahead of Kafka 4.4.0 on producer throughput and 4x on a cold read. | C | 🟡 Holds up in part |
| [**flashQ (job queue server with a BullMQ-style API)**](egeominotti-flashq.md) | A Rust job-queue server with a BullMQ-like API; claims 4-58x BullMQ's throughput, but its three published headline numbers disagree and the harness was deleted. | D | 🟡 Holds up in part |
| [**rumqttd (MQTT broker)**](bytebeamio-rumqtt-rumqttd.md) | Embeddable MQTT broker in Rust; its only published comparison is from 2017, for an earlier codebase, and shows it level with Mosquitto. | C | ❌ Doesn't hold up |
