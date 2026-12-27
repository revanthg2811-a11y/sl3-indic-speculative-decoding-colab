# Project Brief — SL3: Speculative Decoding that Works for Indian Languages

## 1. Project Purpose & Official Requirements

This repository is the workspace for the university ML capstone **SL3 – Speculative Decoding that Works for Indian Languages**. The goal is to evaluate and improve speculative decoding for multilingual generation involving Indian languages, measuring whether multi-head speculative decoding can be made effective across diverse scripts and tokenizers without sacrificing output quality.

## 2. Planned Comparison Systems

We will implement and compare four systems under controlled evaluation conditions:

1. **Autoregressive Baseline:** Standard single-model autoregressive decoding (reference latency, throughput, and output quality).
2. **Vanilla Speculative Decoding:** Standard draft-plus-target speculative decoding.
3. **English Medusa Baseline:** Medusa-style multi-head speculative decoding baseline oriented around English.
4. **Proposed Indic-Aware Medusa-Style System:** Medusa-style speculative decoding designed/adapted to handle Indian languages effectively alongside English.

## 3. Target Languages

- **English** (`en`)
- **Hindi** (`hi`)
- **Tamil** (`ta`)
- **Bengali** (`bn`)

## 4. Required Tasks & Metrics

- **Tasks:** Multilingual text generation and benchmark evaluation across English, Hindi, Tamil, and Bengali.
- **Core Metrics:**
  - Wall-clock throughput (tokens/second)
  - Speedup ratio relative to the autoregressive baseline
  - Mean acceptance length (average accepted tokens per decoding step)
  - Per-step / per-head acceptance rate
  - Generation quality / distribution fidelity / task accuracy across all four languages

## 5. Constraints & Environment Architecture

- **Zero-Budget Constraint:** All compute, storage, models, and tooling must operate at zero monetary cost (free-tier cloud GPU, open-weight models, free GitHub and Google Drive tiers).
- **Coding Environment:** Google Antigravity IDE on a Windows laptop (used strictly for code authoring, configuration, documentation, and lightweight CPU unit tests).
- **Main Execution Environment:** Google Colab (all substantial model downloads, 8B-scale model loading, head training, and GPU benchmarking).
- **Local Laptop Safety Boundary:** No 8B model downloads, no model training, and no GPU inference on the laptop.
- **Backup & Synchronisation Strategy:**
  - **GitHub:** Primary source-code version control and synchronisation between Antigravity IDE and Google Colab.
  - **Google Drive:** Persistent storage for checkpoints, large datasets/caches, and important experiment artifacts.

## 6. Decision Status

### Confirmed Decisions
- Project title and capstone scope: *SL3 – Speculative Decoding that Works for Indian Languages*.
- Four comparison systems: autoregressive baseline, vanilla speculative decoding, English Medusa baseline, and proposed Indic-aware Medusa-style system.
- Four target languages: English, Hindi, Tamil, and Bengali.
- Zero-budget constraint.
- Development/execution split: Antigravity IDE (coding) + Google Colab (GPU execution) + GitHub (source sync) + Google Drive (backups/artifacts).
- Clean, brand-new repository starting from scratch (no files copied from any prior repository).

### Provisional Decisions (To Be Finalized)
- Exact open-weight target model (e.g., 8B-class multilingual/Indic-capable model) and draft model choices compatible with free-tier Colab VRAM and quantization constraints.
- Exact Medusa head architecture (number of heads, hidden layer design, initialization) and training recipe.
- Exact training and evaluation datasets/benchmarks per language.
- Exact GitHub repository name, branch workflow, and Google Drive directory structure.
