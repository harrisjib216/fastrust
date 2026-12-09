# LLRT (Low Latency Runtime, AWS Labs' JavaScript runtime for Lambda)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Serverless functions](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust, embedding the QuickJS engine` · `Apache-2.0` · 🟢 active

> AWS Labs' QuickJS-based JavaScript runtime for Lambda in Rust: cold starts around 10x faster than Node.js for small functions, at the cost of a JIT and Node.js compatibility.

| | |
|---|---|
| **Beats** | Node.js (20 in the README's charts) as the AWS Lambda JavaScript runtime |
| **Claimed result** | README: "up to over **10x** faster startup and up to **2x** overall lower cost compared to other JavaScript runtimes running on **AWS Lambda**". Independent (Yan Cui): "the init duration for a simple function went from ~750ms to 55ms", about 13.6x (derived from page data) |
| **Workload** | Cold start of a small Lambda function that uses the AWS SDK v3 DynamoDB client and makes one request (README: DynamoDB Put, ARM, 128MB) |
| **Metric** | latency (cold-start init duration / round trip) |
| **Hardware** | AWS Lambda (README charts: ARM, 128 MB) |
| **OS** | Amazon Linux (Lambda) |
| **Measured** | 2024-02 |
| **Last commit** | 2026-12-09 |
| **Platforms** | AWS Lambda (x86_64 and arm64 custom runtime); runs locally on Linux, macOS and Windows |
| **Install** | cargo install llrt, or deploy as a Lambda custom runtime or layer (bundle your code and the AWS SDK) |
| **Links** | [repository](https://github.com/awslabs/llrt) · [documentation](https://github.com/awslabs/llrt/blob/main/API.md) · [benchmark](https://github.com/awslabs/llrt/blob/bd0a4eaf10a6ddbf66a108be2dbcebc29ca9b793/README.md) |

## Verdict

AWS Labs claims up to over 10x faster startup and up to 2x lower cost than other JavaScript runtimes on Lambda, and an independent test by Yan Cui saw init duration for a small DynamoDB function drop from about 750 ms to 55 ms. The startup claim holds for small I/O-bound functions; the cost claim has no published breakdown, and the README itself warns LLRT is slower than JIT runtimes on heavy compute and is not a drop-in Node.js replacement.

**Why tier B:** One independent measurement corroborates the vendor claim, but it is a single small function and reports init duration only; AWS's own numbers are screenshots in the README with linked example functions.

## Use it when

- Small, I/O-bound Lambda functions (AWS SDK calls, validation, transformation) where cold-start latency dominates
- Memory-constrained 128 MB functions

## Skip it when

- CPU-heavy work, large data processing or millions of iterations, where the README says JIT runtimes win
- Code that depends on Node.js APIs LLRT does not implement; it is explicitly not a drop-in replacement

## How it is fast

LLRT embeds QuickJS, an interpreter with no JIT, in a small Rust binary with built-in, pre-compiled AWS SDK clients, so there is little to load and no JIT warm-up at init. Short-lived Lambda invocations rarely run long enough for a JIT to pay off, which is the trade it makes.

## What it costs

- No JIT: long-running or compute-heavy code runs slower than on Node.js
- Partial Node.js API compatibility; TypeScript must be transpiled ahead of time

## Problems with the evidence

- Labelled experimental and intended for evaluation
- The "2x lower cost" figure is not broken down anywhere
- The independent check is one small function measured on init duration only

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> LLRT offers up to over **10x** faster startup and up to **2x** overall lower cost compared to other JavaScript runtimes running on **AWS Lambda**
>
> — [github.com/awslabs/llrt/blob/bd0a4eaf10a6ddbf66a108be2dbcebc29ca9b7…](https://github.com/awslabs/llrt/blob/bd0a4eaf10a6ddbf66a108be2dbcebc29ca9b793/README.md)

> It's built in Rust, utilizing QuickJS as JavaScript engine, ensuring efficient memory usage and swift startup.
>
> — [github.com/awslabs/llrt/blob/bd0a4eaf10a6ddbf66a108be2dbcebc29ca9b7…](https://github.com/awslabs/llrt/blob/bd0a4eaf10a6ddbf66a108be2dbcebc29ca9b793/README.md)

> > LLRT is an **experimental** package. It is subject to change and intended only for evaluation purposes.
>
> — [github.com/awslabs/llrt/blob/bd0a4eaf10a6ddbf66a108be2dbcebc29ca9b7…](https://github.com/awslabs/llrt/blob/bd0a4eaf10a6ddbf66a108be2dbcebc29ca9b793/README.md)

> <sub>Node.js 20 - DynamoDB Put, ARM, 128MB:<sub>
>
> — [github.com/awslabs/llrt/blob/bd0a4eaf10a6ddbf66a108be2dbcebc29ca9b7…](https://github.com/awslabs/llrt/blob/bd0a4eaf10a6ddbf66a108be2dbcebc29ca9b793/README.md)

> There are many cases where LLRT shows notable performance drawbacks compared with JIT-powered runtimes, such as large data processing, Monte Carlo simulations or performing tasks with hundreds of thousands or millions of iterations.
>
> — [github.com/awslabs/llrt/blob/bd0a4eaf10a6ddbf66a108be2dbcebc29ca9b7…](https://github.com/awslabs/llrt/blob/bd0a4eaf10a6ddbf66a108be2dbcebc29ca9b793/README.md)

> it's **NOT** a drop in replacement for Node.js
>
> — [github.com/awslabs/llrt/blob/bd0a4eaf10a6ddbf66a108be2dbcebc29ca9b7…](https://github.com/awslabs/llrt/blob/bd0a4eaf10a6ddbf66a108be2dbcebc29ca9b793/README.md)

> In my limited tests, the init duration for a simple function went from ~750ms to 55ms
>
> — [newsletter.theburningmonk.com/posts/first-impressions-of-the-fastes…](https://newsletter.theburningmonk.com/posts/first-impressions-of-the-fastest-javascript-runtime-for-lambda)

> The function under test only uses the DynamoDB client from the AWS SDK v3 and makes one request to DynamoDB
>
> — [newsletter.theburningmonk.com/posts/first-impressions-of-the-fastes…](https://newsletter.theburningmonk.com/posts/first-impressions-of-the-fastest-javascript-runtime-for-lambda)

</details>
