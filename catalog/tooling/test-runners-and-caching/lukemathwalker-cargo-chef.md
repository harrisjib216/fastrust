# cargo-chef (Docker layer caching for dependencies)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Test runners and build caching](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust` · `Apache-2.0 OR MIT` · 🟢 active

> Cargo subcommand that builds only your dependencies from a recipe file so Docker caches them in their own layer; measured 5x faster Docker builds when only your code changes.

| | |
|---|---|
| **Beats** | A Dockerfile that copies the source and runs cargo build --release in one layer, so any source change rebuilds every dependency |
| **Claimed result** | Author, ~14k-line commercial codebase with ~500 dependencies: 5x, Docker builds from ~10 minutes to ~2 minutes. Earthly (Rocket hello world): rebuild after a source edit 138.8s with a plain Dockerfile vs 22.9s with cargo-chef (6.1x); first build 157.2 seconds plain vs 187.6 seconds with cargo-chef (ratios derived from page data) |
| **Workload** | docker build of a Rust service after a source-only change with the dependency layer cached; Earthly: a Rocket hello-world app, built once, then rebuilt after editing the response string, with and without the cargo-chef stages. |
| **Metric** | build time (Docker image build) |
| **Hardware** | CircleCI Machine Linux Large executor (4 CPU, 15 GB RAM) with Docker layer caching (author); Earthly: not stated |
| **OS** | Linux (Docker) |
| **Toolchain** | cargo build --release; Earthly used the rust:latest and lukemathwalker/cargo-chef:latest-rust-1 images |
| **Measured** | 2020-10 |
| **Last commit** | 2026-08-12 |
| **Platforms** | Any platform Docker builds run on |
| **Install** | cargo install cargo-chef --locked, or FROM lukemathwalker/cargo-chef in a planner / builder multi-stage Dockerfile (cargo chef prepare, then cargo chef cook --release) |
| **Links** | [repository](https://github.com/LukeMathWalker/cargo-chef) · [documentation](https://docs.rs/crate/cargo-chef/latest) · [benchmark](https://lpalmieri.com/posts/fast-rust-docker-builds/) |

## Verdict

The author measured Docker builds of a ~500-dependency commercial service falling from ~10 minutes to ~2 minutes, and a third-party walkthrough cut a rebuild after a source edit from 138.8s to 22.9s. The gain needs an unchanged dependency set and a warm Docker layer cache; the first build is no faster.

**Why tier B:** The 5x figure is first-party on private code; the Earthly walkthrough is independent and shows its Dockerfiles and BuildKit output, but states no hardware and was run once.

## Use it when

- CI builds Docker images with layer caching and dependencies change less often than code
- Workspaces with several crates, where the hand-written dummy-main.rs trick gets unwieldy

## Skip it when

- CI without a persistent Docker layer cache: every build is cold and the extra stages add time
- Builds already cached with BuildKit cache mounts or sccache, which cover the same ground
- Lockfile churn on most commits (for example automated dependency updates)

## How it is fast

cargo chef prepare reduces the workspace to a recipe.json of manifests and the lockfile; cargo chef cook builds just the dependencies from that recipe. Because the recipe only changes when dependencies change, Docker reuses the cooked layer and a source edit recompiles only your own crates.

## What it costs

- A three-stage Dockerfile and an extra tool in the build image
- Dependency builds are invalidated by any change to the lockfile or manifests

## Problems with the evidence

- The 5x figure is from October 2020 on a private codebase
- Earthly's first cargo-chef build log says 151.6s while its text says 187.6 seconds; either way the first build was not faster than the plain Dockerfile's 157.2 seconds
- Every stage must use the same Rust version, or the cached layer is not reused
- Single runs in both sources

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-08</summary>

> On our commercial codebase (~14k lines of code, ~500 dependencies) we measured a 5x speed-up: we cut Docker build times from ~10 minutes to ~2 minutes.
>
> — [lpalmieri.com/posts/fast-rust-docker-builds/](https://lpalmieri.com/posts/fast-rust-docker-builds/)

> On CircleCI using the "Machine Linux Large" executor (4 CPU, 15 GB RAM) with Docker layer caching enabled.
>
> — [lpalmieri.com/posts/fast-rust-docker-builds/](https://lpalmieri.com/posts/fast-rust-docker-builds/)

> As long as your dependencies do not change the `recipe.json` file will stay the same, therefore the outcome of `cargo chef cook --release --recipe-path recipe.json` will be cached, massively speeding up your builds (up to 5x measured on some commercial projects).
>
> — [github.com/LukeMathWalker/cargo-chef/blob/dd01a86e7427fe2ceebf0eec1…](https://github.com/LukeMathWalker/cargo-chef/blob/dd01a86e7427fe2ceebf0eec13d0c6ad7c21def8/README.md)

> The time may vary depending on your build machine, but in this example, this code took 157.2 seconds to run.
>
> — [earthly.dev/blog/cargo-chef/](https://earthly.dev/blog/cargo-chef/)

> [+] Building 138.8s (11/11) FINISHED
>
> — [earthly.dev/blog/cargo-chef/](https://earthly.dev/blog/cargo-chef/)

> You can see that you saved a few seconds, but the majority of the build time was spent compiling the Cargo dependencies, even though they weren’t updated.
>
> — [earthly.dev/blog/cargo-chef/](https://earthly.dev/blog/cargo-chef/)

> As you can see, this build took 187.6 seconds because you’re installing the dependencies for the first time.
>
> — [earthly.dev/blog/cargo-chef/](https://earthly.dev/blog/cargo-chef/)

> [+] Building 151.6s (17/17) FINISHED
>
> — [earthly.dev/blog/cargo-chef/](https://earthly.dev/blog/cargo-chef/)

> [+] Building 22.9s (17/17) FINISHED
>
> — [earthly.dev/blog/cargo-chef/](https://earthly.dev/blog/cargo-chef/)

> To get full efficiency from cargo-chef, you must use the same Rust version in all stages.
>
> — [earthly.dev/blog/cargo-chef/](https://earthly.dev/blog/cargo-chef/)

</details>
