# binary-greedy-meshing (voxel chunk meshing, against block-mesh-rs)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Polygon clipping and triangulation](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Bitmask greedy mesher for 62^3 voxel chunks: ~100 µs with caller-kept masks, ~700 µs without; the 30x vs block-mesh-rs is anecdotal.

| | |
|---|---|
| **Beats** | block-mesh-rs's greedy_quads, the usual Rust voxel greedy mesher |
| **Claimed result** | fast_mesh ~100 µs, mesh ~700 µs per 62^3 chunk vs block-mesh-rs ~3ms (README: ~30x faster) |
| **Workload** | Greedy-meshing a 62^3 voxel chunk (64^3 with padding) holding a sphere |
| **Metric** | time per chunk (Criterion for this crate; one-off figure for block-mesh-rs) |
| **Hardware** | AMD Ryzen 5 5500 3.60 GHz |
| **Last commit** | 2026-11-14 |
| **Platforms** | Any Rust target |
| **Install** | cargo add binary-greedy-meshing |
| **Links** | [repository](https://github.com/Inspirateur/binary-greedy-meshing) · [documentation](https://docs.rs/binary-greedy-meshing) · [benchmark](https://github.com/Inspirateur/binary-greedy-meshing/blob/c5e5fee2bac9d61d24e9ed6516903125ae428fbb/README.md) |

## Verdict

The '~30x faster than block-mesh-rs' line rests on one sentence (block-mesh took '~3ms' per chunk 'on my machine') with no harness for block-mesh-rs in the repository, set against the ~100 µs of fast_mesh. fast_mesh needs an opacity mask maintained by the caller, and the Criterion bench builds that mask outside the timed loop; the drop-in mesh method that takes only the voxel array is ~700 µs, so about 4x against the same 3 ms (derived from page data). The author also notes results are 'heavily dependant on the geometry', and the benchmarked shape is a sphere in a 62^3 chunk.

**Why tier D:** First-party; its own methods have Criterion benches on a named CPU, but the block-mesh-rs figure is a single approximate number with no published harness.

## Use it when

- Meshing many 62^3 voxel chunks per frame where you can keep opacity masks up to date

## Skip it when

- Chunk sizes other than the 62^3 (64^3 padded) layout
- You only have the voxel array: the plain mesh method is ~7x slower than fast_mesh

## How it is fast

Packs each column of the chunk into a u64 bitmask so face culling and quad merging are shifts and ANDs over whole rows (a port of the C++ Binary Greedy Meshing v2), and reuses its buffers between calls.

## What it costs

- Fixed chunk size and a packed u64 quad format

## Problems with the evidence

- No block-mesh-rs benchmark in the repo
- Mask computation excluded from fast_mesh timings
- Single sphere geometry benchmarked

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> running `cargo bench` on AMD Ryzen 5 5500 3.60 GHz: - "fast_mesh" with opaque voxels only: ~**100 µs** - "mesh" with opaque voxels only: ~**700 µs**
>
> — [github.com/Inspirateur/binary-greedy-meshing/blob/c5e5fee2bac9d61d2…](https://github.com/Inspirateur/binary-greedy-meshing/blob/c5e5fee2bac9d61d24e9ed6516903125ae428fbb/README.md)

> The meshing is also ~30x faster than [block-mesh-rs](https://github.com/bonsairobo/block-mesh-rs) which took **~3ms** to greedy mesh a chunk on my machine.
>
> — [github.com/Inspirateur/binary-greedy-meshing/blob/c5e5fee2bac9d61d2…](https://github.com/Inspirateur/binary-greedy-meshing/blob/c5e5fee2bac9d61d24e9ed6516903125ae428fbb/README.md)

> > NB: the numbers are heavily dependant on the geometry, the more "full" and flat the geometry the faster it is.
>
> — [github.com/Inspirateur/binary-greedy-meshing/blob/c5e5fee2bac9d61d2…](https://github.com/Inspirateur/binary-greedy-meshing/blob/c5e5fee2bac9d61d24e9ed6516903125ae428fbb/README.md)

> // The "fast_mesh" method is ~4x faster     // but requires maintaining an opacity and transparency mask for the chunk
>
> — [github.com/Inspirateur/binary-greedy-meshing/blob/c5e5fee2bac9d61d2…](https://github.com/Inspirateur/binary-greedy-meshing/blob/c5e5fee2bac9d61d24e9ed6516903125ae428fbb/README.md)

> let opaque_mask = bgm::compute_opaque_mask::<CS>(&voxels, &BTreeSet::new());
>
> — [github.com/Inspirateur/binary-greedy-meshing/blob/c5e5fee2bac9d61d2…](https://github.com/Inspirateur/binary-greedy-meshing/blob/c5e5fee2bac9d61d24e9ed6516903125ae428fbb/benches/mesh.rs)

> const CS: usize = 62;
>
> — [github.com/Inspirateur/binary-greedy-meshing/blob/c5e5fee2bac9d61d2…](https://github.com/Inspirateur/binary-greedy-meshing/blob/c5e5fee2bac9d61d24e9ed6516903125ae428fbb/benches/mesh.rs)

</details>
