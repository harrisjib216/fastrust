# Zenoh (pub/sub/query protocol and router)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Inter-process communication and messaging middleware](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust (zenoh-c, zenoh-cpp, Python, Kotlin bindings; zenoh-pico in C for microcontrollers)` · `EPL-2.0 OR Apache-2.0` · 🟢 active

> Pub/sub and query protocol with peer, client and router modes; well ahead of MQTT and Kafka, ahead of DDS on throughput and lossy links, behind DDS on latency over wired Ethernet.

| | |
|---|---|
| **Beats** | DDS, the ROS 2 default (Eclipse Cyclone DDS, eProsima Fast DDS); also MQTT (Mosquitto 2.0.15) and Kafka 3.2.1 brokers |
| **Claimed result** | NTU (Zenoh 0.7.0-rc vs Cyclone DDS, Mosquitto, Kafka; Ryzen 7 5800X, one machine): at 8-byte payloads Zenoh peer mode has '~2x' DDS's throughput and '65x and 130x' Kafka's and MQTT's; peak 67 Gbps vs about 26 Gpbs for DDS. 64-byte latency in µs, one machine / two machines: Zenoh P2P 10 / 16, Cyclone DDS 8 / 37, MQTT 27 / 45, Kafka 73 / 81. TIERS (ROS 2 hosts bridged over Zenoh, mean latency in ms): over Ethernet, Array1k 1.29 for Cyclone DDS vs 1.98 for Zenoh-TCP and Array1m 19.28 vs 32.88; over Wi-Fi, Array1k 51.40 vs 14.82, and at Array1m DDS delivered nothing while Zenoh averaged 5960.16. RWTH (Intel NUCs, 1 Gbit Ethernet), one-to-one IMU messages: Fast DDS 0.487 ms vs Zenoh 3.170 ms; discovery 11.631 ms for Zenoh vs 51.624 ms for Fast DDS. Zenoh's latency is 1.25x Cyclone DDS's on one machine and 0.43x across two in the NTU test, 1.5x and 1.7x over Ethernet in the TIERS test, and 6.5x Fast DDS's in the RWTH test (derived from page data). |
| **Workload** | NTU: back-to-back publish throughput from 8 B to 512 MB and 64-byte ping-pong latency (half the median round trip), on one machine and across two over 100 GbE; Zenoh in peer and routed mode. TIERS: ROS 2 performance_test at 10 Hz, 1 KB to 2 MB arrays and point clouds, between two hosts over Ethernet, Wi-Fi and 4G, Cyclone DDS inside each host and Zenoh or MQTT between hosts. RWTH: IMU, camera and lidar messages across one to four NUCs in several topologies. |
| **Metric** | throughput and latency |
| **Hardware** | NTU: AMD Ryzen 7 5800X fixed at 4.0 GHz, 32 GiB, 100 Gb Ethernet. TIERS: Ryzen 7 5800H and Core i3-1215U hosts, Core i7-9700K broker. RWTH: Intel NUCs with Core i5-7260U, 1 Gbit Ethernet |
| **OS** | Ubuntu 20.04 (NTU 20.04.3 LTS) |
| **Toolchain** | NTU: Zenoh 0.7.0-rc, reliability BestEffort for latency; rustc not stated |
| **Measured** | 2023-03 |
| **Last commit** | 2026-12-01 |
| **Platforms** | Linux, macOS, Windows; zenoh-pico for embedded targets |
| **Install** | cargo add zenoh |
| **Links** | [repository](https://github.com/eclipse-zenoh/zenoh) · [documentation](https://docs.rs/zenoh) · [benchmark](https://zenoh.io/blog/2023-03-21-zenoh-vs-mqtt-kafka-dds/) |

## Verdict

The headline study (NTU, published on zenoh.io) holds up against MQTT and Kafka and shows 2x Cyclone DDS's single-machine throughput, but DDS had lower latency on one machine there. Two independent studies are mixed: in a peer-reviewed ROS 2 comparison Cyclone DDS had lower latency than Zenoh on Ethernet at every message size but one (a tie at 64 KB), while Zenoh did better on Wi-Fi and 4G; an automotive study found Fast DDS 6.5x faster than Zenoh for small one-to-one messages, but Zenoh faster at discovery and more robust at high data rates.

**Why tier B:** The NTU team is a Zenoh user, not its developer, and states machines, versions and settings, with benchmark code in Zenoh's performance-test project; its results were published on zenoh.io and arXiv (no journal). The TIERS study is independent and peer-reviewed (J Intell Robot Syst, 2024); the RWTH study is independent with the testbed stated. None gives a rustc version.

## Use it when

- Robots or vehicles talk over Wi-Fi, 4G or across sites, where the TIERS study found Zenoh's latency and delivery better than DDS
- You are replacing MQTT or Kafka for device-to-device messaging and want peer-to-peer or routed topologies
- High data rates across several hosts, where the RWTH study found Fast DDS dropping messages and Zenoh still delivering

## Skip it when

- The lowest latency on a wired LAN or a single host matters most: Cyclone DDS was lower in the NTU single-machine test and on Ethernet in the TIERS test, and Fast DDS in the RWTH one-to-one test
- You need DDS QoS policies; the RWTH authors found Zenoh's reliable setting did not change transmission behaviour

## How it is fast

A compact wire protocol with small per-message headers, batching of small messages into one frame, and peer-to-peer sessions that skip a broker; the Rust implementation runs on Tokio. Reliability is handled per hop over TCP or QUIC instead of DDS's RTPS acknowledgments, which helps on lossy wireless links but adds latency compared with DDS over UDP on a clean wire.

## What it costs

- Higher memory and CPU use than Fast DDS in the RWTH measurements.
- Not wire-compatible with DDS; ROS 2 needs rmw_zenoh or a bridge.

## Problems with the evidence

- The NTU numbers are from Zenoh 0.7.0-rc in 2023; Zenoh has been substantially reworked through 1.x since then, and no newer independent comparison was found.
- The NTU blog was hosted by the Zenoh project and uses Zenoh's own performance-test programs; its prose swaps the MQTT and Kafka latencies (the table says Kafka 73 µs, MQTT 27 µs).
- NTU's best latency figure (5 µs) is zenoh-pico, the C implementation using UDP multicast, not the Rust crate.
- In the TIERS study ROS 2 still used Cyclone DDS inside each host and Zenoh only between hosts (through a bridge), so its Zenoh numbers include a DDS hop; the Zenoh version is not stated.
- The RWTH study measured Zenoh through its C++ API; its code was to be released on acceptance.

## Evidence

<details>
<summary>26 quotes from the sources, checked 2026-12-08</summary>

> The results show that Zenoh outperforms the others with impressive performance numbers.
>
> — [arxiv.org/abs/2303.09419](https://arxiv.org/abs/2303.09419)

> This instalment features a blog contributed by a team of researchers from the prestigious National Taiwan University (NTU) .
>
> — [zenoh.io/blog/2023-03-21-zenoh-vs-mqtt-kafka-dds/](https://zenoh.io/blog/2023-03-21-zenoh-vs-mqtt-kafka-dds/)

> CPU AMD Ryzen 7 5800X running at a fixed frequency of 4.0 GHz
>
> — [zenoh.io/blog/2023-03-21-zenoh-vs-mqtt-kafka-dds/](https://zenoh.io/blog/2023-03-21-zenoh-vs-mqtt-kafka-dds/)

> For Zenoh, the test programs use version 0.7.0-rc
>
> — [zenoh.io/blog/2023-03-21-zenoh-vs-mqtt-kafka-dds/](https://zenoh.io/blog/2023-03-21-zenoh-vs-mqtt-kafka-dds/)

> Eclipse Mosquitto version 2.0.15
>
> — [zenoh.io/blog/2023-03-21-zenoh-vs-mqtt-kafka-dds/](https://zenoh.io/blog/2023-03-21-zenoh-vs-mqtt-kafka-dds/)

> the official broker 3.2.1
>
> — [zenoh.io/blog/2023-03-21-zenoh-vs-mqtt-kafka-dds/](https://zenoh.io/blog/2023-03-21-zenoh-vs-mqtt-kafka-dds/)

> Zenoh peer mode achieves ~2x higher performance compared to that of DDS and 65x and 130x for Kafka and MQTT at the payload size of 8 bytes.
>
> — [zenoh.io/blog/2023-03-21-zenoh-vs-mqtt-kafka-dds/](https://zenoh.io/blog/2023-03-21-zenoh-vs-mqtt-kafka-dds/)

> The peer mode Zenoh P2P can reach up to 67 Gbps. For DDS, the highest throughput achieved is about 26 Gpbs.
>
> — [zenoh.io/blog/2023-03-21-zenoh-vs-mqtt-kafka-dds/](https://zenoh.io/blog/2023-03-21-zenoh-vs-mqtt-kafka-dds/)

> The tested payload size is fixed at 64 bytes
>
> — [zenoh.io/blog/2023-03-21-zenoh-vs-mqtt-kafka-dds/](https://zenoh.io/blog/2023-03-21-zenoh-vs-mqtt-kafka-dds/)

> Kafka 73 81 MQTT 27 45 Cyclone DDS 8 37 Zenoh brokered 21 41 Zenoh P2P 10 16 Zenoh-pico 5 13
>
> — [zenoh.io/blog/2023-03-21-zenoh-vs-mqtt-kafka-dds/](https://zenoh.io/blog/2023-03-21-zenoh-vs-mqtt-kafka-dds/)

> MQTT and Kafka have a latency of 73 µs and 27 µs, respectively.
>
> — [zenoh.io/blog/2023-03-21-zenoh-vs-mqtt-kafka-dds/](https://zenoh.io/blog/2023-03-21-zenoh-vs-mqtt-kafka-dds/)

> One noticeable thing is that Cyclone DDS performed the best in the latency tests of the single-machine scenario, due to its use of the UDP multicast transport mechanism.
>
> — [zenoh.io/blog/2023-03-21-zenoh-vs-mqtt-kafka-dds/](https://zenoh.io/blog/2023-03-21-zenoh-vs-mqtt-kafka-dds/)

> Our results show that CycloneDDS performs better under Ethernet while Zenoh performs better under Wi-Fi and 4G.
>
> — [arxiv.org/abs/2309.07496](https://arxiv.org/abs/2309.07496)

> J Intell Robot Syst 110, 162 (2024)
>
> — [arxiv.org/abs/2309.07496](https://arxiv.org/abs/2309.07496)

> Notably, the RMW is DDS in all experiments.
>
> — [arxiv.org/html/2309.07496v4](https://arxiv.org/html/2309.07496v4)

> Mean latency (ms) with Ethernet ROS Message CycloneDDS Zenoh-TCP Zenoh-broker MQTT-nobroker MQTT-broker Array1k 1.29 1.98 1.78 89.74 91.01
>
> — [arxiv.org/html/2309.07496v4](https://arxiv.org/html/2309.07496v4)

> Array1m 19.28 32.88 42.69 136.60 5545.04
>
> — [arxiv.org/html/2309.07496v4](https://arxiv.org/html/2309.07496v4)

> Mean latency with Wi-Fi ROS Message CycloneDDS Zenoh-TCP Zenoh-broker MQTT-nobroker MQTT-broker Array1k 51.40 14.82 12.58 92.93 173.62
>
> — [arxiv.org/html/2309.07496v4](https://arxiv.org/html/2309.07496v4)

> Array1m - 5960.16 7599.04 20950.00 -
>
> — [arxiv.org/html/2309.07496v4](https://arxiv.org/html/2309.07496v4)

> each equipped with an Intel Core i5-7260U processor, 8 GB of DDR4 RAM, and an M.2 SSD, interconnected through a central switch using 1 Gbit full-duplex Ethernet.
>
> — [arxiv.org/html/2505.02734v2](https://arxiv.org/html/2505.02734v2)

> FastDDS generally outperforms Zenoh and vSomeIP with a mean of 0.487 ms
>
> — [arxiv.org/html/2505.02734v2](https://arxiv.org/html/2505.02734v2)

> compared to 3.170 ms
>
> — [arxiv.org/html/2505.02734v2](https://arxiv.org/html/2505.02734v2)

> Zenoh completes discovery and message transmission in 11.631 ms
>
> — [arxiv.org/html/2505.02734v2](https://arxiv.org/html/2505.02734v2)

> while FastDDS requires 51.624 ms
>
> — [arxiv.org/html/2505.02734v2](https://arxiv.org/html/2505.02734v2)

> Zenoh performs at least as well or better than FastDDS in both best-effort and reliable configurations.
>
> — [arxiv.org/html/2505.02734v2](https://arxiv.org/html/2505.02734v2)

> Zenoh’s reliable configuration currently functions only as a decorator without affecting transmission behavior
>
> — [arxiv.org/html/2505.02734v2](https://arxiv.org/html/2505.02734v2)

</details>
