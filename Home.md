# SLMs For Primary Healthcare Results

This wiki discusses the benchmark, experiment, edge-inference, and visualization artifacts in the results repository.

Use the repository for raw data and reproducible artifacts:

- Results repo: https://github.com/reyanshgupta/SLMsForPrimaryHealthcare-Results
- Fine-tuned models: see [Model Links](Model-Links)
- Main benchmark discussion: see [Benchmark Results](Benchmark-Results)
- Edge-inference discussion: see [Edge Inference Benchmarks](Edge-Inference-Benchmarks)

## How To Read The Results

The repo is organized so that `summaries/` gives quick paper-facing tables, while the raw JSON files remain available for auditability.

- `summaries/benchmark_accuracy.md`: benchmark accuracy by model, variant, and dataset.
- `summaries/edge_inference_summary.md`: edge deployment timing and memory metrics.
- `summaries/experiment_run_index.md`: targeted qualitative experiment examples.
- `figures/`: generated result plots used for visual analysis.

## High-Level Takeaways

- Qwen 3.5 4B had the strongest overall benchmark accuracy among the evaluated models.
- Phi 4 Mini Reasoning showed the clearest average improvement after fine-tuning.
- Llama 3.2 3B Instruct had the best fine-tuned PubMedQA result and strong edge throughput.
- Gemma 4 E2B IT underperformed after adapter fine-tuning in these benchmark runs, so its fine-tuning setup likely needs further investigation.

## Scope

The wiki is interpretation-oriented. It does not replace the raw result files in the repository, and it should be updated if new benchmark runs or figures are added.
