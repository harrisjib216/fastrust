# Serverless functions

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md)</sub>

**The default:** Node.js or Python on AWS Lambda.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**Rust runtime for AWS Lambda (lambda_runtime, cold start)**](awslabs-aws-lambda-rust-runtime.md) | Rust on Lambda's provided.al2023 runtime spent about 21 ms in the cold-start init phase in an independent daily benchmark, against 79 ms for Python 3.13 and 146 ms for Node.js 22. | B | ✅ Holds up |
| [**lambroute (Python Lambda API router with a Rust core)**](happy-chandru-raju-lambroute.md) | FastAPI-style router for Python Lambda functions; cold-starts in 28.5 ms vs 58.9 ms for Powertools and 177 ms for FastAPI + Mangum, mostly from importing less. | C | ✅ Holds up |
