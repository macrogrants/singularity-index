# AI2 ARC · school science

[AI evaluations](../README.md#ai-evaluations) · Reviewed only · [Suggest a correction](../CONTRIBUTING.md#correct-a-metric)

| Unit | Reporting period | Source coverage |
| :--- | :--- | :--- |
| Percent | Monthly record | Nov 2019 – Dec 2024 |

## Method

Best multiple-choice accuracy on the Challenge subset of the AI2 Reasoning Challenge, a school science test.

Date results by model release month. Carry the best score forward until a higher score appears.

## Limitations

Historical series through December 2024. Prompt formats differ across sources. This is separate from the ARC-AGI grid puzzles. Source file `arc_ai2_external.csv`. The horizontal axis dates the model release. Testing can happen later. The one-shot GPT-3 score comes from the GPT-3 paper and uses the June 2020 API launch. The GPT-4 technical report supplies the March 2023 result.

<details>
<summary>Coverage notes</summary>

The source lists 145 results. Its earliest dated model was released on 2019-11-05. Restored GPT-3 175B at 53.2% from the GPT-3 paper in June 2020 and recomputed records. The GPT-4 technical report resolves the undated 96.3% row to March 2023.

</details>

## Sources

- [Epoch AI + OpenAI](https://epoch.ai/benchmarks/arc-ai2)

Metric ID `sw_eval_arc_ai2` · [December 2026 catalog](../README.md)
