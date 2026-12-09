# mel_spec (mel spectrogram and filterbank frontends)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [ML inference and tokenizers](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Pure-Rust mel spectrogram and Kaldi filterbank frontends for ASR; 2x faster than NeMo's TorchScript featurizer on libtorch on one M1 core, with matching output.

| | |
|---|---|
| **Beats** | NeMo's Parakeet featurizer traced to TorchScript and run on CPU through C++ libtorch; for its VAD, Silero VAD through ONNX Runtime |
| **Claimed result** | 11 s JFK sample, 128×1101 Parakeet features, one core: TorchScript CPU trace (C++/libtorch) 2.244 ms on Apple M1; mel-spec 0.4.0 2.341 ms (0.96×); mel-spec 0.5.0 (opt-level 'z') 1.130 ms on M1 (1.99× faster); 0.5.0 1.921 ms and 0.6.0 0.798 ms on Apple M4 (2.41× over 0.5.0). VAD on the 30-file TEN-VAD testset: mel-spec 0.6.0 RTFx 1,292.7 on M4 and 819.6 on M1 (macro F1 0.8566) vs Silero ONNX/C++ 110.3 to 110.6 (F1 0.9088 tuned, 0.8826 default). The VAD is 7.4x (M1) to 11.7x (M4) Silero's realtime factor (derived from page data). |
| **Workload** | Computing NeMo Parakeet log-mel features (128 mels, pre-emphasis 0.97, per-feature normalization) for an 11-second speech clip on one core; voice activity detection on a 30-file test set |
| **Metric** | time |
| **Hardware** | Apple M1 (libtorch comparison) and Apple M4, single core |
| **Toolchain** | opt-level 'z' for 0.5.0, opt-level 3 for 0.6.0; rustc version not stated |
| **Measured** | 2026-10 |
| **Last commit** | 2026-11-29 |
| **Platforms** | Any Rust target, including wasm; optional wgpu and CUDA backends |
| **Install** | cargo add mel_spec |
| **Links** | [repository](https://github.com/wavey-ai/mel-spec) · [documentation](https://docs.rs/mel_spec) · [benchmark](https://github.com/wavey-ai/mel-spec/blob/208728002821c18ccfb958849ce2fc41e5e16899/README.md) |

## Verdict

The only same-machine head-to-head shows version 0.5.0 computing Parakeet features for 11 s of audio in 1.130 ms against 2.244 ms for the libtorch TorchScript trace on one Apple M1 core, 1.99x faster (0.4.0 was slightly slower). The headline 0.798 ms is version 0.6.0 on an Apple M4 compared with 0.5.0 on the M4, not with libtorch. The 7x-12x VAD lead over Silero ONNX comes with lower accuracy (F1 0.8566 vs 0.8826 to 0.9088).

**Why tier C:** First-party with named Apple M1 and M4 cores, but the libtorch comparison harness (asr-torch's parakeet_featurizer_bench) is not in this repository and no rustc version is given.

## Use it when

- Feeding Whisper, Parakeet/NeMo or Kaldi-style models from Rust, browsers or embedded targets without a libtorch or Python dependency
- Streaming ASR frontends where per-chunk latency matters

## Skip it when

- You already run the model in PyTorch and the featurizer is a negligible share of inference time
- You need a VAD with Silero's precision: the model-free VAD scored lower F1 and higher false-positive rate

## How it is fast

Real-input FFTs, sparse contiguous mel filterbank bands projected eight frames at a time with SIMD, and pre-emphasis, windowing and normalization fused into one pass over reused scratch buffers, instead of a TorchScript graph of separate tensor ops.

## What it costs

- Model-free VAD trades accuracy for speed against Silero
- f32 output with up to about 1e-5 differences from f64 references on the GPU path

## Problems with the evidence

- The libtorch comparison is with version 0.5.0 on M1; 0.6.0 was only compared with 0.5.0 on an M4
- One 11-second clip; the libtorch harness lives in a separate project
- Output parity was measured for 0.4.0 (correlation 0.999719); later versions are not re-stated against TorchScript

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-08</summary>

> | Featurizer | Hardware | Time | Realtime factor | vs C++/libtorch |
>
> — [github.com/wavey-ai/mel-spec/blob/208728002821c18ccfb958849ce2fc41e…](https://github.com/wavey-ai/mel-spec/blob/208728002821c18ccfb958849ce2fc41e5e16899/README.md)

> | TorchScript CPU trace (`featurizer_cpu.pt`, C++/libtorch) | Apple M1 | 2.244 ms | 4,902× | 1.0× | | `mel-spec` `0.4.0` | Apple M1 | 2.341 ms | 4,700× | 0.96× | | `mel-spec` `0.5.0` (`opt-level = 'z'`) | Apple M1 | 1.130 ms | 9,700× | **1.99× faster** | | `mel-spec` `0.5.0` (`opt-level = 'z'`) | Apple M4 | 1.921 ms | 5,726× | — | | `mel-spec` `0.6.0` (`opt-level = 3`) | Apple M4 | **0.798 ms** | …
>
> — [github.com/wavey-ai/mel-spec/blob/208728002821c18ccfb958849ce2fc41e…](https://github.com/wavey-ai/mel-spec/blob/208728002821c18ccfb958849ce2fc41e5e16899/README.md)

> Direct head-to-head comparison from `parakeet_featurizer_bench` (`asr-torch`) on one Apple M1 core, alongside `0.5.0` and `0.6.0` release measurements:
>
> — [github.com/wavey-ai/mel-spec/blob/208728002821c18ccfb958849ce2fc41e…](https://github.com/wavey-ai/mel-spec/blob/208728002821c18ccfb958849ce2fc41e5e16899/README.md)

> On the 11 s JFK benchmark (`128×1101` features, pre-emphasis `0.97`, per-feature normalization)
>
> — [github.com/wavey-ai/mel-spec/blob/208728002821c18ccfb958849ce2fc41e…](https://github.com/wavey-ai/mel-spec/blob/208728002821c18ccfb958849ce2fc41e5e16899/README.md)

> | `mel-spec` (`0.6.0`, M4) | balanced default | 0.8751 | 0.8785 | 0.8566 | 0.3946 | **1,292.7** | | `mel-spec` (`0.5.0`, M1) | balanced default | 0.8751 | 0.8785 | 0.8566 | 0.3946 | 819.6 |
>
> — [github.com/wavey-ai/mel-spec/blob/208728002821c18ccfb958849ce2fc41e…](https://github.com/wavey-ai/mel-spec/blob/208728002821c18ccfb958849ce2fc41e5e16899/README.md)

> | Silero (ONNX/C++) | tuned threshold `0.13` | 0.8897 | 0.9388 | 0.9088 | 0.3602 | 110.3 | | Silero (ONNX/C++) | default threshold `0.50` | 0.9379 | 0.8630 | 0.8826 | 0.1778 | 110.6 |
>
> — [github.com/wavey-ai/mel-spec/blob/208728002821c18ccfb958849ce2fc41e…](https://github.com/wavey-ai/mel-spec/blob/208728002821c18ccfb958849ce2fc41e5e16899/README.md)

> Evaluated on the vendored 30-file TEN-VAD testset:
>
> — [github.com/wavey-ai/mel-spec/blob/208728002821c18ccfb958849ce2fc41e…](https://github.com/wavey-ai/mel-spec/blob/208728002821c18ccfb958849ce2fc41e5e16899/README.md)

> Full-tensor parity against the TorchScript trace (`0.4.0` baseline): MAE `0.001183`, RMSE `0.023699`, correlation `0.999719`.
>
> — [github.com/wavey-ai/mel-spec/blob/208728002821c18ccfb958849ce2fc41e…](https://github.com/wavey-ai/mel-spec/blob/208728002821c18ccfb958849ce2fc41e5e16899/README.md)

</details>
