# Converted model weights, part 2 of 2

w08.bin to w14.bin: weights of Qwen3.5-2B rearranged into raw GPU texture data, for loading at runtime. All 15 blocks from both parts are needed.

- Source model: [Qwen/Qwen3.5-2B](https://huggingface.co/Qwen/Qwen3.5-2B), Copyright 2026 Alibaba Cloud, Apache License 2.0 (see `LICENSE`).
- 4-bit quantisation: [unsloth/Qwen3.5-2B-GGUF](https://huggingface.co/unsloth/Qwen3.5-2B-GGUF), file `Qwen3.5-2B-Q4_K_S.gguf`, Apache License 2.0.
- **Modified:** the text part only, rearranged into texture layout for [ShaderGPT](https://github.com/lox9973/ShaderGPT) shaders and cut into blocks. Checksums are in `SHA256SUMS`.

This is an unofficial conversion. It is not affiliated with or endorsed by Alibaba Cloud or Unsloth.
