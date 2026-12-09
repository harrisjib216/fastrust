# Rust runtime for AWS Lambda (lambda_runtime, cold start)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Serverless functions](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Rust on Lambda's provided.al2023 runtime spent about 21 ms in the cold-start init phase in an independent daily benchmark, against 79 ms for Python 3.13 and 146 ms for Node.js 22.

| | |
|---|---|
| **Beats** | AWS's managed Node.js 22 and Python 3.13 runtimes, the usual defaults for a Lambda function; Go on provided.al2023, Java 21 and C++ on provided.al2 are measured alongside, all as zip packages at 128 MB |
| **Claimed result** | lambda-perf data for 8 December 2026, zip packages at 128 MB, mean Init Duration over 10 cold starts. x86_64: Rust (provided.al2023) 21.276 ms, C++ 11 (provided.al2) 20.489 ms, Go (provided.al2023) 58.623 ms, LLRT 76.008 ms, Python 3.13 79.398 ms, Node.js 22 145.834 ms, Java 21 235.616 ms. arm64: Rust 18.511 ms, Python 3.13 71.125 ms, Node.js 22 124.29 ms. Max memory used on x86_64: Rust 14 MB, Python 31.3 MB, Node.js 69 MB; mean duration of the first invocation: Rust 1.344 ms, Python 1.994 ms, Node.js 13.035 ms. Rust's init phase is 3.73x shorter than Python 3.13's, 6.85x shorter than Node.js 22's, 2.76x shorter than Go's and 11.07x shorter than Java 21's on x86_64, and 3.84x and 6.71x shorter than Python's and Node.js's on arm64, while C++ on provided.al2 was 4% faster than Rust (derived from page data) |
| **Workload** | A hello-world handler in each runtime (the Rust one returns an empty JSON object through lambda_runtime::run), packaged as a zip and deployed fresh each day. The invoker updates the function's configuration before each of ten invocations to force a new execution environment, and the Init Duration is read from the REPORT log line. Figures here are for 128 MB; 256, 512 and 1024 MB are also measured and give the same order. |
| **Metric** | Lambda Init Duration (cold-start init phase), mean of 10; max memory used |
| **Hardware** | AWS Lambda, x86_64 and arm64 functions at 128 MB; region and underlying hardware not stated |
| **OS** | Amazon Linux 2023 custom runtime (provided.al2023) for Rust and Go, provided.al2 for C++, and AWS's managed nodejs22.x, python3.13 and java21 runtimes |
| **Toolchain** | lambda_runtime 1.2.1 built with cargo-lambda inside the provided.al2023 image, current stable rustc from rustup (version not pinned), release profile opt-level 'z', lto = true, codegen-units = 1, panic = 'abort', strip = true; Go with aws-lambda-go |
| **Measured** | 2026-12-08 |
| **Last commit** | 2026-11-30 |
| **Platforms** | AWS Lambda custom runtimes (provided.al2023, or provided.al2) on x86_64 and arm64; the binary is shipped as a file named bootstrap |
| **Install** | cargo add lambda_runtime (lambda_http for API Gateway or function URLs), build with cargo lambda build --release, and deploy the bootstrap zip to a provided.al2023 function |
| **Links** | [repository](https://github.com/awslabs/aws-lambda-rust-runtime) · [documentation](https://docs.rs/lambda_runtime) · [benchmark](https://github.com/maxday/lambda-perf/blob/0e6d9ab8f256f2343cc01699cad7a740c64b8eee/data/2026-12-08.json) |

## Verdict

The independent lambda-perf project redeploys a hello-world function in each runtime every day and forces ten cold starts. In the 8 December 2026 run, Rust on provided.al2023 spent 21.3 ms in Lambda's init phase on x86_64 against 79.4 ms for Python 3.13 and 145.8 ms for Node.js 22, 3.7x and 6.9x less (derived from page data), with the same order on arm64. Only C++ was as fast. The saving is 58 to 125 ms per cold start, measured on functions that do nothing; the same order held in each of the 30 daily runs to 8 December (derived from the project's data files).

**Why tier B:** lambda-perf is a personal project not affiliated with AWS or the Rust runtime's maintainers; its function code, build Dockerfiles, Cargo profile, invoker and aggregation script are public in the same repository, and every day's results are committed as JSON. The rustc version is not pinned (the build installs the current stable toolchain), and AWS does not say what hardware runs a Lambda function or which region the project uses.

## Use it when

- Cold starts are on a user-facing path, such as an API behind API Gateway or a function URL, where 60 to 125 ms per cold start is visible
- Functions scale out from zero often or run at low traffic, so a large share of invocations are cold
- Memory is tight: the Rust function peaked at 14 MB against 31 MB for Python and 69 MB for Node.js, so it fits the 128 MB tier with room to spare

## Skip it when

- Functions stay warm: on warm invocations the init phase never runs and a hello-world handler takes 1 to 2 ms in Rust and Python alike
- The function's own initialization dominates, such as loading a model or opening database connections, which no runtime choice removes
- Your team ships JavaScript or Python and the cold-start budget is met: the absolute saving is tens of milliseconds, and AWS's SnapStart covers Java, Python and .NET

## How it is fast

A Rust function is a single statically optimized native binary that Lambda runs as the runtime itself: the init phase is an exec, a Tokio runtime and a first HTTP call to the Lambda Runtime API, with nothing to load, parse or JIT-compile. Node.js and Python first start an interpreter or JavaScript engine and import the runtime interface client and the handler module, and Java starts a JVM, which is where their extra 60 to 220 ms goes. C++ on the same kind of custom runtime is as fast; Go, also a native binary, took about 59 ms in the same run, which the benchmark does not break down.

## What it costs

- Custom runtime: you build and ship a native binary per architecture (cargo-lambda cross-compiles), rather than uploading source to a managed runtime
- No in-console code editing, and longer build times than an interpreted function
- Async Rust with Tokio and the Lambda event types is more code to write than a Node.js or Python handler

## Problems with the evidence

- Init Duration covers only the init phase reported in the REPORT line; the time Lambda spends creating the execution environment and fetching the code is not in it and is paid by every runtime, so a client sees a smaller ratio than these numbers
- The functions do nothing: real functions that create AWS SDK clients, read configuration or open connections add their own init time in every language
- The aws-lambda-rust-runtime README warns that AWS-LC, the TLS provider the AWS SDK for Rust commonly uses, collects CPU jitter entropy since version 1.60 and can add from several milliseconds to about a second of cold-start latency unless it is disabled at build time; the hello-world benchmark does not use the SDK
- Ten cold starts per runtime per day in one unstated region; daily means for a runtime move by several milliseconds from run to run, though the ranking between Rust, Python and Node.js held in every run checked
- The benchmark used lambda_runtime 1.2.1 while the crate is now at 1.5.0

## Evidence

<details>
<summary>21 quotes from the sources, checked 2026-12-08</summary>

> "d":"rust (prov.al2023)","i":[20.22,21.19,21.1,20.91,20.17,25.39,20.24,21.87,20.18,21.49],"m":128,"a":"x86_64","mu":14,"ad":1.344,"acd":21.276
>
> — [github.com/maxday/lambda-perf/blob/0e6d9ab8f256f2343cc01699cad7a740…](https://github.com/maxday/lambda-perf/blob/0e6d9ab8f256f2343cc01699cad7a740c64b8eee/data/2026-12-08.json)

> "d":"c++ 11 (prov.al2)","i":[16.44,18.14,27.94,17.86,19.08,18.07,32.99,17.59,17.96,18.82],"m":128,"a":"x86_64","mu":14,"ad":1.425,"acd":20.489
>
> — [github.com/maxday/lambda-perf/blob/0e6d9ab8f256f2343cc01699cad7a740…](https://github.com/maxday/lambda-perf/blob/0e6d9ab8f256f2343cc01699cad7a740c64b8eee/data/2026-12-08.json)

> "d":"go (prov.al2023)","i":[70.72,59.16,53.33,53.83,56.33,58.35,60.48,61.86,58.9,53.27],"m":128,"a":"x86_64","mu":17.4,"ad":1.492,"acd":58.623
>
> — [github.com/maxday/lambda-perf/blob/0e6d9ab8f256f2343cc01699cad7a740…](https://github.com/maxday/lambda-perf/blob/0e6d9ab8f256f2343cc01699cad7a740c64b8eee/data/2026-12-08.json)

> "d":"python3.13","i":[86.18,77.05,69.29,81.11,72.1,76.66,87.75,71.03,82.05,90.76],"m":128,"a":"x86_64","mu":31.3,"ad":1.994,"acd":79.398
>
> — [github.com/maxday/lambda-perf/blob/0e6d9ab8f256f2343cc01699cad7a740…](https://github.com/maxday/lambda-perf/blob/0e6d9ab8f256f2343cc01699cad7a740c64b8eee/data/2026-12-08.json)

> "d":"nodejs22.x","i":[135.96,142.65,157.43,215.28,111.74,109.08,153.1,130.37,146.87,155.86],"m":128,"a":"x86_64","mu":69,"ad":13.035,"acd":145.834
>
> — [github.com/maxday/lambda-perf/blob/0e6d9ab8f256f2343cc01699cad7a740…](https://github.com/maxday/lambda-perf/blob/0e6d9ab8f256f2343cc01699cad7a740c64b8eee/data/2026-12-08.json)

> "d":"java21","i":[244.2,213.52,230.11,256.57,231.19,242.08,208.61,243.05,240.25,246.58],"m":128,"a":"x86_64","mu":90.2,"ad":120.929,"acd":235.616
>
> — [github.com/maxday/lambda-perf/blob/0e6d9ab8f256f2343cc01699cad7a740…](https://github.com/maxday/lambda-perf/blob/0e6d9ab8f256f2343cc01699cad7a740c64b8eee/data/2026-12-08.json)

> "d":"llrt (prov.al2023)","i":[71.8,71.04,78.56,74.62,80.11,81.68,74.67,83.83,71.89,71.88],"m":128,"a":"x86_64","mu":31.2,"ad":1.453,"acd":76.008
>
> — [github.com/maxday/lambda-perf/blob/0e6d9ab8f256f2343cc01699cad7a740…](https://github.com/maxday/lambda-perf/blob/0e6d9ab8f256f2343cc01699cad7a740c64b8eee/data/2026-12-08.json)

> "d":"rust (prov.al2023)","i":[19.84,19.61,19.14,20.24,15.39,16.82,18.61,17.92,19.6,17.94],"m":128,"a":"arm64","mu":13,"ad":1.524,"acd":18.511
>
> — [github.com/maxday/lambda-perf/blob/0e6d9ab8f256f2343cc01699cad7a740…](https://github.com/maxday/lambda-perf/blob/0e6d9ab8f256f2343cc01699cad7a740c64b8eee/data/2026-12-08.json)

> "d":"python3.13","i":[63.25,86.7,61.45,60.54,68.39,84.47,56.62,84.93,65.29,79.61],"m":128,"a":"arm64","mu":30.1,"ad":2.197,"acd":71.125
>
> — [github.com/maxday/lambda-perf/blob/0e6d9ab8f256f2343cc01699cad7a740…](https://github.com/maxday/lambda-perf/blob/0e6d9ab8f256f2343cc01699cad7a740c64b8eee/data/2026-12-08.json)

> "d":"nodejs22.x","i":[130.9,135.54,131.85,127.46,134.86,133.37,102.3,103.02,134.36,109.24],"m":128,"a":"arm64","mu":68,"ad":12.424,"acd":124.29
>
> — [github.com/maxday/lambda-perf/blob/0e6d9ab8f256f2343cc01699cad7a740…](https://github.com/maxday/lambda-perf/blob/0e6d9ab8f256f2343cc01699cad7a740c64b8eee/data/2026-12-08.json)

> {"metadata":{"generatedAt":"2026-12-08T14:00:42.800Z"}
>
> — [github.com/maxday/lambda-perf/blob/0e6d9ab8f256f2343cc01699cad7a740…](https://github.com/maxday/lambda-perf/blob/0e6d9ab8f256f2343cc01699cad7a740c64b8eee/data/2026-12-08.json)

> i: initDurations,         m: memorySize,         a: architecture,         mu: averageMemoryUsed,         ad: averageDuration,         acd: averageColdStartDuration,
>
> — [github.com/maxday/lambda-perf/blob/0e6d9ab8f256f2343cc01699cad7a740…](https://github.com/maxday/lambda-perf/blob/0e6d9ab8f256f2343cc01699cad7a740c64b8eee/result-builder/app.mjs)

> An ultra simple hello-world function has been written in each AWS supported runtime
>
> — [github.com/maxday/lambda-perf/blob/0e6d9ab8f256f2343cc01699cad7a740…](https://github.com/maxday/lambda-perf/blob/0e6d9ab8f256f2343cc01699cad7a740c64b8eee/README.md)

> Every day, each function is freshly grabbed from S3, deployed and invoked 10 times as cold starts.
>
> — [github.com/maxday/lambda-perf/blob/0e6d9ab8f256f2343cc01699cad7a740…](https://github.com/maxday/lambda-perf/blob/0e6d9ab8f256f2343cc01699cad7a740c64b8eee/README.md)

> Then the REPORT log line containing the init duration, max memory used and other useful information is saved to a DynamoDB table.
>
> — [github.com/maxday/lambda-perf/blob/0e6d9ab8f256f2343cc01699cad7a740…](https://github.com/maxday/lambda-perf/blob/0e6d9ab8f256f2343cc01699cad7a740c64b8eee/README.md)

> This project is not associated, affiliated, endorsed, or sponsored by any companies nor have they been reviewed tested or certified by any company.
>
> — [github.com/maxday/lambda-perf/blob/0e6d9ab8f256f2343cc01699cad7a740…](https://github.com/maxday/lambda-perf/blob/0e6d9ab8f256f2343cc01699cad7a740c64b8eee/README.md)

> info!("function updated to ensure cold start");
>
> — [github.com/maxday/lambda-perf/blob/0e6d9ab8f256f2343cc01699cad7a740…](https://github.com/maxday/lambda-perf/blob/0e6d9ab8f256f2343cc01699cad7a740c64b8eee/function-invoker-rs/src/main.rs)

> lambda_runtime = "1.2.1"
>
> — [github.com/maxday/lambda-perf/blob/0e6d9ab8f256f2343cc01699cad7a740…](https://github.com/maxday/lambda-perf/blob/0e6d9ab8f256f2343cc01699cad7a740c64b8eee/s3-uploader/runtimes/rust_on_provided_al2023/Cargo.toml)

> opt-level = 'z' lto = true codegen-units = 1 panic = 'abort' strip = true
>
> — [github.com/maxday/lambda-perf/blob/0e6d9ab8f256f2343cc01699cad7a740…](https://github.com/maxday/lambda-perf/blob/0e6d9ab8f256f2343cc01699cad7a740c64b8eee/s3-uploader/runtimes/rust_on_provided_al2023/Cargo.toml)

> RUN /root/.cargo/bin/cargo lambda build --release --${ARCH}
>
> — [github.com/maxday/lambda-perf/blob/0e6d9ab8f256f2343cc01699cad7a740…](https://github.com/maxday/lambda-perf/blob/0e6d9ab8f256f2343cc01699cad7a740c64b8eee/s3-uploader/runtimes/rust_on_provided_al2023/Dockerfile)

> Starting with AWS-LC 1.60 (`aws-lc-rs` 1.14.1), AWS-LC collects CPU jitter as an additional entropy source. This happens once per process and can add anywhere from several milliseconds to about a second of cold-start latency. The effect is most noticeable on smaller functions.
>
> — [github.com/awslabs/aws-lambda-rust-runtime/blob/64ea26c3c413ba483f1…](https://github.com/awslabs/aws-lambda-rust-runtime/blob/64ea26c3c413ba483f190cd2500a12904b6b0862/README.md)

</details>
