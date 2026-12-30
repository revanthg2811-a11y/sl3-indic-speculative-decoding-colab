# Progress Log

## 2026-12-28 — Project Initialisation

- Initialised a brand-new, clean project workspace for **SL3 – Speculative Decoding that Works for Indian Languages**.
- Created the core directory layout (`configs/`, `docs/`, `notebooks/`, `src/`, `tests/`, `scripts/`, `results/`, `logs/`, `checkpoints/`, `archive/`).
- Added initial project documentation (`README.md`, `PROJECT_BRIEF.md`, `PROGRESS_LOG.md`, `NEXT_SESSION.md`) and `.gitignore`.
- **Experiments status:** No experiments have been run or completed in this repository yet. No models have been downloaded, and no training or benchmarking has been executed.


## 2026-12-30 — Vanilla Speculative Decoding Engineering Experiments

The following preliminary engineering experiments were completed
using a Tesla T4 Colab runtime:

- Target model: meta-llama/Llama-3.1-8B-Instruct (4-bit NF4).
- Draft model: meta-llama/Llama-3.2-1B-Instruct (FP16).
- Transformers version: 5.24.1.
- Target-only and assisted generation comparisons were conducted.
- Fixed draft lengths K = 1, 2, 3, and 5 were tested.
- Randomized repeatability testing was conducted with five measured
  runs per configuration.
- Actual Transformers assisted-generation acceptance was instrumented
  and measured for K = 1, 2, 3, and 5.
- Eight experiment reports were saved and independently validated
  as readable JSON files in Google Drive.

### Preliminary observations

- The randomized repeatability experiment showed target-only decoding
  was faster than assisted decoding for the tested single English prompt.
- The actual acceptance instrumentation measured acceptance rates
  between approximately 57% and 60% across the tested K values.
- K = 3 had the lowest median runtime in the instrumented experiment,
  but this is not sufficient evidence to establish an optimal K.

### Limitations

These experiments used one English prompt and 24 generated tokens.
They are preliminary engineering diagnostics, not research-grade
benchmark results.

They do not establish performance across Hindi, Tamil, or Bengali.
They do not establish a general speculative-decoding speedup.
Output equality is not a substitute for generation-quality evaluation.

The reports are currently preserved in Google Drive. The clean
GitHub repository does not yet contain the complete reproducible
implementation code for these experiments.

## 2026-12-30 — Runtime Recovery

- Reconnected a Tesla T4 Colab GPU runtime.
- Remounted Google Drive and verified the project backup folders.
- Verified all eight previous experiment reports are present and valid.
- Re-cloned the clean GitHub repository at commit 7eec75b.
- Verified the repository working tree is clean.
- Confirmed the Hugging Face secret is available in Colab.
- Model variables must be restored because the previous runtime
  session was terminated.
