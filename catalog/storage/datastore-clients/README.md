# Redis, Cassandra and message-queue clients

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md)</sub>

**The default:** redis-rs, cassandra-cpp (DataStax C++ driver), lapin or rdkafka, depending on the backend.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**kafka-crab-js (Kafka client for Node.js on Rust and librdkafka, against KafkaJS)**](flash-tecnologia-crab-js.md) | Kafka client for Node.js built on Rust, napi-rs and librdkafka that consumed small messages 1.98x faster than KafkaJS in batch mode and 1.40x faster one message at a time, with less JS heap. | A | ✅ Holds up |
| [**rumongo (napi-rs MongoDB read driver for Node.js)**](piyushbhangale-rumongo.md) | MongoDB read driver for Node in Rust: 1.6-3.7x faster find than the official driver and about 2x faster than Mongoose .lean(), on localhost. | A | ✅ Holds up |
| [**XQDB (kdb+/q IPC client with a Rust core, for Python and Node.js; xqdb on PyPI, @xbbg/xqdb on npm)**](xbbg-org-xqdb.md) | A Rust-core kdb+/q client that reads 100,000-row tables about 11-49x faster than node-q and jkdb in Node and 1.5-2.9x faster than kola in Python, with scalar round trips level. | C | ✅ Holds up |
| [**clickhouse-arrow (native-protocol ClickHouse client with Arrow)**](georgeleepatterson-clickhouse-arrow.md) | ClickHouse client over the native protocol with Arrow RecordBatch I/O; 1.1x to 1.45x faster than the official HTTP client in its own benchmark. | A | 🟡 Holds up in part |
| [**redust (async Redis client and RESP parser)**](appellation-redust.md) | A small async Redis client whose README shows parity with redis-rs on single commands and about 1.3x on 1000-command pipelines; its RESP parser is several times faster in isolation. | A | 🟡 Holds up in part |
| [**amqprs (async RabbitMQ / AMQP 0-9-1 client)**](gftea-amqprs.md) | Lock-free async RabbitMQ client; published twice as fast as lapin 2.1 with a third of the CPU in its author's 2023 test, but level with it on consuming. | C | 🟡 Holds up in part |
| [**dgraph-js-native (Neon wrapper of the dgraph-tonic Rust gRPC client, against dgraph-js)**](xanthous-tech-dgraph-js-native.md) | A 2020 Neon wrapper of a Rust gRPC Dgraph client that ran mutation transactions 1.2x to 2.1x faster than dgraph-js in single runs. | C | 🟡 Holds up in part |
| [**glide-mq (Node.js job queue on Valkey/Redis using the Rust valkey-glide client, against BullMQ)**](avifenesh-glide-mq.md) | BullMQ-style Node.js job queue that runs 9-38% more jobs per second than BullMQ on ElastiCache by completing and fetching jobs in one server-side call; the Rust part is the valkey-glide client. | C | 🟡 Holds up in part |
| [**kafkit-client (pure-Rust Kafka 4.x client)**](crates-io-crates-kafkit-client.md) | Young pure-Rust client for Kafka 4.x; its README reports 10x rdkafka's produce rate and 3.7x its consume rate in one local run that cannot be reproduced. | C | 🟡 Holds up in part |
| [**scylla (ScyllaDB Rust Driver, async CQL driver)**](scylladb-scylla-rust-driver.md) | Pure-Rust shard-aware CQL driver for ScyllaDB and Cassandra; about 3x faster than gocql in a 2021 run, level with the DataStax C++ driver in charts. | C | 🟡 Holds up in part |
| [**st-clickhouse (native-protocol ClickHouse client in Rust, with Python bindings)**](stellarrion-st-clickhouse-lib.md) | A native-TCP ClickHouse client in Rust that matches clickhouse-cpp and beats the HTTP clients; its big Python win comes from not materializing rows. | C | 🟡 Holds up in part |
| [**zangy (asyncio Redis client on redis-rs and Tokio)**](gelbpunkt-zangy.md) | Rust-backed asyncio Redis client, about 1.5x faster than redis-py on sequential commands; its huge parallel win reflects a pool-contention benchmark. | C | 🟡 Holds up in part |
| [**fred (async Redis and Valkey client)**](aembke-fred-rs.md) | Async Redis/Valkey client with automatic pipelining; its own benchmark had it level with redis-rs unpipelined, and its 10x lead came against a pooled, non-sharing redis-rs. | C | ❌ Doesn't hold up |
| [**rumqttc (MQTT client)**](bytebeamio-rumqtt-rumqttc.md) | Async and blocking MQTT client for Rust; its published 18x lead over Paho Go compares 100 in-flight publishes with one at a time. | C | ❌ Doesn't hold up |
| [**cdrs-tokio (pure-Rust Cassandra/ScyllaDB driver)**](krojew-cdrs-tokio.md) | A configurable pure-Rust Cassandra driver whose only published benchmark, chart-only from 2021, shows it level with or behind cassandra-cpp rather than faster. | D | ❌ Doesn't hold up |
