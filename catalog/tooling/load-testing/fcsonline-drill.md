# Drill (YAML-driven HTTP load tester)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [HTTP load testing](README.md)</sub>

**Tier B** (independent measurement) · ❌ Doesn't hold up · Open source · `Rust` · `GPL-3.0` · 🟢 active

> Rust HTTP load tester with Ansible-style YAML plans; the one independent benchmark (2020) measured 176 req/s against wrk's 50,000+.

| | |
|---|---|
| **Beats** | wrk 4.1.0 for raw request rate, with Locust 0.13.5, k6 0.26.0 and the other tools in Grafana's 2020 review |
| **Claimed result** | Drill 0.5.0: "~180 requests/second" at best while maxing out four CPU cores, measured as 175 RPS to 176 RPS; wrk "over 50,000 RPS in the same environment"; a curl-in-bash script 147 RPS; Locust in a single process ~900 RPS. Drill about 0.35% of wrk's rate and 1.2x the curl script (derived from page data) |
| **Workload** | Maximum request rate from one load generator fetching NGINX's default welcome page from a separate machine (eight NGINX workers) over gigabit Ethernet; each tool tuned for its best figure over many runs. |
| **Metric** | throughput (requests per second from one generator) |
| **Hardware** | Load generator: fanless 4-core Celeron server with 8GB RAM; target: 4 GHz i7 iMac with 16 GB RAM, connected through one gigabit switch |
| **OS** | Ubuntu 18.04 on the load generator |
| **Toolchain** | Drill 0.5.0, wrk 4.1.0, Locust 0.13.5, k6 0.26.0 |
| **Measured** | 2020-03 |
| **Last commit** | 2026-06-17 |
| **Platforms** | Linux, macOS and Windows (built with cargo) |
| **Install** | cargo install drill, then drill --benchmark benchmark.yml --stats |
| **Links** | [repository](https://github.com/fcsonline/drill) · [documentation](https://docs.rs/crate/drill/latest) · [benchmark](https://grafana.com/blog/2020/03/03/open-source-load-testing-tool-review/) |

## Verdict

Drill makes no speed claim of its own, and the only published measurement of it is the opposite of fast: in Grafana's 2020 review, Drill 0.5.0 kept four CPU cores busy to produce about 176 requests per second, where wrk did over 50,000 on the same load generator, about 0.35% of wrk's rate (derived from page data), and a bash script looping curl managed 147. That result is now six years old and predates Drill's move from blocking hyper 0.10 to async reqwest and Tokio, but nobody has published a newer measurement.

**Why tier B:** Independent of Drill's author: the reviewer, who works on k6 and flags his bias toward it, ran every tool on the same stated load generator and target with named versions, and links a spreadsheet of raw results. The Drill figure is given in the text rather than charted, and the harness for Drill is just its YAML plan.

## Use it when

- You want a declarative YAML plan of chained requests (captured values, CSV-fed iterations, cookies, assertions, thresholds against a stored run) and modest request rates

## Skip it when

- You need to generate a lot of load from one machine: measure Drill yourself first, or use wrk, oha or Goose
- You need scripted logic beyond what the YAML syntax offers

## How it is fast

It isn't, by the only published measurement. Drill 0.5.0 sent requests with blocking hyper 0.10 clients on a pool of threads, and the reviewer saw all four cores saturated for under 200 requests a second. Current releases run iterations as async tasks on Tokio with reqwest, which should behave very differently, but no throughput figures for them have been published.

## What it costs

- YAML plans are quick to write but limited compared with code-based tools such as Goose, k6 or Locust
- GPL-3.0 licensed

## Problems with the evidence

- The measurement is from March 2020 on Drill 0.5.0; Drill has since been rewritten around async reqwest and Tokio (0.9.1 in June 2026), and no newer figure exists
- Drill was left out of the review's measurement-accuracy tests because generating a million requests took too long
- Written for Grafana's k6 blog, with a stated bias toward k6; wrk, not k6, is the reference here, and wrk may itself have been held back by the target (NGINX at about 600% CPU), so the true gap may be larger
- Drill's README makes no performance claim; the entry records the only published comparison against the default tools

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-08</summary>

> Drill 0.5.0 (new)
>
> — [grafana.com/blog/2020/03/03/open-source-load-testing-tool-review/](https://grafana.com/blog/2020/03/03/open-source-load-testing-tool-review/)

> But when I run it in my test setup it maxes out four CPU cores to produce a mindbogglingly low ~180 requests/second.
>
> — [grafana.com/blog/2020/03/03/open-source-load-testing-tool-review/](https://grafana.com/blog/2020/03/03/open-source-load-testing-tool-review/)

> Compare this to Wrk (written in C) that does over 50,000 RPS in the same environment and you see what I mean.
>
> — [grafana.com/blog/2020/03/03/open-source-load-testing-tool-review/](https://grafana.com/blog/2020/03/03/open-source-load-testing-tool-review/)

> With curl-basher.sh I manage to eke out 147 RPS in my test setup (a very stable 147 RPS, I have to say) and Drill does 175 RPS to 176 RPS, so it is only 20% faster.
>
> — [grafana.com/blog/2020/03/03/open-source-load-testing-tool-review/](https://grafana.com/blog/2020/03/03/open-source-load-testing-tool-review/)

> If I had run Locust in just one instance it would only have been able to generate ~900 RPS.
>
> — [grafana.com/blog/2020/03/03/open-source-load-testing-tool-review/](https://grafana.com/blog/2020/03/03/open-source-load-testing-tool-review/)

> I used a small, fanless, 4-core Celeron server running Ubuntu 18.04 with 8GB RAM as the load generator machine.
>
> — [grafana.com/blog/2020/03/03/open-source-load-testing-tool-review/](https://grafana.com/blog/2020/03/03/open-source-load-testing-tool-review/)

> For target, I used a 4Ghz i7 iMac with 16G RAM.
>
> — [grafana.com/blog/2020/03/03/open-source-load-testing-tool-review/](https://grafana.com/blog/2020/03/03/open-source-load-testing-tool-review/)

> Oh and Drill got excluded from these tests. It just took way too much time to generate 1 million transactions using Drill.
>
> — [grafana.com/blog/2020/03/03/open-source-load-testing-tool-review/](https://grafana.com/blog/2020/03/03/open-source-load-testing-tool-review/)

> hyper = "0.10.13"
>
> — [github.com/fcsonline/drill/blob/638d6e5c15ff71a9512276ffbcf375992f7…](https://github.com/fcsonline/drill/blob/638d6e5c15ff71a9512276ffbcf375992f757d61/Cargo.toml)

> reqwest = { version = "0.13.4", features = ["cookies", "hickory-dns"] }
>
> — [github.com/fcsonline/drill/blob/0964bded9deb22f12d7059b1919bdab96cc…](https://github.com/fcsonline/drill/blob/0964bded9deb22f12d7059b1919bdab96cc92783/Cargo.toml)

</details>
