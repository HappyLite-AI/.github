<p align="center">
  <img src="https://huggingface.co/HappyLite1/HL-Nano-Lite/resolve/main/assets/happy_lite_logo.png" alt="Happy Lite Logo" width="110" />
</p>

<h1 align="center">HappyLite AI</h1>

<p align="center">
  <strong>Building Open, Reproducible Small Language Models &amp; High-Performance Inference Systems from Scratch.</strong>
</p>

<p align="center">
  <a href="https://huggingface.co/spaces/HappyLite1/HL-Nano-Lite-Demo">Live Demo Space</a> ·
  <a href="https://huggingface.co/HappyLite1">Hugging Face</a> ·
  <a href="https://www.kaggle.com/happylite">Kaggle</a> ·
  <a href="https://x.com/Happy__Lite">X (@Happy__Lite)</a>
</p>

---

**The HappyLite Campaign:** open-source models and inference infrastructure trained from scratch on permissive data — one honest, reproducible benchmark at a time. Every release ships with weights, raw evaluation JSONs, and runnable notebooks.

<p align="center">
  <img src="https://huggingface.co/HappyLite1/HL-Nano-Lite/resolve/main/assets/hl_nano_lite_cover.png" alt="HL-Nano Lite Banner" width="100%" />
</p>

## Flagship Release — `HL-Nano Lite` (`63.98M`, Apache-2.0)

Our first from-scratch **`HL-Nano`** compact model (**~35 MB Q4**, English & Python, no distillation, no weight cloning, offline-ready):

| Benchmark (0-shot `lm-eval`, FP32) | **HL-Nano Lite Base** (`3.3B` tok) | **HL-Nano Lite SFT** (`3.3B` tok) | Pythia-70M (`300B` tok) | SmolLM2-135M (`2T` tok) |
|---|---:|---:|---:|---:|
| **LAMBADA (OpenAI)** `acc` | **24.39%** | 22.71% | 18.5% | 43.0% |
| **PIQA** `acc` / `acc_norm` | 60.66% / 58.71% | **61.15% / 59.74%** | 59.5% / 59.1% | — / 68.1% |
| **ARC-Easy** `acc` / `acc_norm` | **49.54% / 43.77%** | 45.33% / 41.16% | — / 35.0% | — / 64.2% |
| **ARC-Challenge** `acc_norm` | 25.00% | **26.11%** | 22.1% | 29.7% |
| **WinoGrande** `acc` | 50.20% | **51.22%** | — | 52.7% |
| **SciQ** `acc` / `acc_norm` | **73.40% / 65.70%** | 72.00% / 64.60% | — | 84.0% / — |
| **OpenBookQA** `acc_norm` | **29.00%** | 28.80% | — | 33.2% |
| **7-task Mean** | **43.50%** | 43.11% | — | 53.56% |
| **HumanEval** (`164`, pass@1, greedy) | 0.61% (`1/164`) | **4.88%** (`8/164`) | — | — |
| **GSM8K** (`250`, 0-shot, greedy) | 0.80% (`2/250`) | **2.40%** (`6/250`) | — | — |

*`HL-Nano Lite` beats `Pythia-70M` (trained on **92×** more tokens) on LAMBADA, ARC-Easy, ARC-Challenge, and PIQA. On commodity CPU it generates at **~40 tok/s** with **~50 ms TTFT**. `SmolLM2-135M` (`2T` tokens, **610×** more data) remains ahead — honest scaling roadmap below.*

---

## `HL-Nano` 3-Tier Family

| Tier | Params | Q4 Size | Status |
|---|---:|---:|---|
| **[`HL-Nano Lite`](https://github.com/HappyLite-AI/HL-Nano-Lite)** | 63.98M | ~35 MB | **Released** ([HF SFT](https://huggingface.co/HappyLite1/HL-Nano-Lite) · [HF Base](https://huggingface.co/HappyLite1/HL-Nano-Lite-Base) · [Space](https://huggingface.co/spaces/HappyLite1/HL-Nano-Lite-Demo) · [Kaggle](https://www.kaggle.com/models/happylite/hl-nano-lite) · [Release v1.0.0](https://github.com/HappyLite-AI/HL-Nano-Lite/releases/tag/v1.0.0)) |
| **`HL-Nano Plus`** | 138.44M | ~76 MB | Training in progress |
| **`HL-Nano Max`** | 304.1M | ~167 MB | Planned |

---

## All Projects

| Project | What it does | Status |
|---|---|---|
| **[HL-Nano-Lite](https://github.com/HappyLite-AI/HL-Nano-Lite)** | 63.98M from-scratch decoder-only Transformer (`RoPE`, `GQA`, `QK-RMSNorm`, `SwiGLU`, tied embeddings) — code & math reasoning, Apache-2.0 | ✅ Released (`v1.0.0`) |
| **[HL-HexCore](https://github.com/HappyLite-AI/HL-HexCore)** | Paged, prefix-sharing, quantized (FP16/INT4/INT2) KV-cache & CUDA attention engine — **4–8× more sequences in the same VRAM, 1.78× faster decode** on Tesla T4 | ✅ v1.0 |
| **[HL-Code-Tokenizer-32K](https://github.com/HappyLite-AI/HL-Code-Tokenizer-32K)** | 32K byte-level BPE tokenizer solving the Embedding Parameter Trap for `<1B` models — saves 74–84% of embedding params vs frontier vocabs | ✅ Released |
| **[HL-Code-400M](https://huggingface.co/HappyLite1/HL-Code-400M)** | Compact code model trained on `HL-Code-Tokenizer-32K` | ✅ On Hugging Face |

## Engineering Principles

- **Reproducible or it didn't happen.** Weights, raw benchmark JSONs, and runnable Kaggle/PyTorch quickstarts ship with every release.
- **No shortcuts, honest limits.** From scratch on permissive data, zero distillation, no cherry-picking, failures reported openly.
- **Commodity hardware.** Designed to train on accessible accelerators and run fast on ordinary CPUs and T4 GPUs.
- **Apache-2.0 first.** Open to inspect, quantize, fine-tune, and build upon.

## Follow the campaign

Star the repos · Issues and PRs welcome · Kaggle: [happylite](https://www.kaggle.com/happylite) · Hugging Face: [HappyLite1](https://huggingface.co/HappyLite1) · X: [@Happy__Lite](https://x.com/Happy__Lite)

*Released by **Happy Lite** — competing with world giants, sekin-sekin (slowly, steadily).*
