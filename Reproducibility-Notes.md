# Reproducibility Notes

The results repository is intended to preserve the main outputs needed to inspect the experiments.

## Included

- Benchmark result JSON files.
- Summary CSV and Markdown tables.
- Targeted qualitative experiment outputs.
- Edge-inference benchmark payloads and summaries.
- Generated figures and visualization script.

## Excluded

- Finetuning logs and benchmark logs.
- Large datasets.
- Model checkpoints and weights.
- Virtual environments.
- Raw RAG source PDFs.
- W&B internal run folders.

## Why Logs Are Excluded

Logs are not necessary for the main paper-facing artifact and can contain noisy environment details. The repository keeps structured result files instead, which are easier to audit and cite.

## Limitations

The benchmark results are not clinical validation. They measure performance on selected evaluation datasets and should be interpreted alongside qualitative analysis, safety considerations, and deployment constraints.
