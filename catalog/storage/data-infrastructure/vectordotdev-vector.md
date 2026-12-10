# Vector (observability data pipeline)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Streaming, logging and analytics servers](README.md)</sub>

**Tier B** (independent measurement) · ❌ Doesn't hold up · Open source · `Rust` · `MPL-2.0` · 🟢 active

> Rust log and metrics pipeline from Datadog; its README's 2019 throughput wins over Fluent Bit and Logstash were withdrawn by its own harness in 2026.

| | |
|---|---|
| **Beats** | The log shippers its README compared against in 2019: Fluent Bit 1.1.0, Fluentd (td-agent 3.3.0-1), Logstash 7.0.1, Filebeat 7.1.1 and the Splunk Universal and Heavy Forwarders 7.2 |
| **Claimed result** | README, before the table was removed: "historical throughput benchmarks from the Vector test harness, in MiB/s": TCP to Blackhole, Vector 86 vs Fluent Bit 64.4, Fluentd 27.7 and Logstash 40.6; File to TCP, 76.7 vs Filebeat 7.8, Fluent Bit 35, Fluentd 26.1, Logstash 3.1, Splunk UF 40.1 and Splunk HF 39; Regex Parsing, 13.2 vs Fluent Bit 20.5, Fluentd 2.6, Logstash 4.6 and Splunk HF 7.8; TCP to HTTP, 26.7 vs Fluent Bit 19.6, Fluentd <1 and Logstash 2.7; TCP to TCP, 69.9 vs Filebeat 5, Fluent Bit 67.1, Fluentd 3.9, Logstash 10, Splunk UF 70.4 and Splunk HF 7.6. Against Fluent Bit, the closest rival, Vector is 1.34x, 2.19x, 1.36x and 1.04x faster on four tests and 1.55x slower on regex parsing (derived from page data). The underlying runs used Vector 0.2.0 against Fluent Bit 1.1.0 on c5.large instances, and the harness has since "rejected all remote performance comparisons" and published only Vector-only timings. |
| **Workload** | Five end-to-end pipeline cases on AWS: a TCP or file source feeding a blackhole, TCP or HTTP sink, with one regex-parsing case; each subject on one c5.large (2 vCPU) fed by ten c5.large producers for 60 seconds, throughput averaged from host I/O counters. One run per subject, default-ish configurations written by the Vector team. |
| **Metric** | throughput (MiB/s) |
| **Hardware** | AWS c5.large subject instance (2 vCPU), ten c5.large producers |
| **Toolchain** | Vector 0.2.0 release build (rustc and flags not stated); competitors' packaged releases |
| **Measured** | 2019-06 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux, macOS and Windows on x86_64, ARM64 and ARMv7; single static binary, Docker images and Helm charts |
| **Install** | Release binaries and packages (curl --proto '=https' --tlsv1.2 -sSfL https://sh.vector.dev \| bash), apt/yum repositories, Docker or Helm |
| **Links** | [repository](https://github.com/vectordotdev/vector) · [documentation](https://vector.dev/docs/) · [benchmark](https://github.com/vectordotdev/vector-test-harness/blob/07c88c48f1f8e9d3001b7623cfeb8e273f6722bf/cases/tcp_to_blackhole_performance/README.md) |

## Verdict

Vector's README carried a throughput table against Fluent Bit, Fluentd, Logstash, Filebeat and Splunk until November 2026, but the numbers were from Vector 0.2.0 in June 2019, Fluent Bit already won one test and was within 4% on another, and in November 2026 the test harness's own maintainers audited the cases, rejected every cross-product performance comparison for not establishing equivalent work or verified delivery, and removed the table. The one recent outside comparison, by VictoriaMetrics (a competing vendor) in March 2026, found Vector 0.53 far ahead of Fluentd and Filebeat but behind Fluent Bit on throughput ceiling (25,000 vs 31,300 logs/s), CPU and memory.

**Why tier B:** Vector's own table came from its harness (public cases, 2019 versions, single runs) and was withdrawn in November 2026; a March 2026 benchmark by VictoriaMetrics, independent of Vector but selling a competing collector, compares Vector 0.53 with Fluent Bit, Fluentd, Filebeat and others under identical CPU and memory limits with versions and the VM type stated, on one Kubernetes tailing workload.

## Skip it when

- You are choosing it over Fluent Bit for raw throughput: the only comparison is from 2019, Fluent Bit won regex parsing and tied TCP to TCP, and the maintainers have withdrawn even that
- You need a minimal agent on constrained devices, where Fluent Bit's C binary is smaller

## How it is fast

A single native binary on Tokio with no garbage collector: sources, transforms and sinks run as async tasks joined by bounded channels that pass batches of events, sinks batch and compress requests, and the VRL transform language is type-checked at load time so a transform cannot fail at runtime on type errors. Memory use was its clearest advantage in the 2019 runs (181 MiB peak against 615 MiB for Fluent Bit and 743 MiB for Logstash on TCP to Blackhole), more than raw throughput.

## What it costs

- A larger binary and memory floor than Fluent Bit, so it is more often run as an aggregator than as an edge agent on small devices
- Still 0.x: configuration and VRL can change between minor releases
- Owned by Datadog, which steers the roadmap toward its Observability Pipelines product

## Problems with the evidence

- Every number in the README table is from Vector 0.2.0 and competitor releases of 2019 (Fluent Bit 1.1.0, Logstash 7.0.1); Vector is now 0.63 and Fluent Bit 4.x
- The harness's November 2026 audit says the historical cases "did not consistently establish equivalent work and verified delivery": throughput came from host I/O counters, not from records verified at the receiver
- Each case was a single 60-second run per subject on one c5.large, with configurations written by the Vector team
- The README kept the table, relabelled as historical, until 12 November 2026; vector.dev still calls Vector "blistering fast" without numbers
- An independent March 2026 benchmark by VictoriaMetrics, which sells the competing vlagent collector (Kubernetes pod-log tailing to a JSON Lines receiver, 100 pods, each collector limited to 1 core and 1 GiB with Helm-chart defaults, on a Google Cloud n2-highcpu-32), measured Vector 0.53.0 at a 25,000 logs/s ceiling against 31,300 for Fluent Bit 4.2.3, 5,250 for Filebeat and 5,100 for Fluentd, and at 10k logs/s Vector used 0.412 cores and 153.5 MiB against Fluent Bit's 0.260 cores and 78.1 MiB: well ahead of Fluentd and Filebeat, behind Fluent Bit, consistent with the reject verdict.

## Evidence

<details>
<summary>27 quotes from the sources, checked 2026-12-10</summary>

> The following table shows historical throughput benchmarks from the [Vector test harness][urls.vector_test_harness], in MiB/s. Higher values are better.
>
> — [github.com/vectordotdev/vector/blob/29fee2ab2c5502659d7e1a38f620e55…](https://github.com/vectordotdev/vector/blob/29fee2ab2c5502659d7e1a38f620e55754daab67/README.md)

> | Test | Vector | Filebeat | Fluent Bit | Fluentd | Logstash | Splunk UF | Splunk HF | Highest throughput |
>
> — [github.com/vectordotdev/vector/blob/29fee2ab2c5502659d7e1a38f620e55…](https://github.com/vectordotdev/vector/blob/29fee2ab2c5502659d7e1a38f620e55754daab67/README.md)

> | [TCP to Blackhole](https://github.com/vectordotdev/vector-test-harness/tree/master/cases/tcp_to_blackhole_performance) | **86** | n/a | 64.4 | 27.7 | 40.6 | n/a | n/a | **Vector** |
>
> — [github.com/vectordotdev/vector/blob/29fee2ab2c5502659d7e1a38f620e55…](https://github.com/vectordotdev/vector/blob/29fee2ab2c5502659d7e1a38f620e55754daab67/README.md)

> | [File to TCP](https://github.com/vectordotdev/vector-test-harness/tree/master/cases/file_to_tcp_performance) | **76.7** | 7.8 | 35 | 26.1 | 3.1 | 40.1 | 39 | **Vector** |
>
> — [github.com/vectordotdev/vector/blob/29fee2ab2c5502659d7e1a38f620e55…](https://github.com/vectordotdev/vector/blob/29fee2ab2c5502659d7e1a38f620e55754daab67/README.md)

> | [Regex Parsing](https://github.com/vectordotdev/vector-test-harness/tree/master/cases/regex_parsing_performance) | 13.2 | n/a | **20.5** | 2.6 | 4.6 | n/a | 7.8 | **Fluent Bit** |
>
> — [github.com/vectordotdev/vector/blob/29fee2ab2c5502659d7e1a38f620e55…](https://github.com/vectordotdev/vector/blob/29fee2ab2c5502659d7e1a38f620e55754daab67/README.md)

> | [TCP to HTTP](https://github.com/vectordotdev/vector-test-harness/tree/master/cases/tcp_to_http_performance) | **26.7** | n/a | 19.6 | <1 | 2.7 | n/a | n/a | **Vector** |
>
> — [github.com/vectordotdev/vector/blob/29fee2ab2c5502659d7e1a38f620e55…](https://github.com/vectordotdev/vector/blob/29fee2ab2c5502659d7e1a38f620e55754daab67/README.md)

> | [TCP to TCP](https://github.com/vectordotdev/vector-test-harness/tree/master/cases/tcp_to_tcp_performance) | 69.9 | 5 | 67.1 | 3.9 | 10 | **70.4** | 7.6 | **Splunk UF** |
>
> — [github.com/vectordotdev/vector/blob/29fee2ab2c5502659d7e1a38f620e55…](https://github.com/vectordotdev/vector/blob/29fee2ab2c5502659d7e1a38f620e55754daab67/README.md)

> | IO Thrpt (avg) | 64.4MiB/s | 27.7MiB/s | 40.6MiB/s | 86MiB/s W |
>
> — [github.com/vectordotdev/vector-test-harness/blob/07c88c48f1f8e9d300…](https://github.com/vectordotdev/vector-test-harness/blob/07c88c48f1f8e9d3001b7623cfeb8e273f6722bf/cases/tcp_to_blackhole_performance/README.md)

> | Mem used (max) | 614.8MiB | 294MiB | 742.5MiB | 181MiB W |
>
> — [github.com/vectordotdev/vector-test-harness/blob/07c88c48f1f8e9d300…](https://github.com/vectordotdev/vector-test-harness/blob/07c88c48f1f8e9d3001b7623cfeb8e273f6722bf/cases/tcp_to_blackhole_performance/README.md)

> fluentbit = 1.1.0 fluentd = 3.3.0-1 logstash = 7.0.1 vector = 0.2.0-6-g434bed8
>
> — [github.com/vectordotdev/vector-test-harness/blob/07c88c48f1f8e9d300…](https://github.com/vectordotdev/vector-test-harness/blob/07c88c48f1f8e9d3001b7623cfeb8e273f6722bf/cases/tcp_to_blackhole_performance/README.md)

> 3. Each subject is started and ran for 60 seconds.
>
> — [github.com/vectordotdev/vector-test-harness/blob/07c88c48f1f8e9d300…](https://github.com/vectordotdev/vector-test-harness/blob/07c88c48f1f8e9d3001b7623cfeb8e273f6722bf/cases/tcp_to_blackhole_performance/README.md)

> filebeat = 7.1.1 fluentbit = 1.1.0 fluentd = 3.3.0-1 logstash = 7.0.1 splunk_heavy_forwarder = 7.2.6-c0bf0f679ce9 splunk_universal_forwarder = 7.2.5.1-962d9a8e1586 vector = 0.2.0
>
> — [github.com/vectordotdev/vector-test-harness/blob/07c88c48f1f8e9d300…](https://github.com/vectordotdev/vector-test-harness/blob/07c88c48f1f8e9d3001b7623cfeb8e273f6722bf/cases/file_to_tcp_performance/README.md)

> producer_instance_type  = "c5.large" producer_instance_count = 10 subject_instance_type    = "c5.large"
>
> — [github.com/vectordotdev/vector-test-harness/blob/07c88c48f1f8e9d300…](https://github.com/vectordotdev/vector-test-harness/blob/07c88c48f1f8e9d3001b7623cfeb8e273f6722bf/cases/tcp_to_blackhole_performance/configurations/default/terraform.tfvars)

> Historical cross-product performance and correctness scorecards were withdrawn: the cases did not consistently establish equivalent work and verified delivery.
>
> — [github.com/vectordotdev/vector-test-harness/blob/aa9e0d3f93f82c9f47…](https://github.com/vectordotdev/vector-test-harness/blob/aa9e0d3f93f82c9f477e6237bcac0ad4ad22a099/README.md)

> The comparability audit subsequently rejected all remote performance comparisons and 33 correctness outcomes for publication.
>
> — [github.com/vectordotdev/vector-test-harness/blob/aa9e0d3f93f82c9f47…](https://github.com/vectordotdev/vector-test-harness/blob/aa9e0d3f93f82c9f477e6237bcac0ad4ad22a099/results/2026-11-12/README.md)

> This report retains six narrowly defined remote functional outcomes and two Vector-only timing workloads. It publishes no cross-product throughput ranking.
>
> — [github.com/vectordotdev/vector-test-harness/blob/aa9e0d3f93f82c9f47…](https://github.com/vectordotdev/vector-test-harness/blob/aa9e0d3f93f82c9f477e6237bcac0ad4ad22a099/results/2026-11-12/README.md)

> When evaluating Vector, benchmark a representative pipeline and verify the records delivered to its destination. Performance depends on the workload, configuration, hardware, and software versions.
>
> — [github.com/vectordotdev/vector/blob/520049bd02321850e24d328fcbec1a9…](https://github.com/vectordotdev/vector/blob/520049bd02321850e24d328fcbec1a964b9f6e28/README.md)

> Built in Rust, Vector is blistering fast, memory efficient, and designed to handle the most demanding workloads.
>
> — [vector.dev/](https://vector.dev/)

> Benchmarking Kubernetes Log Collectors: vlagent, Vector, Fluent Bit, OpenTelemetry Collector, and more VA Vadim Alekseev Mar 20, 2026
>
> — [victoriametrics.com/blog/log-collectors-benchmark-2026/](https://victoriametrics.com/blog/log-collectors-benchmark-2026/)

> Collectors under the test: VictoriaLogs Agent (vlagent) v1.48.0 Vector v0.53.0
>
> — [victoriametrics.com/blog/log-collectors-benchmark-2026/](https://victoriametrics.com/blog/log-collectors-benchmark-2026/)

> Fluent Bit v4.2.3 OpenTelemetry Collector v0.146.1 Filebeat v9.3.1 Fluentd v1.19.1
>
> — [victoriametrics.com/blog/log-collectors-benchmark-2026/](https://victoriametrics.com/blog/log-collectors-benchmark-2026/)

> The benchmark ran on a Google Cloud n2-highcpu-32 VM (32 vCPUs, 32 GiB RAM, local SSD disk)
>
> — [victoriametrics.com/blog/log-collectors-benchmark-2026/](https://victoriametrics.com/blog/log-collectors-benchmark-2026/)

> Every collector was deployed via its official Helm chart with identical resource constraints: CPU limit: 1 core Memory limit: 1 GiB
>
> — [victoriametrics.com/blog/log-collectors-benchmark-2026/](https://victoriametrics.com/blog/log-collectors-benchmark-2026/)

> Collector Max throughput (logs/sec) vs leader vlagent 143 000 1.0x Fluent Bit 31 300 4.5x Vector 25 000 5.7x OpenTelemetry Collector 20 500 6.9x
>
> — [victoriametrics.com/blog/log-collectors-benchmark-2026/](https://victoriametrics.com/blog/log-collectors-benchmark-2026/)

> Filebeat 5 250 27.2x fluentd 5 100 28.0x
>
> — [victoriametrics.com/blog/log-collectors-benchmark-2026/](https://victoriametrics.com/blog/log-collectors-benchmark-2026/)

> Collector CPU at 10k logs/sec vs leader vlagent 0.062 1.0x Fluent Bit 0.260 4.2x Vector 0.412 6.6x
>
> — [victoriametrics.com/blog/log-collectors-benchmark-2026/](https://victoriametrics.com/blog/log-collectors-benchmark-2026/)

> Fluent Bit 78.10 MiB 2.8x OpenTelemetry Collector 106.83 MiB 3.8x Vector 153.50 MiB 5.5x
>
> — [victoriametrics.com/blog/log-collectors-benchmark-2026/](https://victoriametrics.com/blog/log-collectors-benchmark-2026/)

</details>
