# GraphQL servers, parsers and federation routers

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md)</sub>

**The default:** async-graphql for servers, graphql-parser for parsing, Apollo Router or @apollo/gateway for federation.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**graphql_query (arena-allocated GraphQL query-language parser, printer and validator)**](stellatehq-graphql-query.md) | A GraphQL query-language parser for gateways and proxies that parses about 8.7x faster than graphql-parser on the kitchen-sink query, from first-party M1 numbers. | B | ✅ Holds up |
| [**Hive Router (The Guild's Rust GraphQL federation router)**](graphql-hive-router.md) | MIT-licensed Rust federation router that served about 4.3-4.8x Apollo Router's requests per second in both The Guild's and ChilliCream's 2026 benchmarks. | B | ✅ Holds up |
| [**hive-federation-composition / @graphql-hive/federation-composition (Rust port of The Guild's Apollo Federation composition, against the TypeScript original)**](graphql-hive-federation-composition-rs.md) | The Guild's Rust port of its Apollo Federation composition library: same supergraph byte for byte, about 9.75x faster than the TypeScript original on its test-suite compositions. | C | ✅ Holds up |
| [**Apollo Router (GraphOS Router, Rust federation gateway)**](apollographql-router.md) | Apollo's Rust federation gateway: claimed 8-10x the Node Apollo Gateway, measured 1.7-3.9x by other vendors in 2026. | B | 🟡 Holds up in part |
| [**Grafbase Gateway (Rust GraphQL federation gateway)**](grafbase-grafbase.md) | Rust federation gateway measured at 3-4.6x Apollo Router's throughput by other vendors, now in maintenance mode after The Guild acquired Grafbase. | B | 🟡 Holds up in part |
| [**Tailcall (configuration-driven GraphQL runtime in Rust)**](tailcallhq-tailcall.md) | A Rust GraphQL runtime whose own benchmark shows it 21x faster than async-graphql, mostly through upstream request deduplication the async-graphql server lacked; the project is gone. | C | 🟡 Holds up in part |
| [**artemis-normalized-cache (normalized GraphQL cache for the artemis client)**](wingertge-artemis.md) | Rust GraphQL normalized cache whose '5x faster than urql' was walked back by its author to 1.5x reads and 0.35-0.7x writes. | D | ❌ Doesn't hold up |
