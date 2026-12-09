# ML inference and tokenizers

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md)</sub>

**The default:** Hugging Face tokenizers 0.23 for tokenization; onnxruntime through ort or PyTorch through tch for inference; llama.cpp for quantized LLMs.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**model2vec-rs**](minishlab-model2vec-rs.md) | Rust implementation of Model2Vec static-embedding inference that encodes text 25x (one thread) to 37x (all cores) faster than the Python model2vec package. | A | ✅ Holds up |
| [**cross-encode-rs (cross-encoder reranking)**](astrabert-cross-encode-rs.md) | Rust cross-encoder reranking on ort; 1.1x faster than Python fastembed and sentence-transformers at the median on a small model, 1.4x on a larger one. | C | ✅ Holds up |
| [**riptoken (tiktoken-compatible BPE encoder)**](daechoi-riptoken.md) | tiktoken port with a precompiled DFA pre-tokenizer; its own runs show 2.4-6.5x tiktoken on one thread and up to 7x in batches. | C | ✅ Holds up |
| [**mistral.rs (LLM inference engine)**](ericlbuehler-mistral-rs.md) | Rust LLM inference engine; beats llama.cpp on Arm CPUs and long-context decode, but trails it on x86 prefill and short-context Q8_0 decode. | A | 🟡 Holds up in part |
| [**fastokens (Crusoe and NVIDIA Dynamo's BPE tokenizer)**](crusoecloud-fastokens.md) | BPE tokenizer for LLM serving; independently about 6x HF tokenizers 0.23 per call, not the 9-10x it claims, and it parallelizes one prompt across cores. | B | 🟡 Holds up in part |
| [**gigatoken (bulk tokenizer for training data)**](marcelroed-gigatoken.md) | Bulk tokenizer for LLM training corpora; independently 15.6x HF tokenizers 0.23 per thread and 23x across 8 instances, not the ~1000x it claims. | B | 🟡 Holds up in part |
| [**kitoken (BPE, Unigram and WordPiece tokenizer)**](systemcluster-kitoken.md) | Tokenizer that loads SentencePiece, Hugging Face and tiktoken models; independently about 3x HF tokenizers 0.23, level with tiktoken, behind newer encoders. | B | 🟡 Holds up in part |
| [**Text Embeddings Inference (TEI)**](huggingface-text-embeddings-inference.md) | Hugging Face's Rust embedding server; independently measured 3.2x faster than sentence-transformers on a GPU in 2024, but 4.3x slower on CPU. | B | 🟡 Holds up in part |
| [**tiktoken (OpenAI's BPE tokenizer, Rust core)**](openai-tiktoken.md) | OpenAI's BPE tokenizer; independently about 3.2x HF tokenizers 0.23 on one thread, the low end of its 3-6x claim, and well behind the tokenizers 1.0 release candidate. | B | 🟡 Holds up in part |
| [**tokie (BPE, WordPiece, SentencePiece and Unigram tokenizer)**](feyninc-tokie.md) | Tokenizer for Hugging Face tokenizer.json models claiming up to 190x; independently 2.5-3x HF tokenizers 0.23 on fresh text, with a fast decoder. | B | 🟡 Holds up in part |
| [**wordchipper (byte-level BPE tokenizer for OpenAI-style vocabularies)**](zspacelabs-wordchipper.md) | BPE tokenizer for OpenAI-style vocabularies; independently about 6x HF tokenizers 0.23 per thread, with ids that differed on 4 of 16 cells. | B | 🟡 Holds up in part |
| [**mel_spec (mel spectrogram and filterbank frontends)**](wavey-ai-mel-spec.md) | Pure-Rust mel spectrogram and Kaldi filterbank frontends for ASR; 2x faster than NeMo's TorchScript featurizer on libtorch on one M1 core, with matching output. | C | 🟡 Holds up in part |
| [**safetensors (tensor file format and loader)**](huggingface-safetensors.md) | Pickle-free tensor format with a Rust loader that memory-maps weights; loaded GPT-2 76.6x faster than torch.load on CPU and 2.1x on GPU in 2022. | C | 🟡 Holds up in part |
| [**splintr (BPE, SentencePiece, Unigram and WordPiece tokenizer)**](ml-rust-splintr.md) | Multi-backend tokenizer claiming 35x HF tokenizers on single texts, measured on heavily repeated text that its chunk cache absorbs; no independent check. | C | 🟡 Holds up in part |
| [**tiktoken (goliajp's pure-Rust BPE tokenizer crate)**](goliajp-rust-tiktoken.md) | Pure-Rust tiktoken-compatible encoder claiming 22-76x tiktoken-rs on repeated text; versus HF tokenizers 0.23 it claims at least 3.8x. | C | 🟡 Holds up in part |
| [**tokenizers 1.0 release candidate (tk-encode pipeline)**](huggingface-tokenizers-v1.md) | Hugging Face's rewritten tokenizers 1.0 (release candidate) encodes 3x-30x faster than 0.23 on one thread with identical ids, partly by skipping offsets. | C | 🟡 Holds up in part |
| [**bpe and bpe-openai (GitHub's byte-pair encoder)**](github-rust-gems-bpe.md) | GitHub's BPE tokenizer for exact token counting; about 3x faster than tiktoken and 10x faster than HF tokenizers per its README, with the tiktoken gap mostly from the regex. | D | 🟡 Holds up in part |
| [**Candle (CPU embedding inference)**](huggingface-candle.md) | Hugging Face's pure-Rust ML framework; an independent CPU benchmark found it 6x-7x slower than ONNX Runtime (ort) on a small embedding model. | A | ❌ Doesn't hold up |
| [**Text Generation Inference (TGI v3)**](huggingface-text-generation-inference.md) | Hugging Face's LLM server with a Rust router; its 13x-faster-than-vLLM claim rests on one prefix-cached 70B case, and it is now in maintenance mode. | C | ❌ Doesn't hold up |
