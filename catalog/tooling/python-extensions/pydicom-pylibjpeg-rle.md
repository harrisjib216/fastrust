# pylibjpeg-rle (DICOM RLE codec for pydicom)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (PyO3) plugin for pylibjpeg/pydicom` · `MIT` · 🟢 active

> Rust RLE Lossless (PackBits) codec plugin for pydicom; up to about 5x faster decoding and 22-27x faster encoding than pydicom's built-in handlers in its own table.

| | |
|---|---|
| **Beats** | pydicom's default RLE Lossless decoder and encoder (NumPy/Python); python-gdcm for encoding |
| **Claimed result** | Time per 1000 decodes, pydicom vs pylibjpeg-rle: OBXXXX1A_rle.dcm (480,000 pixels) 5.7 s vs 1.1 s; 2-frame 11.5 s vs 2.1 s; MR_small_RLE.dcm 0.46 s vs 0.15 s; rtdose_rle_1frame.dcm 0.16 s vs 0.13 s. Time per 1000 encodes, pydicom vs pylibjpeg-rle vs python-gdcm: OBXXXX1A.dcm 30.6 s vs 1.4 s vs 1.5 s; MR_small.dcm 3.0 s vs 0.11 s vs 0.29 s; SC_rgb_32bit.dcm 7.1 s vs 0.32 s vs 0.43 s; ratios about 5.2x and 1.2x for decoding, 21.9x and 27x for encoding (derived from page data) |
| **Workload** | Decoding and encoding the RLE Lossless pixel data of pydicom's test DICOM files (100 to 960,000 pixels, 8 to 32 bits per sample, 1-2 frames), 1000 repetitions each. |
| **Metric** | time per 1000 operations |
| **Measured** | 2025-09 |
| **Last commit** | 2026-11-23 |
| **Platforms** | Linux, macOS and Windows wheels |
| **Install** | pip install pylibjpeg-rle |
| **Links** | [repository](https://github.com/pydicom/pylibjpeg-rle) · [documentation](https://pypi.org/project/pylibjpeg-rle/) · [benchmark](https://github.com/pydicom/pylibjpeg-rle/blob/7a85339c53663063d136bd1b3a1c207cfffe315f/README.md) |

## Verdict

The README's table has the Rust plugin decoding 1.2x-5.4x faster and encoding 6.8x-27x faster than pydicom's built-in RLE handlers across twelve and six test datasets, with the biggest gains on the largest images. Against python-gdcm (C++) encoding it is only 1.1x-3.5x faster (derived from page data).

**Why tier C:** First-party table of times per 1000 operations on pydicom's test files, with no hardware, Python version or benchmark script named.

## Use it when

- You read or write many RLE Lossless DICOM images with pydicom, especially large multi-frame ones
- You encode RLE in pydicom, where the default encoder is the slowest path

## Skip it when

- You mostly decode tiny images (100-pixel rtdose was 0.16 s vs 0.13 s per 1000)
- You already use python-gdcm for encoding; the gap there is small

## How it is fast

The PackBits run-length segments are decoded and encoded byte by byte in compiled Rust, writing straight into the output buffer, instead of pydicom's handler working through the segments in Python with NumPy reshaping.

## What it costs

- An extra native plugin dependency alongside pydicom
- Covers only RLE Lossless; other transfer syntaxes need other pylibjpeg plugins

## Problems with the evidence

- No hardware, Python or pydicom version given; the table was last updated in September 2025
- First-party

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> Time per 1000 decodes, pydicom's default RLE decoder vs. pylibjpeg-rle:
>
> — [github.com/pydicom/pylibjpeg-rle/blob/7a85339c53663063d136bd1b3a1c2…](https://github.com/pydicom/pylibjpeg-rle/blob/7a85339c53663063d136bd1b3a1c207cfffe315f/README.md)

> | OBXXXX1A_rle.dcm            | 480,000 | 480,000 |  5.7 s  |        1.1 s  |
>
> — [github.com/pydicom/pylibjpeg-rle/blob/7a85339c53663063d136bd1b3a1c2…](https://github.com/pydicom/pylibjpeg-rle/blob/7a85339c53663063d136bd1b3a1c207cfffe315f/README.md)

> | OBXXXX1A_rle_2frame.dcm     | 960,000 | 960,000 | 11.5 s  |        2.1 s  |
>
> — [github.com/pydicom/pylibjpeg-rle/blob/7a85339c53663063d136bd1b3a1c2…](https://github.com/pydicom/pylibjpeg-rle/blob/7a85339c53663063d136bd1b3a1c207cfffe315f/README.md)

> | MR_small_RLE.dcm            |   4,096 |   8,192 | 0.46 s  |        0.15 s |
>
> — [github.com/pydicom/pylibjpeg-rle/blob/7a85339c53663063d136bd1b3a1c2…](https://github.com/pydicom/pylibjpeg-rle/blob/7a85339c53663063d136bd1b3a1c207cfffe315f/README.md)

> | rtdose_rle_1frame.dcm       |     100 |     400 | 0.16 s  |        0.13 s |
>
> — [github.com/pydicom/pylibjpeg-rle/blob/7a85339c53663063d136bd1b3a1c2…](https://github.com/pydicom/pylibjpeg-rle/blob/7a85339c53663063d136bd1b3a1c207cfffe315f/README.md)

> Time per 1000 encodes, pydicom's default RLE encoder vs. pylibjpeg-rle and [python-gdcm](https://github.com/tfmoraes/python-gdcm):
>
> — [github.com/pydicom/pylibjpeg-rle/blob/7a85339c53663063d136bd1b3a1c2…](https://github.com/pydicom/pylibjpeg-rle/blob/7a85339c53663063d136bd1b3a1c207cfffe315f/README.md)

> | OBXXXX1A.dcm       | 480,000 | 480,000 | 30.6 s  |       1.4 s   | 1.5 s       |
>
> — [github.com/pydicom/pylibjpeg-rle/blob/7a85339c53663063d136bd1b3a1c2…](https://github.com/pydicom/pylibjpeg-rle/blob/7a85339c53663063d136bd1b3a1c207cfffe315f/README.md)

> | MR_small.dcm       |   4,096 |   8,192 |  3.0 s  |       0.11 s  | 0.29 s      |
>
> — [github.com/pydicom/pylibjpeg-rle/blob/7a85339c53663063d136bd1b3a1c2…](https://github.com/pydicom/pylibjpeg-rle/blob/7a85339c53663063d136bd1b3a1c207cfffe315f/README.md)

> | SC_rgb_32bit.dcm   |  10,000 | 120,000 |  7.1 s  |       0.32 s  | 0.43 s      |
>
> — [github.com/pydicom/pylibjpeg-rle/blob/7a85339c53663063d136bd1b3a1c2…](https://github.com/pydicom/pylibjpeg-rle/blob/7a85339c53663063d136bd1b3a1c207cfffe315f/README.md)

</details>
