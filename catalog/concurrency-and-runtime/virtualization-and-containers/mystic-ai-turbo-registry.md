# Mystic Turbo Registry (Docker registry and containerd adapter for AI cold starts)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Virtual machine monitors and container runtimes](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · No open-source license · `Rust (closed source)` · ⚪ unknown

> Closed Rust registry plus containerd adapter claiming 8-11x faster cold starts for 5-20 GB AI images; the promised open-source release never appeared.

| | |
|---|---|
| **Beats** | Standard Docker/containerd image pulls from Kubernetes and cloud-provider registries |
| **Claimed result** | Cold start, 5GB image: 82.21s vs 10.23s (x8.0); 10GB: 147.00s vs 14.75s (x10.0); 20GB: 270.47s vs 23.72s (x11.4); between x8-x12 faster than standard registries |
| **Workload** | Cold start of a minimal Mystic pipeline container padded to 5, 10 and 20 GB, timed as a round trip through the Mystic API, pulled onto a2-highgpu-4g machines from a registry on c3d-standard-30 in europe-west4. |
| **Metric** | time (cold start round trip) |
| **Hardware** | GCP c3d-standard-30 registry, a2-highgpu-4g pullers (4x A100 40GB), tier 1 networking |
| **Measured** | 2024-07 |
| **Last commit** | 2024-08-22 |
| **Platforms** | Mystic AI cloud and BYOC plans only |
| **Install** | Not installable: enable turbo_registry in a Mystic pipeline.yaml on a Starter, Pro or BYOC plan |
| **Links** | [repository](https://github.com/mystic-ai/turbo-registry) · [documentation](https://docs.mystic.ai/docs/turbo-registry) · [benchmark](https://docs.mystic.ai/docs/turbo-registry) |

## Verdict

Mystic's docs report cold starts of 10.23 s, 14.75 s and 23.72 s against 82.21 s, 147.00 s and 270.47 s with standard Docker and containerd for 5, 10 and 20 GB images (x8.0 to x11.4), measured as Mystic API round trips on GCP. But the Rust registry and containerd adapter were only ever a feature of Mystic's paid plans: the promised open-source release ('likely Q4 2024') never came, and the public mystic-ai/turbo-registry repository holds only a README and a benchmark harness, last changed in August 2024. Nobody outside the platform can run or check it, and the speed also depends on flattening images into a single layer and keeping extra RAM in use.

**Why tier C:** Vendor numbers with machine types stated, one run per size, no published code for the system being measured.

## Skip it when

- You are not a Mystic AI customer: there is nothing to install
- You need standard multi-layer images: every code change re-uploads the whole flattened image

## How it is fast

Images are flattened into a single compressed layer and pulled with high-bandwidth parallel downloads through a modified containerd adapter (a 'V3' registry API), instead of containerd's standard layer-by-layer pull and unpack.

## What it costs

- Single-layer images lose layer sharing and caching
- Extra RAM held on pulling machines after start-up

## Problems with the evidence

- Open-source release promised for Q4 2024 but the public repository only holds a benchmark harness
- Cold start measured as a full API round trip on Mystic's own platform
- One run per image size; no comparison with lazy-pulling snapshotters (stargz, SOCI) or registry mirrors

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> Today, we're launching our Turbo Registry, a new type of Docker registry built in Rust.
>
> — [hn.algolia.com/api/v1/items/41068102](https://hn.algolia.com/api/v1/items/41068102)

> Turbo Registry is between x8-x12 faster than standard Kubernetes and cloud provider docker registries.
>
> — [docs.mystic.ai/docs/turbo-registry](https://docs.mystic.ai/docs/turbo-registry)

> The below benchmarks were carried out on GCP in europe-west4 on a c3d-standard-30 for the registry with tier 1 networking. The pulling machines used were a2-highgpu-4g , these machines have 4x A100 40GB GPUs.
>
> — [docs.mystic.ai/docs/turbo-registry](https://docs.mystic.ai/docs/turbo-registry)

> 5GB 82.21s 10.23s x8.0 10GB 147.00s 14.75s x10.0 20GB 270.47s 23.72s x11.4
>
> — [docs.mystic.ai/docs/turbo-registry](https://docs.mystic.ai/docs/turbo-registry)

> These tests were conducted by performing a run via the Mystic API, and the round trip time used as the cold start.
>
> — [docs.mystic.ai/docs/turbo-registry](https://docs.mystic.ai/docs/turbo-registry)

> Images are compressed into a single layer. This means if there's any change to your code the whole thing has to be re-uploaded.
>
> — [docs.mystic.ai/docs/turbo-registry](https://docs.mystic.ai/docs/turbo-registry)

> Additional RAM usage on machines that pull from TR.
>
> — [docs.mystic.ai/docs/turbo-registry](https://docs.mystic.ai/docs/turbo-registry)

> To use the Turbo Registry, you must have a Starter, Pro, or BYOC plan.
>
> — [docs.mystic.ai/docs/turbo-registry](https://docs.mystic.ai/docs/turbo-registry)

> We're going to be open sourcing all of this work likely Q4 2024.
>
> — [docs.mystic.ai/docs/turbo-registry](https://docs.mystic.ai/docs/turbo-registry)

> # turbo-hub A faster way to manage Docker images
>
> — [github.com/mystic-ai/turbo-registry/blob/4444552dfdc93413fe7b1d8167…](https://github.com/mystic-ai/turbo-registry/blob/4444552dfdc93413fe7b1d8167273e966ec38e12/README.md)

</details>
