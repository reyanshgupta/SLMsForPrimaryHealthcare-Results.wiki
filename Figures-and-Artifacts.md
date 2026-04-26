# Figures And Artifacts

The `figures/` directory contains the generated plots used to visually inspect and present the results.

## Main Figures

- `figures/dashboard.png`: compact dashboard view of the result set.
- `figures/mean_accuracy.png`: model-level mean accuracy comparison.
- `figures/per_benchmark_bars.png`: per-benchmark accuracy comparison.
- `figures/radar_chart.png`: radar-style comparison across benchmarks.
- `figures/delta_heatmap.png`: base-to-adapter changes by model and benchmark.

## Raw Result Artifacts

- `benchmark-evaluations/`: full benchmark outputs with sample counts, accuracy, and per-question predictions.
- `experiment-runs/`: targeted qualitative experiment outputs.
- `edge-inference-benchmarks/`: Ollama/GGUF timing, memory, and prompt-level benchmark payloads.
- `summaries/`: derived CSV and Markdown tables for quick inspection.

## Recommended Citation Flow

In a paper, cite the results repository as the artifact source. Use the wiki for interpretation and the README for navigation. The raw JSON and CSV files are the audit trail.
