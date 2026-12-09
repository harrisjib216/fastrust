# norpc (in-process microservices over async channels)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Protocol Buffers and RPC](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

> Trait-based in-process service framework over async channels; its README measures a no-op request at 9.0 us vs tarpc's 15.5 us (1.7x), billed as about 2x.

| | |
|---|---|
| **Beats** | google/tarpc used in-process |
| **Claimed result** | noop request: norpc 8.9571 us vs tarpc 15.514 us (Criterion median); README headline "about 2x faster". The measured ratio is 1.73x (derived from page data). |
| **Workload** | A no-op server spawned in the same process and a client sending one request at a time through the channel, to isolate framework overhead |
| **Metric** | time per request (Criterion, us) |
| **Measured** | 2022 |
| **Platforms** | Any target with tokio or async-std; supports non-Send types |
| **Install** | cargo add norpc --features runtime,tokio-executor |
| **Links** | [repository](https://github.com/akiradeveloper/norpc) · [documentation](https://docs.rs/norpc) · [benchmark](https://static.crates.io/readmes/norpc/norpc-0.9.1.html) |

## Verdict

The README's own Criterion output, 8.9571 us per no-op request against tarpc's 15.514 us, is a 1.73x gap, short of the "about 2x faster" headline (the forum announcement said "about 50% less overhead"). It measures only framework overhead on an empty request, with no hardware or versions given, the benchmark source is no longer public because the GitHub repository is gone, and the crate has had no release since August 2022.

**Why tier D:** First-party Criterion figures in the README; the benchmark program and repository are no longer reachable, and no hardware, toolchain or tarpc version is stated.

## Use it when

- You structure a single process as message-passing services and want generated client/server stubs
- You need services over non-Send types or request cancellation

## Skip it when

- Calls may later cross process or machine boundaries, which tarpc and tonic support
- You need a maintained dependency: the repository is gone and the last release is from 2022

## How it is fast

Requests travel over an in-process async channel to a server task with no serialization or transport layer; a proc macro generates the client, service and message enum from a trait.

## What it costs

- In-process only
- Unmaintained

## Problems with the evidence

- 1.73x measured versus "about 2x" claimed
- Only an empty request was measured; real handlers dominate the per-call cost
- No hardware, toolchain or tarpc version stated; benchmark source no longer available

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> To compare the pure overhead, he benchmark program launches a no-op server and send requests from the client.
>
> — [static.crates.io/readmes/norpc/norpc-0.9.1.html](https://static.crates.io/readmes/norpc/norpc-0.9.1.html)

> noop request/1          time:   [8.9181 us 8.9571 us 9.0167 us] noop request (tarpc)/1  time:   [15.476 us 15.514 us 15.554 us]
>
> — [static.crates.io/readmes/norpc/norpc-0.9.1.html](https://static.crates.io/readmes/norpc/norpc-0.9.1.html)

> norpc is about 2x faster than
>
> — [static.crates.io/readmes/norpc/norpc-0.9.1.html](https://static.crates.io/readmes/norpc/norpc-0.9.1.html)

> norpc is about 50% less overhead than tarpc.
>
> — [users.rust-lang.org/t/norpc-a-framework-for-in-process-microservice…](https://users.rust-lang.org/t/norpc-a-framework-for-in-process-microservices/67628)

</details>
