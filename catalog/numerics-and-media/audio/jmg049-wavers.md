# WaveRs (WAV reader and writer)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Audio](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> A WAV reader and writer whose own benchmark reads 16-bit files about 60x faster than hound but writes them about 2.8x slower.

| | |
|---|---|
| **Beats** | hound, the most widely used Rust WAV reader/writer (read through WavReader::samples().collect()) |
| **Claimed result** | Time to process a 10-file PCM_16 dataset, mean: read i16 hound 7.4441 ms vs WaveRs 122.56 µs; write i16 hound 2.2506 ms vs WaveRs 6.2091 ms. WaveRs reading as f32 287.78 µs; writing i16 as f32 33.773 ms. About 61x faster to read and 2.8x slower to write (derived from page data) |
| **Workload** | Read, and write back, all ten 16-bit PCM WAV files (about 7 to 15 s each) of a small GenSpeech-derived dataset, with hound and with WaveRs, measured with Criterion. |
| **Metric** | time |
| **Hardware** | 13th Gen Intel Core i7-13700KF, 32 GB DDR4, 1 TB SSD |
| **Last commit** | 2026-01-10 |
| **Platforms** | Any Rust target; Python bindings as PyWaveRs |
| **Install** | cargo add wavers |
| **Links** | [repository](https://github.com/jmg049/wavers) · [documentation](https://docs.rs/wavers) · [benchmark](https://github.com/jmg049/wavers/blob/1244b391db0be978f618a3a72fce65e5c1f84235/README.md) |

## Verdict

The README's Criterion table shows WaveRs reading 16-bit WAV files about 61x faster than hound (122.56 us vs 7.4441 ms for the set), but the same table shows it writing them about 2.8x slower (6.2091 ms vs 2.2506 ms) (derived from page data); the author notes suspected anomalies, the run is undated, and the current bench code generates synthetic noise rather than reading the GenSpeech files the README describes.

**Why tier C:** First-party Criterion run; the CPU, RAM and storage are stated and the bench file is in the repository, but there is no date, rustc version or dataset to reproduce the published numbers with.

## Use it when

- Your workload is dominated by loading many WAV files into sample buffers, as in ML data pipelines
- You want automatic conversion between i16, i32, f32 and f64 samples on read

## Skip it when

- You mostly write WAV files: hound was about 2.8x faster at writing i16 in the same table
- You stream samples incrementally rather than loading whole files

## How it is fast

Reading pulls the whole data chunk into a byte buffer with one read_exact and reinterprets it as the sample type with bytemuck's cast_slice when no conversion is needed, where the benchmarked hound path decodes and collects samples one at a time through an iterator; type conversion runs over the whole buffer.

## What it costs

- Loads whole files into memory
- Writing, especially with on-the-fly conversion (33.773 ms for i16 as f32), was slower than hound

## Problems with the evidence

- First-party benchmark on ten files; the author notes 'some suspected anomalies in the benchmarks which warrant further investigation'
- Undated, with no rustc version; the published numbers predate the current benches/benches.rs, which generates synthetic noise instead of reading the GenSpeech files
- hound is read through its per-sample iterator collected into a Vec, which is the convenient path but not hound's only one

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-08</summary>

> The benchmarks below were recorded using ``Criterion`` and each benchmark was run on a small dataset of wav files taken from the GenSpeech data set. The durations vary between approx. 7s and 15s and each file is encoded as PCM_16. The results below are the time taken to load all the wav files in the data set. So the time per file is the total time divided by the number of files in the data set. Th…
>
> — [github.com/jmg049/wavers/blob/1244b391db0be978f618a3a72fce65e5c1f84…](https://github.com/jmg049/wavers/blob/1244b391db0be978f618a3a72fce65e5c1f84235/README.md)

> - CPU: 13th Gen Intel® Core™ i7-13700KF - RAM: 32Gb DDR4 - Storage: 1Tb SSD
>
> — [github.com/jmg049/wavers/blob/1244b391db0be978f618a3a72fce65e5c1f84…](https://github.com/jmg049/wavers/blob/1244b391db0be978f618a3a72fce65e5c1f84235/README.md)

> | Hound vs Wavers - native i16 | Hound Read i16   | 7.4417 ms  | 7.4441 ms   | 7.4466 ms  | | Hound vs Wavers - native i16 | Wavers Read i16   | 122.42 µs  | 122.56 µs   | 122.72 µs  | | Hound vs Wavers - native i16 | Hound Write i16  | 2.1900 ms  | 2.2506 ms   | 2.3201ms   | | Hound vs Wavers - native i16 | Wavers Write i16 | 5.9484 ms  | 6.2091 ms   | 6.5018 ms  |
>
> — [github.com/jmg049/wavers/blob/1244b391db0be978f618a3a72fce65e5c1f84…](https://github.com/jmg049/wavers/blob/1244b391db0be978f618a3a72fce65e5c1f84235/README.md)

> | Reading     | Native i16 As f32          | 287.63 µs  | 287.78 µs   | 287.97 µs  |
>
> — [github.com/jmg049/wavers/blob/1244b391db0be978f618a3a72fce65e5c1f84…](https://github.com/jmg049/wavers/blob/1244b391db0be978f618a3a72fce65e5c1f84235/README.md)

> | Writing     | Slice - Native i16 As f32 | 30.271 ms  | 33.773 ms   | 37.509 ms  |
>
> — [github.com/jmg049/wavers/blob/1244b391db0be978f618a3a72fce65e5c1f84…](https://github.com/jmg049/wavers/blob/1244b391db0be978f618a3a72fce65e5c1f84235/README.md)

> hound::WavReader::open(black_box(&tmp_file_name)).unwrap();
>
> — [github.com/jmg049/wavers/blob/1244b391db0be978f618a3a72fce65e5c1f84…](https://github.com/jmg049/wavers/blob/1244b391db0be978f618a3a72fce65e5c1f84235/benches/benches.rs)

> noise(*duration, sample_rate, N_CHANNELS)
>
> — [github.com/jmg049/wavers/blob/1244b391db0be978f618a3a72fce65e5c1f84…](https://github.com/jmg049/wavers/blob/1244b391db0be978f618a3a72fce65e5c1f84235/benches/benches.rs)

> self.reader.read_exact(&mut samples)?;
>
> — [github.com/jmg049/wavers/blob/1244b391db0be978f618a3a72fce65e5c1f84…](https://github.com/jmg049/wavers/blob/1244b391db0be978f618a3a72fce65e5c1f84235/src/core.rs)

> return Ok(Samples::from(cast_slice::<u8, T>(&samples)));
>
> — [github.com/jmg049/wavers/blob/1244b391db0be978f618a3a72fce65e5c1f84…](https://github.com/jmg049/wavers/blob/1244b391db0be978f618a3a72fce65e5c1f84235/src/core.rs)

</details>
