# JSON querying (jq filters and JSONPath)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md)</sub>

**The default:** jq (the C command-line tool, 1.7+).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**jmespath-rs (JMESPath queries, Python package)**](brixtonpham-jmespath-rs.md) | A Rust drop-in for Python's jmespath; 6.9-14.3x faster queries on AWS and Kubernetes payloads, and 2.9-7.4x faster on raw JSON bytes, in its own benchmark. | C | ✅ Holds up |
| [**jql (JSON query tool)**](yamafaktory-jql.md) | A JSON query tool in Rust with a smaller selector language than jq's; its CI benchmark picks fields out of a 61 MB file 8.7x faster than jq, with no difference on tiny inputs. | C | ✅ Holds up |
| [**jsonata-core (JSONata engine)**](txjmb-jsonata-core.md) | Rust JSONata engine passing all 2013 reference tests; 3.5x-35x faster than jsonata-js on compiled expressions in its own benchmarks. | C | ✅ Holds up |
| [**jaq (jq clone in Rust)**](01mf02-jaq.md) | A jq clone in Rust; its own benchmarks beat jq 1.8.1 on 23 of 30 interpreter-heavy filters, up to about 15x, but lose on 7 and match it on startup. | A | 🟡 Holds up in part |
| [**jsongrep (jg, DFA-based JSON path search)**](micahkepe-jsongrep.md) | grep-like JSON path search compiled to a DFA; about 1.8x faster than the jaq library on simple paths over a 190 MB file and 21x on recursive search, but it is a search tool, not a jq replacement. | A | 🟡 Holds up in part |
| [**Jetro (JSON query and transform engine)**](mitghi-jetro.md) | Rust JSON query language with a planner that ran 24 cold queries about 7-14x faster than jaq and within 1.6x of hand-written serde_json code, in a single-run benchmark. | C | 🟡 Holds up in part |
| [**jist (JSON path lookup, against jq)**](adelamodwala-jist.md) | CLI that pulls one value out of a huge JSON file by path with simdjson; about 17x faster than jq on a 3.3 GB lookup, but it is not a jq-language engine. | C | 🟡 Holds up in part |
| [**pulse-jsonpath-ng (Rust parser front end for jsonpath-ng)**](astekgroup-pulse-jsonpath-ng.md) | Drop-in Rust parser for jsonpath-ng expressions; ~500x on parse() was measured before jsonpath-ng 1.10 stopped rebuilding its PLY tables per call. | C | 🟡 Holds up in part |
| [**jfmt (streaming JSON pretty-printer/compactor CLI)**](crates-io-crates-jfmt.md) | Streaming JSON formatter whose author's rough single runs have it 3.5x faster than jq '.' on 25 MB, because it formats tokens without building a document. | D | 🟡 Holds up in part |
| [**rjq (CLI JSON filter with a field/operator/value query language)**](mainak55512-rjq.md) | Hobby JSON filter with its own condition syntax; its 'nearly 2x faster than jq' rests on a chart image, and it does not run jq programs. | D | 🟡 Holds up in part |
| [**rsonpath (rq, SIMD streaming JSONPath engine)**](rsonquery-rsonpath.md) | Streaming JSONPath engine that uses SIMD to skip irrelevant parts of a document; claims up to 40x over jq, but that figure has no published setup. | D | 🟡 Holds up in part |
| [**rjx (jq-like JSON processor, against jq)**](abhinavcdev-rjx.md) | Small jq-like JSON query tool whose '4-7x faster than jq' rests on unpublished runs over a 21 KB file. | D | ❌ Doesn't hold up |
