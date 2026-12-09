# lean-agentic (hash-consed term equality)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier D** (directional only) · ❌ Doesn't hold up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Lean-style dependent type kernel with hash-consed terms; its '150x faster equality' figure is not backed by any benchmark.

| | |
|---|---|
| **Beats** | Structural (recursive) equality of type-theory terms, which the README puts at 45 ns |
| **Claimed result** | Hash-consed equality 0.3ns vs 45ns structural comparison (150x); arena allocation 1.9ns (5.25x). No benchmark in the repository produces these figures. |
| **Workload** | Not specified. The only timing code (leanr-wasm benchmarkEquality) creates the variable 42 a thousand times through the interning arena and compares each id with the previous one. |
| **Metric** | ns per equality check (as stated) |
| **Last commit** | 2026-11-06 |
| **Platforms** | Any Rust target; WASM build for the npm package |
| **Install** | cargo add lean-agentic |
| **Links** | [repository](https://github.com/agenticsorg/lean-agentic) · [documentation](https://docs.rs/lean-agentic) · [benchmark](https://github.com/agenticsorg/lean-agentic/blob/a8b10e8597ce835dd6e294a3ef069e3471876945/lean-agentic/README.md) |

## Verdict

The '150x faster term equality' headline (0.3 ns vs 45 ns) has no measurement behind it: the crate has no benchmarks, the workspace's criterion benches cover only the agent runtime, and the one timing loop (in the WASM demo) re-interns the same variable 1,000 times and compares the returned ids, with no structural baseline at all. With hash-consing, equality is a comparison of two u32 TermIds, so it is trivially sub-nanosecond; the cost moves to construction, where every term is hashed and looked up in a HashMap, and that cost is not reported.

**Why tier D:** First-party figures with no harness that produces them; the only timing code measures something else.

## Skip it when

- You need measured performance numbers: none are published for the type checker or the claimed equality speedup
- Construction-heavy workloads, where the per-term hashing and HashMap lookup of interning is the real cost and is unmeasured

## How it is fast

Every term is interned in an arena: constructing a term hashes it, looks the hash up in a HashMap of candidate ids and compares kinds, and returns the existing TermId on a hit. Two interned terms are then equal exactly when their u32 ids are equal, so an equality check is one integer comparison instead of a walk over both trees.

## What it costs

- Interning costs a hash and a map lookup on every term construction, and the arena keeps all terms alive
- Equality by id only works for terms from the same arena

## Problems with the evidence

- The 45 ns structural-equality baseline does not correspond to any code in the repository
- The WASM 'benchmarkEquality' loop times interning plus id comparison of an identical leaf term, not structural equality of non-trivial terms
- The same '150x faster' phrase is reused elsewhere in the README for an unrelated AgentDB retrieval claim
- Sharing terms and checking identity before recursing is a common technique in proof kernels, so unshared structural equality is not the realistic default for this kind of tool

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-08</summary>

> - **⚡ Hash-Consing**: 150x faster term equality (0.3ns vs 45ns structural comparison)
>
> — [github.com/agenticsorg/lean-agentic/blob/a8b10e8597ce835dd6e294a3ef…](https://github.com/agenticsorg/lean-agentic/blob/a8b10e8597ce835dd6e294a3ef069e3471876945/lean-agentic/README.md)

> | Hash-consed equality | 0.3ns | 150x | | Arena allocation | 1.9ns | 5.25x |
>
> — [github.com/agenticsorg/lean-agentic/blob/a8b10e8597ce835dd6e294a3ef…](https://github.com/agenticsorg/lean-agentic/blob/a8b10e8597ce835dd6e294a3ef069e3471876945/lean-agentic/README.md)

> - **0.3ns** equality (150x faster than structural)
>
> — [github.com/agenticsorg/lean-agentic/blob/a8b10e8597ce835dd6e294a3ef…](https://github.com/agenticsorg/lean-agentic/blob/a8b10e8597ce835dd6e294a3ef069e3471876945/lean-agentic/README.md)

> #[derive(Debug, Copy, Clone, PartialEq, Eq, Hash, PartialOrd, Ord)] pub struct TermId(u32);
>
> — [github.com/agenticsorg/lean-agentic/blob/a8b10e8597ce835dd6e294a3ef…](https://github.com/agenticsorg/lean-agentic/blob/a8b10e8597ce835dd6e294a3ef069e3471876945/lean-agentic/src/term.rs)

> // Check cache for existing term         if let Some(candidates) = self.cache.get(&hash) {
>
> — [github.com/agenticsorg/lean-agentic/blob/a8b10e8597ce835dd6e294a3ef…](https://github.com/agenticsorg/lean-agentic/blob/a8b10e8597ce835dd6e294a3ef069e3471876945/lean-agentic/src/arena.rs)

> // Create 1000 identical terms         let start = Instant::now();         let mut last_id = self.arena.mk_var(42);         for _ in 0..1000 {             let id = self.arena.mk_var(42);             let _ = id == last_id; // O(1) pointer equality             last_id = id;         }
>
> — [github.com/agenticsorg/lean-agentic/blob/a8b10e8597ce835dd6e294a3ef…](https://github.com/agenticsorg/lean-agentic/blob/a8b10e8597ce835dd6e294a3ef069e3471876945/leanr-wasm/src/lib.rs)

> - **150x faster retrieval** vs legacy (100µs vs 15ms)
>
> — [github.com/agenticsorg/lean-agentic/blob/a8b10e8597ce835dd6e294a3ef…](https://github.com/agenticsorg/lean-agentic/blob/a8b10e8597ce835dd6e294a3ef069e3471876945/README.md)

</details>
