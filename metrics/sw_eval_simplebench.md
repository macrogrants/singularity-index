# SimpleBench · common sense and trick questions

[AI evaluations](../README.md#ai-evaluations) · Reviewed only · [Suggest a correction](../CONTRIBUTING.md#correct-a-metric)

| Unit | Reporting period | Source coverage |
| :--- | :--- | :--- |
| Percent | Monthly record | Mar 2024 – Nov 2026 |

## Method

Accuracy averaged across five attempts on questions about social cues, time, space and everyday situations.

Date results by model release month. Carry the best score forward until a higher score appears.

## Limitations

A model can improve on the benchmark without becoming reliable on all real-world edge cases. Source file `simplebench_external.csv`. The horizontal axis dates the model release. Testing can happen later.

<details>
<summary>Coverage notes</summary>

The oldest model scored in this evaluation was released on 2024-02-29. Moved Claude 3 Opus from the February checkpoint to Anthropic’s March 4, 2024 public launch. Earlier models have no result under this protocol. Dates refer to model release, even for retrospective tests.

</details>

## Sources

- [Epoch AI](https://epoch.ai/benchmarks/simplebench)

Metric ID `sw_eval_simplebench` · [December 2026 catalog](../README.md)
