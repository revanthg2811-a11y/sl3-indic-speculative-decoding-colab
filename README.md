# SL3 – Speculative Decoding that Works for Indian Languages

University ML Capstone Project investigating speculative decoding methods across English and Indian languages (**Hindi**, **Tamil**, and **Bengali**).

## Architecture & Workflow

- **Coding & Editing:** Google Antigravity IDE (Windows laptop) — source code, configs, unit tests, and documentation only.
- **Cloud GPU Execution:** Google Colab — all substantial model downloads, training, and GPU benchmarking.
- **Version Control:** GitHub (source-code synchronisation).
- **Backups & Artifacts:** Google Drive (model checkpoints, large outputs, and experiment backups).

> **Important:** Do not download large models (such as 8B target models), run training, or run GPU inference on the local laptop.

## Planned Comparison Systems

1. **Autoregressive Baseline** — Standard token-by-token decoding.
2. **Vanilla Speculative Decoding** — Target model paired with a smaller draft model.
3. **English Medusa Baseline** — Multi-head speculative decoding trained/configured on English.
4. **Proposed Indic-Aware Medusa-Style System** — Medusa-style speculative decoding adapted for Indian languages (Hindi, Tamil, Bengali) alongside English.

## Directory Structure

```text
.
├── archive/            # Deprecated scripts, notes, or superseded artifacts
├── checkpoints/        # Local staging for checkpoints (ignored by Git)
├── configs/            # YAML/JSON experiment, model, and decoding configs
├── docs/               # Additional design notes, architecture docs, and reports
├── logs/               # Training and evaluation logs (ignored by Git)
├── notebooks/          # Google Colab notebooks for setup, training, and eval
├── results/            # Experiment outputs and metric summaries
├── scripts/            # Helper scripts (Colab/Drive sync, data prep, CLI utilities)
├── src/                # Core Python package
│   ├── decoding/       # Speculative & autoregressive decoding algorithms
│   ├── evaluation/     # Throughput, acceptance rate, and quality metrics
│   ├── models/         # Target, draft, and Medusa head wrappers
│   └── training/       # Head training loops and loss functions
├── tests/              # Lightweight CPU unit tests
├── .gitignore          # Excludes caches, secrets, weights, checkpoints, and logs
├── NEXT_SESSION.md     # Immediate next steps for the upcoming session
├── PROGRESS_LOG.md     # Chronological log of project milestones and experiments
├── PROJECT_BRIEF.md    # Requirements, scope, constraints, and decision status
└── README.md           # Project overview and directory guide
```
