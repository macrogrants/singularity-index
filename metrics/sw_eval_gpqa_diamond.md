# GPQA Diamond · graduate science

[AI evaluations](../README.md#ai-evaluations) · [Open chart](https://singularity-index.org/?chart=sw_eval_gpqa_diamond) · [Suggest a correction](../CONTRIBUTING.md#correct-a-metric)

| Unit | Reporting period | Source coverage |
| :--- | :--- | :--- |
| Percent | Monthly record | Mar 2023 – Nov 2026 |

## Method

Mean accuracy on difficult multiple-choice questions in physics, chemistry and biology.

Date results by model release month. Carry the best score forward until a higher score appears.

## Limitations

A random guess has a one-in-four chance. Changes near the ceiling are hard to distinguish. Source file `gpqa_diamond.csv`. The horizontal axis dates the model release. Testing can happen later.

<details>
<summary>Coverage notes</summary>

The first of 354 dated results is GPT-4 on March 14, 2023. The original paper used the later 16k release of GPT-3.5 Turbo and Llama 2. Two undated GLM 4.7 Flash results do not supply an earlier baseline.

</details>

## Sources

- [Epoch AI](https://epoch.ai/benchmarks/gpqa-diamond)
- [Supporting reference](https://epoch.ai/data/benchmark_data.zip)

Metric ID `sw_eval_gpqa_diamond` · [December 2026 catalog](../README.md)
