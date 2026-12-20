# GeoBench · country recognition without search

[AI evaluations](../README.md#ai-evaluations) · Reviewed only · [Suggest a correction](../CONTRIBUTING.md#correct-a-metric)

| Unit | Reporting period | Source coverage |
| :--- | :--- | :--- |
| Percent | Monthly record | Jul 2024 – Sep 2026 |

## Method

Share of country guesses that were correct on the ACW subset, using photographs without external tools.

Date results by model release month. Carry the best score forward until a higher score appears.

## Limitations

A correct country can still leave a large location error. Only the no-tools configuration is included. Source file `geobench_external.csv`. The horizontal axis dates the model release. Testing can happen later.

<details>
<summary>Coverage notes</summary>

The oldest model scored in this evaluation was released on 2024-07-18. Earlier models have no result under this protocol. Dates refer to model release, even for retrospective tests.

</details>

## Sources

- [Epoch AI](https://epoch.ai/benchmarks/geobench)

Metric ID `sw_eval_geobench` · [December 2026 catalog](../README.md)
