# Benchmark Results

The benchmark summary is stored in `summaries/benchmark_accuracy.md` and `summaries/benchmark_accuracy.csv`.

## Mean Accuracy Across Benchmarks

Mean accuracy is averaged across CareQA, HeadQA, MedQA, MMLU, MMLU-Pro, and PubMedQA.

| Model | Base Mean | Adapter Mean | Adapter Delta |
| --- | ---: | ---: | ---: |
| gemma-4-E2B-it | 0.5051 | 0.3399 | -0.1652 |
| llama-3.2-3b-instruct | 0.5641 | 0.5451 | -0.0190 |
| phi-4-mini-reasoning | 0.4430 | 0.5596 | +0.1166 |
| qwen-3.5-4b | 0.7447 | 0.7037 | -0.0410 |

## Best Fine-Tuned Model By Dataset

| Dataset | Best Adapter Model | Accuracy |
| --- | --- | ---: |
| CareQA | qwen-3.5-4b | 0.7255 |
| HeadQA | qwen-3.5-4b | 0.7903 |
| MedQA | qwen-3.5-4b | 0.6732 |
| MMLU | qwen-3.5-4b | 0.7841 |
| MMLU-Pro | qwen-3.5-4b | 0.5672 |
| PubMedQA | llama-3.2-3b-instruct | 0.7010 |

## Interpretation

Qwen 3.5 4B was the strongest model in absolute accuracy. Its base model already performed very well, and the adapter did not improve the average score in these runs. This suggests that the fine-tuning data or training configuration may not have consistently improved broad benchmark performance for Qwen, even though its fine-tuned scores remained strong.

Phi 4 Mini Reasoning is the clearest positive fine-tuning case. Its adapter mean improved by about 11.7 percentage points over the base mean, with gains across the evaluated medical and general medical-knowledge benchmarks.

Llama 3.2 3B Instruct stayed close to its base performance on average. The fine-tuned adapter was slightly lower overall, but it achieved the strongest fine-tuned PubMedQA score.

Gemma 4 E2B IT showed a substantial drop after adapter fine-tuning. This should be treated as a negative or inconclusive fine-tuning result, not as evidence that the base model is weak. It may point to training instability, data mismatch, prompt-format mismatch, or hyperparameter issues.

## Caveats

Accuracy alone does not capture safety, calibration, clinical usefulness, or answer explanation quality. These results should be interpreted as benchmark evidence, not as clinical validation.
