# SimpleQA Verified · factual answers

[AI evaluations](../README.md#ai-evaluations) · [Open chart](https://singularity-index.org/?chart=sw_eval_simpleqa_verified) · [Suggest a correction](../CONTRIBUTING.md#correct-a-metric)

| Unit | Reporting period | Source coverage |
| :--- | :--- | :--- |
| Percent | Monthly record | Mar 2024 – Nov 2026 |

## Method

Mean score on 1,000 short factual questions spanning subjects such as politics, science, art and geography.

Date results by model release month. Carry the best score forward until a higher score appears.

## Limitations

Facts can enter training sets. The result only describes the questions in this test. Source file `simpleqa_verified.csv`. The horizontal axis dates the model release. Testing can happen later.

<details>
<summary>Coverage notes</summary>

The earliest checkpoint across 119 scored models is Claude 3 Opus dated February 29, 2024. Its public launch was March 4. The original, larger SimpleQA question set cannot substitute for the verified subset.

</details>

## Sources

- [Epoch AI](https://epoch.ai/benchmarks/simpleqa-verified)
- [Supporting reference](https://epoch.ai/data/benchmark_data.zip)

Metric ID `sw_eval_simpleqa_verified` · [December 2026 catalog](../README.md)
