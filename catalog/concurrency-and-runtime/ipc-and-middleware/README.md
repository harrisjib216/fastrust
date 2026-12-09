# Inter-process communication and messaging middleware

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md)</sub>

**The default:** Unix domain sockets or pipes; DDS / ROS 2 rclcpp for robotics.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**busd (D-Bus broker)**](z-galaxy-busd.md) | Pure-Rust D-Bus broker that ties dbus-broker on method calls and beats it on signals (35% faster burst, 67% faster broadcast), far ahead of dbus-daemon. | A | ✅ Holds up |
| [**shared_memory + raw_sync (hand-rolled shared-memory ping-pong)**](elast0ny-shared-memory-rs.md) | Named shared-memory segments plus spin events in them; a hand-rolled ping-pong on these beat pipes and sockets by 28-65x for small messages in two independent tests, 2.7x at 1 MB. | B | ✅ Holds up |
| [**ipmpsc (shared-memory inter-process channel)**](dicej-ipmpsc.md) | A shared-memory, multi-producer single-consumer IPC channel that moved 4K video frames between processes 11.6x faster than ipc-channel in its author's 2020 benchmark. | C | ✅ Holds up |
| [**shmem-ipc (memfd-sealed shared-memory ring buffer for untrusted IPC on Linux)**](diwic-shmem-ipc.md) | Linux shared-memory SPSC ring for untrusted processes: 3x faster than a Unix socket pair for 64 KiB messages in its own benchmark. | C | ✅ Holds up |
| [**Cerulion (robotics runtime and rmw_cerulion)**](cerulion-inc-cerulion.md) | A Rust robotics runtime with loaned shared-memory messages and a ROS 2 rmw; it measures 4 µs round trips against stock ROS 2's 311 µs at 64 B and 11 ms at 1 MiB, but stays behind raw iceoryx2. | A | 🟡 Holds up in part |
| [**iceoryx2 (zero-copy shared-memory IPC)**](eclipse-iceoryx-iceoryx2.md) | Zero-copy shared-memory pub-sub, request-response and events between processes; 10-17x a Unix socket's round-trip speed for small and mid-size messages in an independent test, less for large ones. | B | 🟡 Holds up in part |
| [**Zenoh (pub/sub/query protocol and router)**](eclipse-zenoh-zenoh.md) | Pub/sub and query protocol with peer, client and router modes; well ahead of MQTT and Kafka, ahead of DDS on throughput and lossy links, behind DDS on latency over wired Ethernet. | B | 🟡 Holds up in part |
| [**dora-rs (dataflow robotics framework)**](dora-rs-dora.md) | Dataflow framework for robotics with Arrow messages and shared memory; much faster than ROS 2 for multi-megabyte messages in its own benchmark, slower than ROS 2 at 4-40 KB. | C | 🟡 Holds up in part |
| [**HORUS (robotics middleware)**](softmata-horus.md) | Robotics middleware that swaps DDS for shared-memory rings: 171 ns cross-process and 3.9x faster than iceoryx2 on small round trips, but its 30x over ROS 2 is cited, not measured. | C | 🟡 Holds up in part |
| [**Kaos (Disruptor-style ring buffers, shared-memory IPC and reliable UDP, against Aeron)**](bugthesystem-kaos.md) | Preview Rust take on Disruptor and Aeron; its UDP numbers against Aeron contradict each other between READMEs, and only driver mode is consistently ahead. | C | 🟡 Holds up in part |
| [**OMQ.rs (pure-Rust ZeroMQ)**](paddor-omq-rs.md) | Wire-compatible pure-Rust ZeroMQ; its write-up shows 1.9x libzmq on 128 B TCP PUSH/PULL but only 1.03x at 8 B, and the repository now publishes charts only. | D | 🟡 Holds up in part |
| [**zeroq (Rust shared-memory MPMC queue for Python, PyPI: zeroq)**](idkosilov-zeroq.md) | A Rust shared-memory bytes queue whose 'up to 90x faster than multiprocessing.Queue' is a same-process put/get chart. | D | 🟡 Holds up in part |
