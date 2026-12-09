# RustyBGP (multi-threaded BGP daemon)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [DNS, time and routing daemons](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Multi-threaded Rust BGP daemon that converged full tables from 100 neighbors over 5x faster than BIRD or FRRouting in an independent 2021 test, but lost in that tester's smaller or earlier runs.

| | |
|---|---|
| **Beats** | The single-threaded open-source BGP daemons BIRD and FRRouting (bgpd; 7.5.1 and 8.0), with OpenBGPD 7.1 and GoBGP also in the tests |
| **Claimed result** | Old README: "much faster" than other OSS implementations. Independent bgperf, October 2021, 100 neighbors with 800K prefixes each: RustyBGP "> 5 times faster" than BIRD, FRRouting and OpenBGPD; in the detailed run it "completes in 160 seconds, while OpenBGPD completes in 1407s, almost 9 times faster"; at 500 neighbors it "finishes in about 1700 seconds". Same tester, August 2021, before RustyBGP's fixes: "18s compared to 9-10s" for FRRouting at 100 neighbors with 10K prefixes, and "> an order of magnitude slower than FRRouting" with 1000 prefixes and many neighbors |
| **Workload** | bgperf driving a target BGP daemon in Docker: testers (ExaBGP, BIRD, GoBGP or bgpdump2 replaying RouteViews MRT dumps) announce routes from 10 to 1750 neighbors, and the clock stops when a GoBGP monitor has received every prefix and the target has all routes from every neighbor. The headline test plays a full table of about 800K internet prefixes to each of 100 neighbors. |
| **Metric** | elapsed time to full convergence (seconds), plus target CPU and memory |
| **Hardware** | AMD 3950 (32 cores, 64 GB RAM); EC2 m5.24xlarge (96 vCPU, 384 GB); EC2 m5z (48 vCPU, 192 GB) |
| **OS** | Linux (Docker containers; distribution not stated) |
| **Toolchain** | FRRouting 7.5.1 and 8.0, OpenBGPD 7.1, BIRD (version not stated), RustyBGP master as of 2021-09-11 for the later runs; bgperf with bgpdump2, GoBGP, BIRD and ExaBGP testers |
| **Measured** | 2021-10-25 |
| **Last commit** | 2026-11-29 |
| **Platforms** | Linux only (installs routes directly into the kernel FIB); nightly binaries for x86_64 and aarch64 |
| **Install** | Nightly release binary or cargo build --release; takes a GoBGP configuration file and is managed with the GoBGP CLI over the same gRPC API |
| **Links** | [repository](https://github.com/osrg/rustybgp) · [documentation](https://github.com/osrg/rustybgp/blob/34925722b46ebc0a052fde81a356849410cc7ed8/README.md) · [benchmark](https://elegantnetwork.github.io/posts/bgp-perf5-1000-internet-neighbors/) |

## Verdict

The old README called RustyBGP "much faster" than other open-source BGP stacks, linking an independent bgperf test. That test, from October 2021, supports the claim for its own scenario. Playing back full internet tables to 100 neighbors with bgpdump2, RustyBGP finished more than 5 times faster than BIRD and FRRouting, and it handled 500 neighbors when the others stalled at 150-300. The same tester's earlier and other runs do not support a general lead. In August 2021 RustyBGP was 18 s against 9-10 s for FRRouting at 100 neighbors, more than 10x slower in a many-neighbor test, and slowest with internet routes, never finishing at 30 or more neighbors. That was before its author fixed it in September 2021. Even afterwards it was no faster with GoBGP as the route generator, sometimes stopped answering the tester's stats queries and failed most often with 5-second hold timers. The lead comes from using all the cores, and it shows only in very large full-table loads on many-core machines. All of this is from 2021, and the code has been heavily reworked since.

**Why tier B:** Independent: a network engineer's blog series using his public bgperf fork, with hardware, stack versions (except BIRD's) and test shapes stated. Most numbers are in charts; text gives the ratios and a few timings. Runs are few, and the tester calls the posts lab notes.

## Use it when

- You run a route server or route reflector with hundreds of full-table peers on a many-core machine, and convergence time after a restart matters
- You already manage GoBGP through its gRPC API or CLI and want a drop-in daemon that uses more cores

## Skip it when

- You have a handful of peers or small tables: in the independent tests RustyBGP was no faster, and sometimes slower, than FRRouting or BIRD there
- You need a mature, widely deployed routing stack: the tester hit stalls, unresponsive stats queries and hold-timer failures, and RustyBGP ships only nightly builds
- You need FRRouting's full suite (OSPF, IS-IS, Zebra integration) or platforms other than Linux

## How it is fast

BIRD, FRRouting's bgpd and OpenBGPD process updates on essentially one core. RustyBGP runs peers and table work across all cores on Tokio, so with hundreds of neighbors each sending a full table it can use the whole machine. When the load is too small to keep many cores busy, or the tester is the bottleneck, that advantage disappears.

## What it costs

- Uses most of the machine's CPU while converging, where the single-threaded daemons leave cores free
- Supports most but not all GoBGP features, and none of FRRouting's other routing protocols

## Problems with the evidence

- All independent numbers are from August 2021 to February 2022; RustyBGP has been heavily reworked since, and no newer comparison has been published
- The same tester's results swung from slowest to fastest within two months, after RustyBGP's author fixed what the first posts exposed, so a single run is a weak guide
- Most results are charts; the tester describes the posts as lab notes and reports bgperf's own limits affecting results
- The tester could not reproduce the larger leads RustyBGP's author had posted, and said their methods differ

## Evidence

<details>
<summary>24 quotes from the sources, checked 2026-12-08</summary>

> RustyBGP is [much faster](https://elegantnetwork.github.io/posts/bgp-perf5-1000-internet-neighbors/) than other OSS implementations. One reason of the high performance is that RustyBGP is designed to exploit multicore processors.
>
> — [github.com/osrg/rustybgp/blob/471849e098dc6ea516e44fe3c6219d23a8a70…](https://github.com/osrg/rustybgp/blob/471849e098dc6ea516e44fe3c6219d23a8a70ad1/README.md)

> RustyBGP is a BGP implementation written in Rust, designed for high performance on multicore systems.
>
> — [github.com/osrg/rustybgp/blob/34925722b46ebc0a052fde81a356849410cc7…](https://github.com/osrg/rustybgp/blob/34925722b46ebc0a052fde81a356849410cc7ed8/README.md)

> For the first I’m using different hardware: home computer with 64 GB RAM, EC2 M5.24xlarge 24 with 96 cores and 384 GB RAM, and EC2 M5z with 48 cores and 192 GB RAM.
>
> — [elegantnetwork.github.io/posts/bgp-perf5-1000-internet-neighbors/](https://elegantnetwork.github.io/posts/bgp-perf5-1000-internet-neighbors/)

> The baseline is 100 neighbors with 800K prefixes each.
>
> — [elegantnetwork.github.io/posts/bgp-perf5-1000-internet-neighbors/](https://elegantnetwork.github.io/posts/bgp-perf5-1000-internet-neighbors/)

> All four stacks can all handle this load. Second, RustyBGP is > 5 times faster. That’s pretty amazing. FRRouting is a little bit faster than BIRD, and OpenBGPD is the slowest.
>
> — [elegantnetwork.github.io/posts/bgp-perf5-1000-internet-neighbors/](https://elegantnetwork.github.io/posts/bgp-perf5-1000-internet-neighbors/)

> On the other hand, RustyBGP completes in 160 seconds, while OpenBGPD completes in 1407s, almost 9 times faster.
>
> — [elegantnetwork.github.io/posts/bgp-perf5-1000-internet-neighbors/](https://elegantnetwork.github.io/posts/bgp-perf5-1000-internet-neighbors/)

> These are pretty much as expected since the first three can only take advantage of the single core.
>
> — [elegantnetwork.github.io/posts/bgp-perf5-1000-internet-neighbors/](https://elegantnetwork.github.io/posts/bgp-perf5-1000-internet-neighbors/)

> At 500, it finishes in about 1700 seconds, which is not that much longer than the other three took to do 100 neighbors.
>
> — [elegantnetwork.github.io/posts/bgp-perf5-1000-internet-neighbors/](https://elegantnetwork.github.io/posts/bgp-perf5-1000-internet-neighbors/)

> After a while, in some of the tests RustyBGP stops responding to that data, which completely freaks out bgperf and it fails.
>
> — [elegantnetwork.github.io/posts/bgp-perf5-1000-internet-neighbors/](https://elegantnetwork.github.io/posts/bgp-perf5-1000-internet-neighbors/)

> BIRD succeeds at 200 neighbors, and fails at 300.
>
> — [elegantnetwork.github.io/posts/bgp-perf5-1000-internet-neighbors/](https://elegantnetwork.github.io/posts/bgp-perf5-1000-internet-neighbors/)

> The first set of results we’ll look at are from my AMD 3950 32 core machine with 64 GB RAM.
>
> — [elegantnetwork.github.io/posts/followup-measuring-BGP-stacks/](https://elegantnetwork.github.io/posts/followup-measuring-BGP-stacks/)

> While harder to see, BIRD and RustyBGP at 100 neighbors are considerably slower than the two FRRoutings, 18s compared to 9-10s.
>
> — [elegantnetwork.github.io/posts/followup-measuring-BGP-stacks/](https://elegantnetwork.github.io/posts/followup-measuring-BGP-stacks/)

> We’ll start with 10K prefixes. It iterates through 10, 30, 50, and then 100 neighbors.
>
> — [elegantnetwork.github.io/posts/followup-measuring-BGP-stacks/](https://elegantnetwork.github.io/posts/followup-measuring-BGP-stacks/)

> 1000 Prefixes, Many Neighbors
>
> — [elegantnetwork.github.io/posts/followup-measuring-BGP-stacks/](https://elegantnetwork.github.io/posts/followup-measuring-BGP-stacks/)

> RustyBGP also is > an order of magnitude slower than FRRouting.
>
> — [elegantnetwork.github.io/posts/followup-measuring-BGP-stacks/](https://elegantnetwork.github.io/posts/followup-measuring-BGP-stacks/)

> This time I’m using FRRouting 7.5.1 from dockerhub container and FRRouting 8.0 that bgperf compiled from github
>
> — [elegantnetwork.github.io/posts/followup-measuring-BGP-stacks/](https://elegantnetwork.github.io/posts/followup-measuring-BGP-stacks/)

> RustyBGP and GoBGP are the slowest, also RustyBGP, GoBGP, and OpenBGPD don’t have results for 30, 40, or 50 neighbors.
>
> — [elegantnetwork.github.io/posts/comparing-open-source-bgp-internet-r…](https://elegantnetwork.github.io/posts/comparing-open-source-bgp-internet-routes/)

> The other big issue is that my results are not at all the same as the results from the creator of RustyBGP.
>
> — [elegantnetwork.github.io/posts/comparing-open-source-bgp-internet-r…](https://elegantnetwork.github.io/posts/comparing-open-source-bgp-internet-routes/)

> Also, Fujita Tomonori updated RustyBGP based on the results I found and improved it’s performance.
>
> — [elegantnetwork.github.io/posts/bird-on-bird-bgp-perf-episode4/](https://elegantnetwork.github.io/posts/bird-on-bird-bgp-perf-episode4/)

> These tests use the same versions of NOSes as before except for RustyBGP. It’s using the latest as of 2021-09-11.
>
> — [elegantnetwork.github.io/posts/bird-on-bird-bgp-perf-episode4/](https://elegantnetwork.github.io/posts/bird-on-bird-bgp-perf-episode4/)

> Yep, RustyBGP is considerably better than before and now the fastest in this test.
>
> — [elegantnetwork.github.io/posts/bird-on-bird-bgp-perf-episode4/](https://elegantnetwork.github.io/posts/bird-on-bird-bgp-perf-episode4/)

> RustyBGP isn’t faster than the others in this test, but is faster than it was last post.
>
> — [elegantnetwork.github.io/posts/bird-on-bird-bgp-perf-episode4/](https://elegantnetwork.github.io/posts/bird-on-bird-bgp-perf-episode4/)

> I think RustyBGP has the most problems with the hold timer set to 5 seconds.
>
> — [elegantnetwork.github.io/posts/bird-on-bird-bgp-perf-episode4/](https://elegantnetwork.github.io/posts/bird-on-bird-bgp-perf-episode4/)

> Juniper isn’t faster than RustyBGP when using multi-threading.
>
> — [elegantnetwork.github.io/posts/BGP-commercial-stacks/](https://elegantnetwork.github.io/posts/BGP-commercial-stacks/)

</details>
