# sound_rs (Rust audio decode, playback and metadata for Python)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Audio](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust (PyO3, symphonia decoders, cpal output, rayon)` · `MIT` · 🟢 active

> A Rust audio I/O package for Python with near-instant import and streaming playback; once import time is excluded, decode speed is mixed against libsndfile and miniaudio.

| | |
|---|---|
| **Beats** | soundfile 0.14 (libsndfile), sounddevice (PortAudio), miniaudio, librosa and pydub |
| **Claimed result** | Historical: import 1.1 ms vs 31.8 ms (29×), metadata 1.2 ms vs 31.7 ms (26×), decode WAV 130 vs 157 ms (1.2×), FLAC 265 vs 455 ms (1.7×), MP3 241 vs 268 ms (1.1×), first sound 11 vs 302 ms (27×). 2026-11-12: WAV 120 vs 113 ms miniaudio, MP3 311 vs 266 ms soundfile, FLAC 260 vs 278 ms pydub |
| **Workload** | Import, read metadata, decode and start playback of generated 3 s and 10 min stereo 44.1 kHz files, one child process per measurement |
| **Metric** | median wall time per process (including imports), peak RSS |
| **Hardware** | Apple M5 Pro, 24 GB |
| **OS** | macOS 26.6.2 |
| **Toolchain** | Python 3.14.7; release build (lto = "fat", opt-level = 3); soundfile 0.14 (libsndfile 1.2.2), miniaudio 1.73, librosa 0.11, pydub 0.25.1 |
| **Measured** | 2026-11-12 |
| **Last commit** | 2026-11-22 |
| **Platforms** | CPython wheels |
| **Install** | pip install sound_rs |
| **Links** | [repository](https://github.com/Neksand/sound_rs) · [documentation](https://pypi.org/project/sound_rs/) · [benchmark](https://github.com/Neksand/sound_rs/blob/f58eb1f671d547cacbd35504d54acffc1f229932/bench/REPORT-2026-11-12.md) |

## Verdict

Several headline ratios are import time. bench/run.py starts the clock before the import in each fresh child process. Metadata '1.2 ms vs 31.7 ms (26×)' therefore mostly compares import cost: soundfile's cold import alone is 31.8 ms in the same table. Decode times include the import on both sides, so decode WAV 130 vs 157 ms is about even once soundfile's ~30 ms import is subtracted. The 27× time-to-first-sound compares streaming playback with soundfile reading the whole 10-minute file before sd.play. The newer 2026-11-12 report shows sound_rs slower than miniaudio on WAV (120 vs 113 ms) and slower than soundfile on MP3 (311 vs 266 ms), with FLAC (260 vs 458 ms soundfile) and AAC as clear wins. The batch row (177 vs 299 ms) runs load_many across rayon threads against a sequential soundfile loop. Cold import (0.99 ms vs 28.3 ms) is a real advantage for short-lived processes.

**Why tier A:** Public harness with committed raw JSON, stated hardware (Apple M5 Pro, 24 GB), OS, Python 3.14.7, competitor versions, release flags and repetition counts; first-party.

## Use it when

- Short-lived scripts or CLIs where a 30 ms soundfile/NumPy import dominates
- You need AAC/M4A decode without ffmpeg
- You want playback to start immediately on long files

## Skip it when

- You decode MP3 or WAV in a long-running process (soundfile or miniaudio are as fast or faster)

## How it is fast

A small native module with no NumPy import on the hot path, header-only metadata probing and streaming playback that starts before the file is fully decoded.

## What it costs

- Fewer formats than ffmpeg-backed pydub

## Problems with the evidence

- Timings include imports in a fresh process
- Batch decode is multi-threaded vs a sequential soundfile loop
- First-sound comparison is streaming vs full read
- README scoreboard is historical (0.3.0)

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> | import | 1.1 ms | 31.8 ms (soundfile) | 29× | | metadata (60 s file) | 1.2 ms | 31.7 ms (soundfile) | 26× | | decode WAV | 130 ms | 157 ms | 1.2× | | decode FLAC | 265 ms | 455 ms | 1.7× | | decode MP3 | 241 ms | 268 ms | 1.1× |
>
> — [github.com/Neksand/sound_rs/blob/f58eb1f671d547cacbd35504d54acffc1f…](https://github.com/Neksand/sound_rs/blob/f58eb1f671d547cacbd35504d54acffc1f229932/README.md)

> | time to first sound (10 min) | 11 ms | 302 ms | 27× |
>
> — [github.com/Neksand/sound_rs/blob/f58eb1f671d547cacbd35504d54acffc1f…](https://github.com/Neksand/sound_rs/blob/f58eb1f671d547cacbd35504d54acffc1f229932/README.md)

> | decode 10 min WAV | 120 ms | **113 ms** (miniaudio) | soundfile 148 ms, pydub 116 ms | | decode 10 min FLAC | **260 ms** | 278 ms (pydub) | soundfile 458 ms, librosa 608 ms |
>
> — [github.com/Neksand/sound_rs/blob/f58eb1f671d547cacbd35504d54acffc1f…](https://github.com/Neksand/sound_rs/blob/f58eb1f671d547cacbd35504d54acffc1f229932/bench/REPORT-2026-11-12.md)

> | decode 10 min MP3 | 311 ms | **266 ms** (soundfile) | miniaudio 296 ms, pydub 598 ms |
>
> — [github.com/Neksand/sound_rs/blob/f58eb1f671d547cacbd35504d54acffc1f…](https://github.com/Neksand/sound_rs/blob/f58eb1f671d547cacbd35504d54acffc1f229932/bench/REPORT-2026-11-12.md)

> | import, cold | **0.99 ms** | 28.3 ms (soundfile) | sounddevice 57.2 ms, miniaudio 36.8 ms |
>
> — [github.com/Neksand/sound_rs/blob/f58eb1f671d547cacbd35504d54acffc1f…](https://github.com/Neksand/sound_rs/blob/f58eb1f671d547cacbd35504d54acffc1f229932/bench/REPORT-2026-11-12.md)

> Hardware: Apple M5 Pro, 24 GB, macOS 26.6.2.
>
> — [github.com/Neksand/sound_rs/blob/f58eb1f671d547cacbd35504d54acffc1f…](https://github.com/Neksand/sound_rs/blob/f58eb1f671d547cacbd35504d54acffc1f229932/bench/REPORT-2026-11-12.md)

> arm, Darwin 25.6.0, Python 3.14.7, reps=10, 2026-11-12T17:49:10
>
> — [github.com/Neksand/sound_rs/blob/f58eb1f671d547cacbd35504d54acffc1f…](https://github.com/Neksand/sound_rs/blob/f58eb1f671d547cacbd35504d54acffc1f229932/bench/REPORT-2026-11-12.md)

>                     .par_iter()                     .map(|p| audio::decode_with_options(p, options))
>
> — [github.com/Neksand/sound_rs/blob/f58eb1f671d547cacbd35504d54acffc1f…](https://github.com/Neksand/sound_rs/blob/f58eb1f671d547cacbd35504d54acffc1f229932/src/lib.rs)

>     start_wall = time.perf_counter()     start_cpu = os.times()     result = {}      if kind == "import":         __import__(target)     elif kind == "metadata":         import sound_rs
>
> — [github.com/Neksand/sound_rs/blob/f58eb1f671d547cacbd35504d54acffc1f…](https://github.com/Neksand/sound_rs/blob/f58eb1f671d547cacbd35504d54acffc1f229932/bench/run.py)

>         data, rate = soundfile.read(target, dtype="float32")         sd.play(data, rate)
>
> — [github.com/Neksand/sound_rs/blob/f58eb1f671d547cacbd35504d54acffc1f…](https://github.com/Neksand/sound_rs/blob/f58eb1f671d547cacbd35504d54acffc1f229932/bench/run.py)

> **Historical 0.3.0 measurements:** Apple M5 Pro, macOS 26.6.2, Python 3.14.7, release build (`lto = "fat"`, `opt-level = 3`).
>
> — [github.com/Neksand/sound_rs/blob/f58eb1f671d547cacbd35504d54acffc1f…](https://github.com/Neksand/sound_rs/blob/f58eb1f671d547cacbd35504d54acffc1f229932/README.md)

</details>
