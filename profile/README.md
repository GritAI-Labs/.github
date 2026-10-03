# GritAI Labs

### Production-shaped AI engineering — systems that ship, not demos.

Multi-agent orchestration · retrieval · fine-tuning · local/edge AI · multimodal. Every project below is a
clean, runnable repo with an **architecture diagram**, a **runnable example**, and an **honest write-up of the
engineering decisions** — including what broke and how it was fixed. The emphasis is on *systems*, not just
a model in the middle.

## Flagship projects

| Project | Skill | What it shows |
|---|---|---|
| 🔎 **[rag-with-citations](https://github.com/GritAI-Labs/rag-with-citations)** | Retrieval | Hybrid BM25 + vector RAG, RRF fusion, answers **grounded with citations** |
| 💻 **[portable-ai-lab](https://github.com/GritAI-Labs/portable-ai-lab)** | Local / edge AI | **Hardware-adaptive, offline-first** assistant — probe host → pick tier → right-sized model |
| 🔁 **[self-learning-loop](https://github.com/GritAI-Labs/self-learning-loop)** | Agents / evals | Adversarial **create → critique → gate → learn** with an independent, calibrated critic |
| 🎛️ **[lora-lane-stack](https://github.com/GritAI-Labs/lora-lane-stack)** | Fine-tuning | Composable LoRA lanes (identity/style/wardrobe) — **N+M+K trainings, not N×M×K** |
| 🎬 **[multimodal-pipeline](https://github.com/GritAI-Labs/multimodal-pipeline)** | Multimodal | Staged script→image→motion→lip-sync→voice pipeline with a cinematography **shot grammar** |

## What's in every repo
- **Real, not tutorial** — extracted from a system that actually ran; decisions and tradeoffs documented.
- **Runnable + dependency-light** — mostly Python stdlib against a local or OpenAI-compatible endpoint.
- **Honest engineering** — the failures and fixes are in the write-ups on purpose. That's the signal.

## Stack
`Python` · local LLMs (Ollama / OpenAI-compatible) · vector + graph retrieval · LoRA fine-tuning · ComfyUI

_MIT licensed._
