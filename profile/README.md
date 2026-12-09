# HappyLite AI

**Building Frontier Small Language Models (SLMs) and High-Performance Inference Systems from Scratch.**

---

**The HappyLite Campaign: open-source infrastructure that competes with the giants — one honest, reproducible benchmark at a time. Slowly. Publicly. Relentlessly.**

We build the unglamorous layers that make LLMs fast and cheap: memory, tokenizers, kernels. Every claim ships with a notebook that lets you break it.

## Projects

| Project | What it does | Status |
|---|---|---|
| **[HL-HexCore](https://github.com/HappyLite-AI/HL-HexCore)** | Paged, prefix-sharing, quantized (FP16/INT4/INT2) KV-cache & CUDA attention engine — **4–8× more sequences in the same VRAM, 1.78× faster decode** (public T4 runs) | ✅ v1.0, FlashInfer-Bench submitted |
| **[HL-Code-Tokenizer-32K](https://github.com/HappyLite-AI/HL-Code-Tokenizer-32K)** | 32K byte-level BPE tokenizer that solves the **Embedding Parameter Trap** for <1B models — saves 74–84% of embedding parameters vs frontier vocabularies | ✅ released |
| **HL-Code-400M** | Compact code model trained on HL-Code-Tokenizer-32K | 🔨 in the works |

## Why we're different

- **Reproducible or it didn't happen.** Free Colab/Kaggle notebooks for every headline number. Raw logs in the repos.
- **Honest status pages.** What works, what doesn't, what's roadmap — written down.
- **Commodity hardware.** If it only works on H100s, it doesn't work. Tesla T4 is our honesty test.
- **Verification-first.** Fuzzers + formal property suites ship with the code.

## Numbers to remember

- HL-HexCore: INT4 KV decode **1,237 µs vs FP16 2,196 µs** on T4 (batch 32, seq 512) — and 1,024 vs 4,096 bytes/token.
- HL-Code-Tokenizer-32K: **~33.6M embedding params at d=1024** vs 131M (Llama-3 vocab) — while staying competitive on code/math compression.

## Follow the campaign

⭐ Star the repos · Issues and PRs welcome · Kaggle: [happylite](https://www.kaggle.com/happylite) · Hugging Face: [HappyLite1](https://huggingface.co/HappyLite1) · X: [@Happy__Lite](https://x.com/Happy__Lite)

*Competing with world giants — sekin-sekin (slowly, steadily).*
