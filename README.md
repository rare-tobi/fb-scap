# Synthetic Comment Analysis Pilot

A portfolio project that applies reproducible heuristics to synthetic
Facebook-style comments. The pipeline flags content for human review using
exact duplicates, near duplicates, cross-source repetition, and short-term
posting bursts.

> **Important:** All data is synthetic. A signal is not evidence of
> coordination, disinformation, or harmful intent.

## Features

- Text normalization and exact-duplicate detection
- Character n-gram TF-IDF similarity
- Cross-source duplicate signals
- Source-aware time-window analysis
- Prioritized review queue
- Evaluation against synthetic labels
- Markdown report generation

## Installation

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

## Usage

1. Open the project FB-SCAP.ipynb in Jupyter.
2. Run all cells from top to bottom.
3. Inspect the generated files in the `output/` directory.

To start Jupyter:

```bash
jupyter notebook
```

## Outputs

The notebook generates files including:

- `comments_with_signals.csv`
- `review_queue.csv`
- `signal_evaluation.csv`
- `metrics.json`
- `report.md`

Generated outputs are excluded from Git through `.gitignore`.

## Limitations

- The dataset is synthetic and very small.
- The thresholds have not been validated on real-world data.
- Similarity and posting bursts can have ordinary explanations.
- The project supports human review; it does not automate moderation
  decisions.