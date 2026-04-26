# Edge Inference Benchmarks

The edge benchmark summary is stored in `summaries/edge_inference_summary.md` and `summaries/edge_inference_summary.csv`.

These runs evaluate Ollama/GGUF deployment behavior using short, medium, and long prompts under warm, no-warmup, cold-start, and cold-then-warm settings.

## Warm-Run Summary

| Model Slug | Disk Size GiB | Peak GPU MiB | Mean TTFT ms | Mean Wall ms | Mean Tokens/s |
| --- | ---: | ---: | ---: | ---: | ---: |
| gemma-primaryhealthcare-finetune | 3.1925 | 15811 | 166.33 | 910.52 | 143.66 |
| llama-primaryhealthcare-finetune | 1.8807 | 14151 | 70.83 | 807.02 | 188.82 |
| phi-primaryhealthcare-finetune | 2.3226 | 7585 | 87.57 | 1030.15 | 150.68 |
| qwen-primaryhealthcare-finetune | 2.5228 | 11973 | 241.01 | 1234.19 | 96.35 |

## Interpretation

Llama 3.2 3B Instruct had the best warm-run throughput and lowest warm-run time-to-first-token among the tested fine-tuned GGUF models. It also had the smallest on-disk model size in these Ollama runs.

Phi 4 Mini Reasoning had the lowest peak GPU memory among the warm runs, while still producing competitive throughput.

Qwen 3.5 4B had the strongest benchmark accuracy, but its edge benchmark runs were slower than the other models. This shows the expected tradeoff between accuracy and edge serving latency.

Gemma 4 E2B IT used the most GPU memory in these runs and had middle-range throughput.

## Use In The Paper

These results support a deployment-oriented comparison:

- Qwen is the accuracy-focused option.
- Llama is the speed-focused option.
- Phi is a balanced option with the clearest fine-tuning gain and low memory use.
- Gemma needs additional fine-tuning/debugging before being a strong candidate.

## Caveats

The edge benchmarks are hardware- and runtime-dependent. They should be used to compare the models under this experimental setup, not as universal performance claims.
