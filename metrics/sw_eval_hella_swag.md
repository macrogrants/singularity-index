# HellaSwag · predicting what happens next

[AI evaluations](../README.md#ai-evaluations) · Reviewed only · [Suggest a correction](../CONTRIBUTING.md#correct-a-metric)

| Unit | Reporting period | Source coverage |
| :--- | :--- | :--- |
| Percent | Monthly record | Nov 2019 – Dec 2024 |

## Method

Share of short scenarios where the model chose the correct continuation from four alternatives.

Date results by model release month. Carry the best score forward until a higher score appears.

## Limitations

Historical results end in 2024. Public questions may have appeared in training data. Source file `hella_swag_external.csv`. The horizontal axis dates the model release. Testing can happen later. The few-shot GPT-3 score comes from the GPT-3 paper and uses the June 2020 API launch.

<details>
<summary>Coverage notes</summary>

The source lists 135 results. Its earliest dated model was released on 2019-11-05. Restored GPT-3 175B at 79.3% from the GPT-3 paper in June 2020 and recomputed records.

</details>

## Sources

- [Epoch AI + OpenAI](https://epoch.ai/benchmarks/hella-swag)

Metric ID `sw_eval_hella_swag` · [December 2026 catalog](../README.md)
