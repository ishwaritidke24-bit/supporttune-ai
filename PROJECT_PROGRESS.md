# SupportTune AI — Project Progress

## Project Objective

Build **SupportTune AI**, an end-to-end open-source LLM fine-tuning and evaluation project that customizes `Qwen/Qwen2.5-1.5B-Instruct` using QLoRA (4-bit quantization + LoRA adapters) on customer-support data, proves measurable improvement over the base model on a held-out test set, and serves the model through a FastAPI backend and React + TypeScript dashboard at ₹0 cost.

## Planned Technology Stack

- **Base Model:** `Qwen/Qwen2.5-1.5B-Instruct` (Apache 2.0)
- **Dataset:** `bitext/Bitext-customer-support-llm-chatbot-training-dataset` (CDLA-Sharing-1.0) + original fictional company-policy dataset
- **Fine-Tuning:** Hugging Face `transformers`, `peft`, `trl` (`SFTTrainer`), `bitsandbytes`, `accelerate`, PyTorch
- **Training Compute:** Google Colab / Kaggle free GPU tier (T4 / P100)
- **Local Development & Inference:** Python 3.12 (`.venv`), CPU-compatible workflow
- **Backend:** FastAPI, Pydantic, Uvicorn, SQLite
- **Frontend:** React, TypeScript, Vite, Tailwind CSS, Recharts
- **Testing:** `pytest`

## Current State

- **Current Phase:** Phase 2 — Project Structure & Environment Setup
- **Last Verified Milestone:** Project directory structure created and verified (`src/supporttune/` package layout added; existing directories preserved)
- **Next Action:** Inspect the existing project directories and configure Python dependencies

## Important Blockers & Decisions

- **No local NVIDIA GPU:** Local Windows machine runs CPU-only; QLoRA training and full GPU evaluation will be executed on free Google Colab or Kaggle GPUs.
- **₹0 Budget Constraint:** No paid APIs, cloud credits, or paid hosting will be used.
- **License Separation:** Base model weights are Apache 2.0 while the Bitext dataset is CDLA-Sharing-1.0; documentation and `LICENSE` must reflect both accurately.
- **Accuracy Rule:** Tasks are marked complete only after actual execution and verification. No training, adapter saving, or evaluation is claimed until run and verified.

---

## Project Checklist

- [x] Local project folder created
- [x] Python virtual environment created
- [x] Git initialized
- [x] `.gitignore` created
- [x] GitHub remote configured
- [x] Initial README committed and pushed
- [x] Project folder structure
- [ ] Python dependencies and configuration
- [ ] Dataset download and inspection
- [ ] Dataset cleaning, deduplication and splitting
- [ ] Training notebook setup
- [ ] Base model loading and baseline evaluation
- [ ] LoRA/QLoRA fine-tuning
- [ ] Adapter saving and verification
- [ ] Fine-tuned model evaluation
- [ ] Base vs fine-tuned comparison report
- [ ] FastAPI backend
- [ ] React + TypeScript frontend
- [ ] Backend/frontend integration
- [ ] Automated tests
- [ ] Documentation and GitHub release
