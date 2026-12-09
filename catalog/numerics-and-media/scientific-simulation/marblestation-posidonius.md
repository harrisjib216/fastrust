# Posidonius (N-body code with tidal effects)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Domain scientific simulators (ecology, neuroscience, particle transport)](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust integrator with a Python package for defining cases` · `AGPL-3.0-or-later` · 🟡 stale

> Rust N-body code for tidal evolution of planetary systems; its 2017 paper reports it six times faster than the Fortran Mercury-T it reimplements, with no published timings.

| | |
|---|---|
| **Beats** | Mercury-T, the Fortran N-body code with the same tidal, rotational-flattening and general-relativity model |
| **Claimed result** | Six times faster than Mercury-T on average (more than six times in the conclusions) |
| **Workload** | Reproducing Mercury-T simulations of tidally evolving planetary systems (Bolmont 2013 and Bolmont et al. 2015 cases, and TRAPPIST-1). |
| **Metric** | time |
| **Measured** | 2017-12 |
| **Last commit** | 2024-10-30 |
| **Platforms** | Linux and macOS (anywhere Rust and Python build) |
| **Install** | cargo install --path . and pip install . from a clone |
| **Links** | [repository](https://github.com/marblestation/posidonius) · [documentation](https://github.com/marblestation/posidonius#readme) · [benchmark](https://arxiv.org/html/1712.01281v1) |

## Verdict

The 2017 paper reports that Posidonius ran six times faster than Mercury-T on average while reproducing published Mercury-T simulations. That is a single sentence with no timings, hardware or compiler settings. The authors say the gain is not strictly linked to Rust, and the two codes use different integrators (WHFast with a midpoint spin integrator vs Mercury-T's), so it is a whole-code comparison rather than a like-for-like one.

**Why tier D:** First-party and directional: one sentence with no numbers beyond the ratio, no machine and no compiler details; from 2017.

## Use it when

- You run long tidal-evolution N-body simulations of compact planetary systems
- You want Mercury-T's tidal model with better angular-momentum conservation and a Python case builder

## Skip it when

- You need a measured, reproducible speed comparison: none is published
- You need many bodies: the body count is fixed at compile time

## How it is fast

Uses the WHFast symplectic integrator (in WHDS coordinates) for orbits and a midpoint integrator for spins, with bodies stored in fixed-size stack arrays, instead of Mercury-T's integrator and code structure; the authors attribute the gain to design rather than language.

## What it costs

- AGPL-3.0 licence
- Maximum body count set by a compile-time constant

## Problems with the evidence

- One-sentence, 2017 claim with no timings or hardware
- Different integrators, so speed and accuracy trade differently
- AGPL-3.0

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> In parallel, during the execution of these tests, we measured and compared Posidonius speed and we observed that it is six times faster than Mercury-T in average. This is a significant improvement that is not strictly linked to the chosen programming language, the new code was written with different design patterns not followed in Mercury-T .
>
> — [arxiv.org/html/1712.01281v1](https://arxiv.org/html/1712.01281v1)

> Posidonius is more than six times faster than Mercury-T
>
> — [arxiv.org/html/1712.01281v1](https://arxiv.org/html/1712.01281v1)

> Posidonius implements the symplectic integrator WHFast ( Rein & Tamayo, 2015 ) without correctors (since tidal forces are velocity dependent).
>
> — [arxiv.org/html/1712.01281v1](https://arxiv.org/html/1712.01281v1)

> all the bodies of a simulation are stored in arrays allocated in the stack for faster access. The array has a fixed size for all the simulations (defined by a constant in the code)
>
> — [arxiv.org/html/1712.01281v1](https://arxiv.org/html/1712.01281v1)

> It uses a symplectic integrator (WHFast, [Rein & Tamayo 2015](http://adsabs.harvard.edu/abs/2015MNRAS.452..376R)) to compute the evolution of positions and velocities
>
> — [github.com/marblestation/posidonius/blob/68ec87f7fa073474f098093850…](https://github.com/marblestation/posidonius/blob/68ec87f7fa073474f09809385067669bc51cf904/README.md)

</details>
