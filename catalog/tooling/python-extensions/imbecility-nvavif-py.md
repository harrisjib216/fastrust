# nvavif_py (NVENC AVIF encoder and dav1d decoder for Python)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> PyO3 package for NVENC AVIF encoding and dav1d decoding; claims 3-4x faster decoding than Pillow, but against a stale libaom-based Pillow baseline and without hardware.

| | |
|---|---|
| **Beats** | Pillow's AVIF support (built into wheels since 11.3, libavif with dav1d for decoding; formerly the pillow-avif-plugin) and OpenCV cv2.imread |
| **Claimed result** | Decoding a 5184×3456px AVIF to a NumPy array: nvavif_py ~80ms; Pillow (pillow-avif-plugin) ~360ms (320ms in the other table); OpenCV ~280ms; imageio + av ~400ms; '3–4× faster than standard tools'. |
| **Workload** | Decoding one 5184x3456 AVIF file from disk into an RGB NumPy array |
| **Metric** | decode time (ms), single approximate figure |
| **Last commit** | 2026-04-11 |
| **Platforms** | Linux x86_64 and Windows x64; NVENC encoding needs an NVIDIA Ada Lovelace or newer GPU (rav1e CPU fallback) |
| **Install** | pip install nvavif_py |
| **Links** | [repository](https://github.com/imbecility/nvavif-py) · [documentation](https://github.com/imbecility/nvavif-py/blob/069e03ab464d17d3ef8d0cfd40c8ed02e66e2ed5/README.md) · [benchmark](https://github.com/imbecility/nvavif-py/blob/069e03ab464d17d3ef8d0cfd40c8ed02e66e2ed5/README.md) |

## Verdict

The '3-4x faster than standard Pillow' decoding claim is approximate (~80 ms vs ~360 ms for one 5184x3456 AVIF), states no hardware or versions, and disagrees with itself (Pillow is 320 ms in one table and ~360 ms in another). It also attributes Pillow's time to libaom, but Pillow 11.3's wheels decode AVIF with dav1d, the same decoder nvavif_py uses, so the remaining gap can only come from YUV-to-RGB conversion and copies and needs re-measuring against current Pillow.

**Why tier D:** First-party, rounded single figures for one image, no hardware, versions or harness; the baseline description is out of date.

## Use it when

- You encode many images to AVIF on a machine with an RTX 40/50-series GPU

## Skip it when

- You only decode AVIF: Pillow 11.3+ already uses dav1d, so measure before switching

## How it is fast

Decoding uses dav1d through libavformat and a Rust fixed-point YUV-to-RGB converter parallelized with rayon, writing straight into a NumPy buffer; encoding offloads AV1 to the GPU's NVENC block.

## What it costs

- GPU encoding needs specific NVIDIA hardware and drivers; NVENC trades compression efficiency for speed

## Problems with the evidence

- Approximate, inconsistent figures (320 ms vs ~360 ms for Pillow) from one image
- Pillow baseline described as libaom-based, which is stale since Pillow 11.3
- No hardware, OS or library versions stated

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> | Decode time       | 320ms (5184×3456px AVIF) | **~80ms**                   |
>
> — [github.com/imbecility/nvavif-py/blob/069e03ab464d17d3ef8d0cfd40c8ed…](https://github.com/imbecility/nvavif-py/blob/069e03ab464d17d3ef8d0cfd40c8ed02e66e2ed5/README.md)

> | **nvavif_py**               | **~80ms** | Includes disk I/O + decode + YUV→RGB     | | Pillow (pillow-avif-plugin) | ~360ms    | Uses libaom (slow) + extra memory copies | | OpenCV (`cv2.imread`)       | ~280ms    | Uses libavcodec + swscale (float math)   | | imageio + av                | ~400ms    | Python overhead + PyAV wrapper           |
>
> — [github.com/imbecility/nvavif-py/blob/069e03ab464d17d3ef8d0cfd40c8ed…](https://github.com/imbecility/nvavif-py/blob/069e03ab464d17d3ef8d0cfd40c8ed02e66e2ed5/README.md)

> > **Speedup:** nvavif_py is **3–4× faster** than standard tools.
>
> — [github.com/imbecility/nvavif-py/blob/069e03ab464d17d3ef8d0cfd40c8ed…](https://github.com/imbecility/nvavif-py/blob/069e03ab464d17d3ef8d0cfd40c8ed02e66e2ed5/README.md)

> | **AV1 Decoder**     | `dav1d` — the world's fastest AV1 decoder, written in hand-tuned C.           |
>
> — [github.com/imbecility/nvavif-py/blob/069e03ab464d17d3ef8d0cfd40c8ed…](https://github.com/imbecility/nvavif-py/blob/069e03ab464d17d3ef8d0cfd40c8ed02e66e2ed5/README.md)

> Support for reading and writing AVIF images is now included in Pillow's wheels, except for Windows ARM64 and iOS. libaom is available as an encoder and dav1d as a decoder.
>
> — [github.com/python-pillow/Pillow/blob/f10048c2cb8c85da1cc2e06c4a38e6…](https://github.com/python-pillow/Pillow/blob/f10048c2cb8c85da1cc2e06c4a38e6f771418000/docs/releasenotes/11.3.0.rst)

</details>
