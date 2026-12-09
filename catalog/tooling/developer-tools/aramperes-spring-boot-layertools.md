# spring-boot-layertools

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

> Rust re-implementation of Spring Boot's layertools jar extraction, claimed up to 10x faster than the Java CLI with no numbers published.

| | |
|---|---|
| **Beats** | Spring Boot's built-in layertools jar mode (java -Djarmode=layertools -jar app.jar extract) |
| **Claimed result** | up to 10x faster than the built-in Java CLI |
| **Workload** | Extracting the layers of a Spring Boot layered jar in a Docker multi-stage build |
| **Metric** | Extraction time (unspecified) |
| **Measured** | 2022-07 |
| **Last commit** | 2022-09-26 |
| **Platforms** | Linux (Docker image), any Rust target |
| **Install** | cargo install spring-boot-layertools (or the aramperes/spring-boot-layertools Docker image) |
| **Links** | [repository](https://github.com/aramperes/spring-boot-layertools) · [benchmark](https://github.com/aramperes/spring-boot-layertools/blob/dd7007ec843fef51022ea7e6b0d10b54911b228c/README.md) |

## Verdict

"Up to 10x faster than the built-in Java CLI" is the whole claim: no timings, jar sizes or JVM versions are published, and most of the plausible gain is JVM start-up in a Docker build stage. The project has not changed since September 2022, while current Spring Boot documentation extracts layers with the newer -Djarmode=tools extract command, whose output layout this tool does not produce.

**Why tier D:** A single "up to" multiplier from the author with no measurements or harness.

## Use it when

- Docker builds on Spring Boot versions that still use the layertools layout, where JVM start-up in the build stage is noticeable

## Skip it when

- Current Spring Boot images built with -Djarmode=tools extract
- Builds where the extraction step is a small part of image build time

## How it is fast

Reads the jar as a zip and the layers.idx index natively and writes each layer directory, without starting a JVM.

## What it costs

- A third-party reimplementation that must track Spring Boot jar layout changes

## Problems with the evidence

- No benchmark published
- Unmaintained since 2022; follows the older layertools layout and launcher class

## Evidence

<details>
<summary>2 quotes from the sources, checked 2026-12-09</summary>

> up to ✨10x faster✨ than the built-in Java CLI.
>
> — [github.com/aramperes/spring-boot-layertools/blob/dd7007ec843fef5102…](https://github.com/aramperes/spring-boot-layertools/blob/dd7007ec843fef51022ea7e6b0d10b54911b228c/README.md)

> RUN java -Djarmode=tools -jar application.jar extract --layers --destination extracted
>
> — [docs.spring.io/spring-boot/reference/packaging/container-images/doc…](https://docs.spring.io/spring-boot/reference/packaging/container-images/dockerfiles.html)

</details>
