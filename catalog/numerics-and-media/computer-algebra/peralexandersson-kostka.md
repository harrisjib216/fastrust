# kostka (Ehrhart polynomials of Gelfand-Tsetlin polytopes)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Computer algebra](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

> Rust tool computing Gelfand-Tsetlin Ehrhart polynomials in milliseconds where OSCAR/polymake took minutes, thanks to a reciprocity-based algorithm.

| | |
|---|---|
| **Beats** | OSCAR/polymake (with Normaliz) for Ehrhart polynomials, and Buch's lrcalc (C) for the Kostka evaluations |
| **Claimed result** | GT polytopes of partitions of 10 (dimension 12-17): kostka 2 ms vs OSCAR/polymake 666 s, 21 ms vs 1988 s (different machines; ratios indicative). Versus lrcalc: over 8 minutes (491 s) vs 1 ms at dimension 10. Order polytopes: polymake exhausts the 5 s cap on fence(14), DP 6 ms |
| **Workload** | Computing Ehrhart polynomials of Gelfand-Tsetlin polytopes from Kostka coefficients (and h*-vectors of order polytopes), single thread |
| **Metric** | Wall time per Ehrhart polynomial |
| **Hardware** | Desktop, single thread (model not stated); OSCAR timings from a laptop in a cited paper |
| **Measured** | 2026-05 |
| **Last commit** | 2026-09-16 |
| **Platforms** | Command-line tool built with cargo |
| **Install** | git clone https://github.com/PerAlexandersson/kostka && cargo build --release (retired; the README points to Ehrcalc and lrcalc-rs) |
| **Links** | [repository](https://github.com/PerAlexandersson/kostka) · [documentation](https://arxiv.org/abs/2605.22378) · [benchmark](https://arxiv.org/html/2605.22378v2) |

## Verdict

The speedups are large but come from a specialised algorithm, Ehrhart-Macdonald reciprocity with a dynamic program over Gelfand-Tsetlin patterns, rather than from Rust, and the headline OSCAR comparison mixes machines: kostka's 2 ms against 666 s for OSCAR/polymake on one case uses OSCAR timings taken from another paper on a laptop, which the authors say should be read as indicative. The same-machine comparisons hold: lrcalc needs 491 s for the eleven evaluations of GT((3,3,3),(1^9)) where kostka takes 1 ms, and on order polytopes polymake hits its 5 s cap on fence(14) where the DP takes 6 ms.

**Why tier C:** First-party arXiv paper with public code; the lrcalc and order-polytope runs share one desktop machine, but the OSCAR column comes from a different paper and laptop, and no CPU model or compiler version is given.

## Use it when

- Ehrhart polynomials or h*-vectors of Gelfand-Tsetlin or order polytopes
- Batches of Kostka-coefficient stretches

## Skip it when

- General polytopes without Gelfand-Tsetlin or poset structure: the method does not apply
- New work: the repository is retired in favour of Ehrcalc

## How it is fast

Evaluating the Ehrhart polynomial at negative integers reduces, by Ehrhart-Macdonald reciprocity, to counting strict Gelfand-Tsetlin patterns, which are often zero or tiny; an adaptive strategy picks the cheapest positive or negative evaluation points, and the polynomial is recovered by exact interpolation, instead of building the polytope's full vertex description and triangulating it as polymake/Normaliz does.

## What it costs

- Specialised to Gelfand-Tsetlin and order polytopes

## Problems with the evidence

- Algorithmic speedup, not a language one
- OSCAR numbers come from another paper on different hardware
- Repository is retired and frozen

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> Even lrcalc (highly optimized C code) takes over 8 minutes for the 11 evaluations needed for
>
> — [arxiv.org/html/2605.22378v2](https://arxiv.org/html/2605.22378v2)

> at dimension 10, compared to 1 ms for our dynamic programming (DP) approach with reciprocity
>
> — [arxiv.org/html/2605.22378v2](https://arxiv.org/html/2605.22378v2)

> (1^{9}) 10 1 ms 491 s
>
> — [arxiv.org/html/2605.22378v2](https://arxiv.org/html/2605.22378v2)

> (2,1^{8}) 12 2 ms 666 s
>
> — [arxiv.org/html/2605.22378v2](https://arxiv.org/html/2605.22378v2)

> (2,1^{8}) 17 21 ms 1988 s
>
> — [arxiv.org/html/2605.22378v2](https://arxiv.org/html/2605.22378v2)

> because the hardware differs, the reported ratios should be read as indicative rather than exact speedups
>
> — [arxiv.org/html/2605.22378v2](https://arxiv.org/html/2605.22378v2)

> All three methods run on the same machine (desktop, single thread).
>
> — [arxiv.org/html/2605.22378v2](https://arxiv.org/html/2605.22378v2)

> fence(14) already exhausts the 5 s cap for
>
> — [arxiv.org/html/2605.22378v2](https://arxiv.org/html/2605.22378v2)

> but the DP finishes in 6 ms.
>
> — [arxiv.org/html/2605.22378v2](https://arxiv.org/html/2605.22378v2)

</details>
