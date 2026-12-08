# ML inference and tokenizers

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md)</sub>

**The default:** Hugging Face tokenizers 0.23 for tokenization; onnxruntime through ort or PyTorch through tch for inference; llama.cpp for quantized LLMs.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**mistral.rs (LLM inference engine)**](ericlbuehler-mistral-rs.md) | Rust LLM inference engine; beats llama.cpp on Arm CPUs and long-context decode, but trails it on x86 prefill and short-context Q8_0 decode. | A | 🟡 Holds up in part |
| [**kitoken (BPE, Unigram and WordPiece tokenizer)**](systemcluster-kitoken.md) | Tokenizer that loads SentencePiece, Hugging Face and tiktoken models; independently about 3x HF tokenizers 0.23, level with tiktoken, behind newer encoders. | B | 🟡 Holds up in part |
| [**tiktoken (OpenAI's BPE tokenizer, Rust core)**](openai-tiktoken.md) | OpenAI's BPE tokenizer; independently about 3.2x HF tokenizers 0.23 on one thread, the low end of its 3-6x claim, and well behind the tokenizers 1.0 release candidate. | B | 🟡 Holds up in part |
| [**tokenizers 1.0 release candidate (tk-encode pipeline)**](huggingface-tokenizers-v1.md) | Hugging Face's rewritten tokenizers 1.0 (release candidate) encodes 3x-30x faster than 0.23 on one thread with identical ids, partly by skipping offsets. | C | 🟡 Holds up in part |
| [**bpe and bpe-openai (GitHub's byte-pair encoder)**](github-rust-gems-bpe.md) | GitHub's BPE tokenizer for exact token counting; about 3x faster than tiktoken and 10x faster than HF tokenizers per its README, with the tiktoken gap mostly from the regex. | D | 🟡 Holds up in part |
