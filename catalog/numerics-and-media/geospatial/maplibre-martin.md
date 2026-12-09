# Martin (PostGIS, MBTiles and PMTiles vector tile server)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Geospatial formats and algorithms](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Rust vector tile server for PostGIS, MBTiles and PMTiles; an independent thesis found it 3-49x quicker per tile than Tegola and pg_tileserv on the same PostGIS data.

| | |
|---|---|
| **Beats** | pg_tileserv and Tegola (both Go), the common PostGIS-backed vector tile servers, serving the same PostGIS tables |
| **Claimed result** | Average response time over 100 tile requests, test 1: Martin 95 ms vs Tegola 324 ms and pg_tileserv 741 ms (1 client); 62 ms vs 1481 ms and 3012 ms (10 clients). Test 2 (1 client): 122 ms vs 500 ms and 1329 ms. Thesis summary: 'two to three times faster than the second fastest server'; ratios 3.4x to 49x (derived from page data) |
| **Workload** | Apache JMeter fetching vector tiles from the same PostGIS database (Swiss cadastral and topographic layers) through each server in its own Docker container, five test scenarios at 1, 10 and 100 concurrent threads, servers run one after another. |
| **Metric** | average response time per tile request |
| **Hardware** | A Linux instance on Infomaniak's public cloud (size not stated) |
| **OS** | Linux, Docker |
| **Toolchain** | Martin v0.16.0 container image, pg_tileserv 20240131 image, Tegola latest image (April 2024) |
| **Measured** | 2024-04 |
| **Last commit** | 2026-12-07 |
| **Platforms** | Linux, macOS, Windows; Docker images |
| **Install** | cargo install martin, Homebrew, Docker image ghcr.io/maplibre/martin, or release binaries |
| **Links** | [repository](https://github.com/maplibre/martin) · [documentation](https://maplibre.org/martin/) · [benchmark](https://github.com/FabianRechsteiner/vector-tiles-benchmark/blob/0251d741936e55cbd960d24e2d74d0796c1ff1ee/README.md) |

## Verdict

An independent master's thesis benchmark of six PostGIS-backed tile servers found Martin fastest in every scenario: with one client it averaged 95 ms on test 1 against 324 ms for Tegola and 741 ms for pg_tileserv, and with ten concurrent clients 62 ms against 1,481 ms and 3,012 ms. The README sums it up as two to three times faster than the runner-up; at ten clients the gap is far wider. The run is from April 2024 with Martin 0.16, and at 100 clients the heaviest scenario slowed every server to over 40 s.

**Why tier B:** An academic thesis independent of the Martin authors, with the Docker Compose setup, server configs, JMeter test plans and raw per-request CSVs published; the cloud instance size is not stated.

## Use it when

- Serving dynamic vector tiles straight from PostGIS tables, views or functions
- Mixing PostGIS sources with pre-built MBTiles or PMTiles behind one endpoint

## Skip it when

- You need OGC API Tiles or Features compliance more than raw speed (the thesis's ldproxy and TiPg cover more of it)
- Static tile sets that a CDN or object store can serve directly

## How it is fast

It builds tiles with a single ST_AsMVT query per request inside PostGIS, keeps a pooled set of database connections on an async Actix/Tokio server, and adds almost no work of its own between the database and the HTTP response.

## What it costs

- Needs PostGIS 3 or newer for ST_AsMVT-based tile generation

## Problems with the evidence

- April 2024 run with Martin 0.16; all servers have had releases since
- One cloud instance with database and servers co-located; instance size not given
- At 100 concurrent clients the heaviest scenario took over 40 s per request for every server, and pg_tileserv recorded only 4 samples in some 100-client scenarios

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-08</summary>

> The Martin server delivered the tiles two to three times faster than the second fastest server. LdProxy took 4 to 70 times longer than Martin to deliver the tiles.
>
> — [github.com/FabianRechsteiner/vector-tiles-benchmark/blob/0251d74193…](https://github.com/FabianRechsteiner/vector-tiles-benchmark/blob/0251d741936e55cbd960d24e2d74d0796c1ff1ee/README.md)

> Across all test scenarios, the Martin server showed the fastest performance in serving the tiles.
>
> — [github.com/FabianRechsteiner/vector-tiles-benchmark/blob/0251d74193…](https://github.com/FabianRechsteiner/vector-tiles-benchmark/blob/0251d741936e55cbd960d24e2d74d0796c1ff1ee/README.md)

> I established a [public cloud](https://www.infomaniak.com/de/hosting/public-cloud) infrastructure through the Swiss cloud provider Infomaniak, deploying a Linux instance.
>
> — [github.com/FabianRechsteiner/vector-tiles-benchmark/blob/0251d74193…](https://github.com/FabianRechsteiner/vector-tiles-benchmark/blob/0251d741936e55cbd960d24e2d74d0796c1ff1ee/README.md)

> Label;# Samples;Average;Min;Max;Std. Dev.;Error %;Throughput;Received KB/sec;Sent KB/sec;Avg. Bytes
>
> — [github.com/FabianRechsteiner/vector-tiles-benchmark/blob/0251d74193…](https://github.com/FabianRechsteiner/vector-tiles-benchmark/blob/0251d741936e55cbd960d24e2d74d0796c1ff1ee/vector-tiles-benchmark/test_results/summary_all_server_total.csv)

> martin_1:Test_1;100;95;0;384;29.66;0.00%;10.42535;1060.59;1.42;104173 martin_1:Test_2;100;122;0;424;35.93;0.00%;8.11886;1001.71;4.47;126342
>
> — [github.com/FabianRechsteiner/vector-tiles-benchmark/blob/0251d74193…](https://github.com/FabianRechsteiner/vector-tiles-benchmark/blob/0251d741936e55cbd960d24e2d74d0796c1ff1ee/vector-tiles-benchmark/test_results/summary_all_server_total.csv)

> martin_10:Test_1;100;62;0;83;7.41;0.00%;148.58841;15116.11;20.17;104173
>
> — [github.com/FabianRechsteiner/vector-tiles-benchmark/blob/0251d74193…](https://github.com/FabianRechsteiner/vector-tiles-benchmark/blob/0251d741936e55cbd960d24e2d74d0796c1ff1ee/vector-tiles-benchmark/test_results/summary_all_server_total.csv)

> pg_tileserv_1:Test_1;100;741;0;918;56.91;0.00%;1.34673;154.55;0.2;117515 pg_tileserv_1:Test_2;100;1329;0;1625;75.43;0.00%;0.7514;106.56;0.45;145214.8
>
> — [github.com/FabianRechsteiner/vector-tiles-benchmark/blob/0251d74193…](https://github.com/FabianRechsteiner/vector-tiles-benchmark/blob/0251d741936e55cbd960d24e2d74d0796c1ff1ee/vector-tiles-benchmark/test_results/summary_all_server_total.csv)

> pg_tileserv_10:Test_1;100;3012;0;7360;1223.73;0.00%;2.7462;315.2;0.41;117530.1
>
> — [github.com/FabianRechsteiner/vector-tiles-benchmark/blob/0251d74193…](https://github.com/FabianRechsteiner/vector-tiles-benchmark/blob/0251d741936e55cbd960d24e2d74d0796c1ff1ee/vector-tiles-benchmark/test_results/summary_all_server_total.csv)

> tegola_1:Test_1;100;324;0;401;22.31;0.00%;3.07636;302.95;0.47;100840.6 tegola_1:Test_2;100;500;0;614;39.31;0.00%;1.9937;249.91;1.25;128357
>
> — [github.com/FabianRechsteiner/vector-tiles-benchmark/blob/0251d74193…](https://github.com/FabianRechsteiner/vector-tiles-benchmark/blob/0251d741936e55cbd960d24e2d74d0796c1ff1ee/vector-tiles-benchmark/test_results/summary_all_server_total.csv)

> tegola_10:Test_1;100;1481;0;2049;234.04;0.00%;6.19502;609.65;0.96;100771.8
>
> — [github.com/FabianRechsteiner/vector-tiles-benchmark/blob/0251d74193…](https://github.com/FabianRechsteiner/vector-tiles-benchmark/blob/0251d741936e55cbd960d24e2d74d0796c1ff1ee/vector-tiles-benchmark/test_results/summary_all_server_total.csv)

> martin_100:Test_2;100;40600;0;40749;122.99;0.00%;2.4484;302.09;1.35;126342
>
> — [github.com/FabianRechsteiner/vector-tiles-benchmark/blob/0251d74193…](https://github.com/FabianRechsteiner/vector-tiles-benchmark/blob/0251d741936e55cbd960d24e2d74d0796c1ff1ee/vector-tiles-benchmark/test_results/summary_all_server_total.csv)

> image: ghcr.io/maplibre/martin:v0.16.0
>
> — [github.com/FabianRechsteiner/vector-tiles-benchmark/blob/0251d74193…](https://github.com/FabianRechsteiner/vector-tiles-benchmark/blob/0251d741936e55cbd960d24e2d74d0796c1ff1ee/compose.yaml)

> image: pramsey/pg_tileserv:20240131
>
> — [github.com/FabianRechsteiner/vector-tiles-benchmark/blob/0251d74193…](https://github.com/FabianRechsteiner/vector-tiles-benchmark/blob/0251d741936e55cbd960d24e2d74d0796c1ff1ee/compose.yaml)

</details>
