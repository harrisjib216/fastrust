# modus_ponens (forward-chaining inference engine generator)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Forward-chaining rule engines](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `GPL-3.0+` · 🔴 abandoned

> Generator of PEG-based forward-chaining engines claiming 4 orders of magnitude over CLIPS at 200,000 rules; the CLIPS benchmark's rules contain an unformatted placeholder and never fire.

| | |
|---|---|
| **Beats** | CLIPS 6.30 (RETE-based forward chaining in C), driven from Python through PyCLIPS |
| **Claimed result** | Adding 200 000 rules and 600 000 facts: modus_ponens around 2 minutes vs CLIPS around 7 hours; with 200 000 rules loaded, 4 orders of magnitude faster adding another rule |
| **Workload** | Repeatedly add pairs of transitive 'is-a' rules plus facts, timing the cost of each new rule and fact every 1000 rules up to 200 000 rules |
| **Metric** | Time per added rule or fact (charts) and total run time |
| **Hardware** | Intel i5-8250U @1.60GHz laptop |
| **Measured** | 2021 |
| **Last commit** | 2021-10-28 |
| **Platforms** | Any Rust target |
| **Install** | cargo add modus_ponens modus_ponens_derive |
| **Links** | [repository](https://gitlab.com/enriquepablo/modus_ponens) · [documentation](https://docs.rs/modus_ponens) · [benchmark](https://gitlab.com/enriquepablo/modus_ponens/-/raw/487ac36206466ebdd754e85db91824620c985c9e/README.md) |

## Verdict

The README reports that adding 200 000 rules and 600 000 facts took modus_ponens about 2 minutes and CLIPS about 7 hours, and that at 200 000 rules adding a rule is 4 orders of magnitude faster. The CLIPS script does not run the workload described, though. Its rule conditions are built with Python %-formatting but contain a literal {r} placeholder that is never filled in, so the second condition of every CLIPS rule matches no asserted fact and no CLIPS rule ever fires. The Rust benchmark's rules do match and derive facts. Each CLIPS call also crosses PyCLIPS. The scaling claim, that the cost of adding a rule does not grow with the rule count, may still hold, but this comparison does not show it. The author's own summary elsewhere is that the two are 'in a similar league'.

**Why tier C:** Both benchmark scripts and the laptop are published, but the CLIPS script does different work from the Rust one, and the results are mostly charts.

## Use it when

- Forward chaining over a custom fact syntax described by a PEG grammar
- Knowledge bases that keep growing to hundreds of thousands of rules

## Skip it when

- You need CLIPS or Drools features (salience, retraction, object patterns) or a maintained engine
- Small rule bases, where the author reports the same order of magnitude as CLIPS

## How it is fast

Facts and rule conditions are parsed with a user-supplied pest grammar into paths stored in tries, so adding a fact or rule costs work proportional to its own structure and to its matches rather than to the total number of rules, unlike RETE's growing join network in CLIPS.

## What it costs

- About a KB of memory per fact by the author's measurement
- GPL-3.0 license
- Unmaintained since 2021

## Problems with the evidence

- CLIPS rule conditions in python/benchmark_clips.py contain a literal {r} that is never substituted, so the CLIPS rules never match and the two runs do different work
- CLIPS is timed through PyCLIPS, adding Python call overhead to every operation
- Results are mostly charts; single laptop, no compiler versions

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> and with tens and hundreds of thousands of rules, it is an increasing number of orders   of magnitude faster than CLIPS (e.g., with 200 000 rules in the system, modus\_ponens   is 4 orders of magnitude faster adding another rule, see the results below).
>
> — [gitlab.com/enriquepablo/modus_ponens/-/raw/487ac36206466ebdd754e85d…](https://gitlab.com/enriquepablo/modus_ponens/-/raw/487ac36206466ebdd754e85db91824620c985c9e/README.md)

> The benchmarks shown below consisted on adding 200 000 rules and 600 000 facts, where every 2 rules would be matched by 6 of the facts to produce 4 extra assertions.
>
> — [gitlab.com/enriquepablo/modus_ponens/-/raw/487ac36206466ebdd754e85d…](https://gitlab.com/enriquepablo/modus_ponens/-/raw/487ac36206466ebdd754e85db91824620c985c9e/README.md)

> We are showing the results of 3 runs. Each run took modus\_ponens around 2 minutes, and CLIPS around 7 hours, in my i5-8250U @1.60GHz laptop.
>
> — [gitlab.com/enriquepablo/modus_ponens/-/raw/487ac36206466ebdd754e85d…](https://gitlab.com/enriquepablo/modus_ponens/-/raw/487ac36206466ebdd754e85db91824620c985c9e/README.md)

> We use CLIPS 6.30 as reference implementation of RETE, managed from [PyCLIPS][12].
>
> — [gitlab.com/enriquepablo/modus_ponens/-/raw/487ac36206466ebdd754e85d…](https://gitlab.com/enriquepablo/modus_ponens/-/raw/487ac36206466ebdd754e85db91824620c985c9e/README.md)

> and with in-memory SQLite), and they are in a similar league, each with certain advantages and disadvantages,
>
> — [gitlab.com/enriquepablo/modus_ponens/-/raw/487ac36206466ebdd754e85d…](https://gitlab.com/enriquepablo/modus_ponens/-/raw/487ac36206466ebdd754e85db91824620c985c9e/README.md)

> clips.BuildRule("one%s" % start, "(is-a%s ?x1 ?x2) (a-is-a{r} ?x2 ?x3)" % start, "(assert (is-a%s ?x1 ?x3))" % start, "belogns%s" % start)
>
> — [gitlab.com/enriquepablo/modus_ponens/-/raw/487ac36206466ebdd754e85d…](https://gitlab.com/enriquepablo/modus_ponens/-/raw/487ac36206466ebdd754e85db91824620c985c9e/python/benchmark_clips.py)

> clips.Assert("(a-is-a%s animal thing)" % start)
>
> — [gitlab.com/enriquepablo/modus_ponens/-/raw/487ac36206466ebdd754e85d…](https://gitlab.com/enriquepablo/modus_ponens/-/raw/487ac36206466ebdd754e85db91824620c985c9e/python/benchmark_clips.py)

> let f1 = format!("<X0> ISA{start} <X1> -> <X1> IS{start} <X2> -> <X0> ISA{start} <X2> ◊", start = start);
>
> — [gitlab.com/enriquepablo/modus_ponens/-/raw/487ac36206466ebdd754e85d…](https://gitlab.com/enriquepablo/modus_ponens/-/raw/487ac36206466ebdd754e85db91824620c985c9e/examples/isa-bench/src/main.rs)

</details>
