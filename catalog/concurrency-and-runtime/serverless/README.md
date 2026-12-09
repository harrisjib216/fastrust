# Serverless functions

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md)</sub>

**The default:** Node.js or Python on AWS Lambda.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**LLRT (Low Latency Runtime, AWS Labs' JavaScript runtime for Lambda)**](awslabs-llrt.md) | AWS Labs' QuickJS-based JavaScript runtime for Lambda in Rust: cold starts around 10x faster than Node.js for small functions, at the cost of a JIT and Node.js compatibility. | B | ✅ Holds up |
| [**Rust runtime for AWS Lambda (lambda_runtime, cold start)**](awslabs-aws-lambda-rust-runtime.md) | Rust on Lambda's provided.al2023 runtime spent about 21 ms in the cold-start init phase in an independent daily benchmark, against 79 ms for Python 3.13 and 146 ms for Node.js 22. | B | ✅ Holds up |
| [**Datadog Lambda Extension, next generation (Bottlecap, in Rust)**](datadog-datadog-lambda-extension.md) | Datadog's Lambda extension rewritten in Rust: cold-start overhead down from about 450 ms to 50-70 ms and memory down 40% against the Go agent-based version. | C | ✅ Holds up |
| [**lambroute (Python Lambda API router with a Rust core)**](happy-chandru-raju-lambroute.md) | FastAPI-style router for Python Lambda functions; cold-starts in 28.5 ms vs 58.9 ms for Powertools and 177 ms for FastAPI + Mangum, mostly from importing less. | C | ✅ Holds up |
