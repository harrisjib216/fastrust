# Computer algebra

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md)</sub>

**The default:** Mathematica or SymPy; FLINT for polynomial arithmetic and FORM for large expressions.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**algpath (certified homotopy path tracking)**](gitlab-inria-fr-numag-algpath.md) | Rust certified homotopy path tracker; minutes-to-hours faster than Macaulay2's certified tracker and within a few times the step count of uncertified HomotopyContinuation.jl. | C | ✅ Holds up |
| [**latred (parallel LLL lattice basis reduction)**](etairi-latred.md) | Multithreaded LLL reduction in Rust: seconds where fplll takes hours, and 3x to 40x faster than BLASter. | C | ✅ Holds up |
| [**Symbolica (computer algebra system)**](symbolica-dev-symbolica.md) | Rust computer algebra system; a 7-variable polynomial GCD took 2 s vs 89 s in Mathematica and over an hour in SymPy; beat FLINT in 179 of 291 cases but trails it on exact division. | C | ✅ Holds up |
| [**cyclotomic (exact cyclotomic field arithmetic)**](cyclotomicfields-cyclotomic.md) | Rust cyclotomic field arithmetic; 4.2-6.4x faster than GAP on character-table tensor decompositions when its table preparation is left out of the timing. | C | 🟡 Holds up in part |
| [**kostka (Ehrhart polynomials of Gelfand-Tsetlin polytopes)**](peralexandersson-kostka.md) | Rust tool computing Gelfand-Tsetlin Ehrhart polynomials in milliseconds where OSCAR/polymake took minutes, thanks to a reciprocity-based algorithm. | C | 🟡 Holds up in part |
| [**lrcalc-rs (Littlewood-Richardson calculator)**](peralexandersson-lrcalc-rs.md) | Drop-in Rust lrcalc replacement that runs at parity with Buch's C library on ordinary LR coefficients and wins only on new Kostka and stretched-coefficient algorithms. | C | 🟡 Holds up in part |
| [**rssn-advanced (JIT evaluation)**](apich-organization-rssn-advanced.md) | Symbolic expression engine with a Cranelift JIT; evaluates expressions 1.5-43x faster than NumPy by fusing them into one loop, unmeasured against numexpr or Numba. | C | 🟡 Holds up in part |
| [**square-rulerpack (SIQS integer factoring with a Rust engine for Python)**](oppressionslayer-square-rulerpack.md) | Self-initialising quadratic sieve with a Rust engine for Python; factors 60-digit semiprimes in under a second where sympy.factorint takes minutes. | C | 🟡 Holds up in part |
| [**wigners (Wigner 3j / Clebsch-Gordan coefficients)**](luthaf-wigners.md) | Pure-Rust Wigner 3j and Clebsch-Gordan coefficients, 30x to 40x faster than wigner-symbols and far faster than SymPy for small j, but behind a C++ library at small j and behind wigxjpf at large j. | C | 🟡 Holds up in part |
