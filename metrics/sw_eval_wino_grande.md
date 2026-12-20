# WinoGrande · resolving ambiguous references

[AI evaluations](../README.md#ai-evaluations) · Reviewed only · [Suggest a correction](../CONTRIBUTING.md#correct-a-metric)

| Unit | Reporting period | Source coverage |
| :--- | :--- | :--- |
| Percent | Monthly record | Nov 2019 – Dec 2024 |

## Method

Accuracy on paired choices about the meaning of a sentence. The missing word must be inferred from context.

Date results by model release month. Carry the best score forward until a higher score appears.

## Limitations

Two possible answers give a 50% chance baseline. This historical series ends in 2024. Source file `wino_grande_external.csv`. The horizontal axis dates the model release. Testing can happen later. The few-shot GPT-3 score comes from the GPT-3 paper and uses the June 2020 API launch.

<details>
<summary>Coverage notes</summary>

The source lists 145 results. Its earliest dated model was released on 2019-11-05. Moved Claude 3 Opus from the February checkpoint to Anthropic’s March 4, 2024 public launch. Restored GPT-3 175B at 77.7% from the GPT-3 paper in June 2020 and recomputed records.

</details>

## Sources

- [Epoch AI + OpenAI](https://epoch.ai/benchmarks/wino-grande)

Metric ID `sw_eval_wino_grande` · [December 2026 catalog](../README.md)
