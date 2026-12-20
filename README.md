# SupportTune AI

SupportTune AI is an open-source LLM fine-tuning project focused on building a specialized customer-support assistant.

The project explores supervised fine-tuning (SFT) and parameter-efficient fine-tuning (PEFT) using LoRA/QLoRA to adapt an open-source language model for customer-support conversations.

## Project Goals

- Fine-tune an open-source language model for customer support.
- Use LoRA/QLoRA to reduce training resource requirements.
- Build a reproducible dataset preparation and training pipeline.
- Compare base-model and fine-tuned-model performance.
- Evaluate response quality, intent prediction, and policy compliance.
- Expose model functionality through a FastAPI backend.
- Build a React-based interactive demonstration.

## Planned Technology Stack

- Python
- PyTorch
- Hugging Face Transformers
- PEFT
- TRL
- BitsAndBytes
- FastAPI
- React
- TypeScript
- Vite
- Tailwind CSS
- SQLite

## Base Model

Qwen/Qwen2.5-1.5B-Instruct

## Training Approach

Supervised Fine-Tuning (SFT) with parameter-efficient LoRA/QLoRA adapters.

Actual training configuration and results will be documented after execution.

## Evaluation

The project will compare the original base model against the fine-tuned model using a held-out evaluation dataset.

Metrics and results will be added only after actual evaluation.

## Project Status

🚧 Under active development.

- [x] Local Python environment created
- [x] Git repository initialized
- [x] GitHub remote configured
- [ ] Dataset preparation
- [ ] Model fine-tuning
- [ ] Evaluation
- [ ] FastAPI backend
- [ ] React frontend
- [ ] Testing and documentation

## License

License details will be added after verifying the licenses and redistribution conditions of the selected model and dataset.