<p align="center">
  <img src="https://huggingface.co/HappyLite1/HL-Nano-Lite/resolve/main/assets/happy_lite_logo.png" alt="Happy Lite Logo" width="108" />
</p>

<h1 align="center">HappyLite AI</h1>

<p align="center">
  <strong>Independent AI Lab building efficient Small Language Models, custom Tokenizers, and CUDA Inference Engines from scratch.</strong>
</p>

<p align="center">
  <a href="https://huggingface.co/HappyLite1">Hugging Face</a> ·
  <a href="https://huggingface.co/spaces/HappyLite1/HL-Nano-Lite-Demo">Live Demo</a> ·
  <a href="https://www.kaggle.com/happylite">Kaggle</a> ·
  <a href="https://x.com/Happy__Lite">X (@Happy__Lite)</a>
</p>

---

### Who we are

**Happy Lite** builds the full stack for fast, small, open-weight AI — **from scratch, on commodity hardware, under Apache-2.0**.

Instead of chasing closed 100B+ frontier hype, we focus on the layers that make intelligence **tiny, fast, affordable, and verifiable**: custom architectures, embedding-efficient tokenizers, quantized KV-cache kernels, and honest reproducible benchmarks.

### What we build

| Pillar | Flagship Project | Key Achievement | Status |
|---|---|---|---|
| **Models** | **[HL-Nano Lite](https://github.com/HappyLite-AI/HL-Nano-Lite)** (`63.98M`) | From-scratch code & math SLM (`~35 MB Q4`), **beats `Pythia-70M` (300B tok) on 4/4 `lm-eval` tasks with only 3.3B tok** · `~40 tok/s` CPU | ✅ Released (`v1.0.0`) |
| **Inference Engine** | **[HL-HexCore](https://github.com/HappyLite-AI/HL-HexCore)** | Paged, prefix-sharing, quantized (FP16/INT4/INT2) KV-cache & CUDA attention — **4–8× more sequences per VRAM, 1.78× faster decode on T4** | ✅ Released (`v1.0`) |
| **Tokenizers** | **[HL-Code-Tokenizer-32K](https://github.com/HappyLite-AI/HL-Code-Tokenizer-32K)** | 32K byte-level BPE solving the Embedding Parameter Trap for `<1B` models — saves **74–84%** embedding params vs frontier vocabs | ✅ Released |
| **Research Models** | **[HL-Code-400M](https://huggingface.co/HappyLite1/HL-Code-400M)** | Earlier compact code model trained on `HL-Code-Tokenizer-32K` | ✅ On Hugging Face |

### Roadmap — `HL-Nano` Family

- **`HL-Nano Lite`** (`63.98M`, `~35 MB Q4`) — ✅ **Released** ([Space](https://huggingface.co/spaces/HappyLite1/HL-Nano-Lite-Demo) · [HF SFT](https://huggingface.co/HappyLite1/HL-Nano-Lite) · [HF Base](https://huggingface.co/HappyLite1/HL-Nano-Lite-Base) · [Kaggle](https://www.kaggle.com/models/happylite/hl-nano-lite) · [Benchmarks](https://github.com/HappyLite-AI/HL-Nano-Lite#evaluation))
- **`HL-Nano Plus`** (`138.44M`, `~76 MB Q4`) — 🔨 **Training in progress**
- **`HL-Nano Max`** (`304.1M`, `~167 MB Q4`) — 📋 **Planned**

### Why Happy Lite

- **Reproducible or it didn't happen.** Every claim ships with weights, raw evaluation JSONs, and runnable notebooks.
- **Honest engineering.** No distillation disguised as "from scratch," no cherry-picked prompts, failures reported openly.
- **Commodity hardware.** If it can't train and run fast on accessible GPUs/CPUs, we redesign it until it does.
- **Open forever.** Permissive data filtering, open code, Apache-2.0 weights.

---

<p align="center">
  <em>Released by <strong>Happy Lite</strong> — competing with world giants, sekin-sekin (slowly, steadily).</em>
</p>
