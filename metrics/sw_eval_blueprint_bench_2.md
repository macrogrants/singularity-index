# Blueprint-Bench 2 · floor plans from photos

[AI evaluations](../README.md#ai-evaluations) · Reviewed only · [Suggest a correction](../CONTRIBUTING.md#correct-a-metric)

| Unit | Reporting period | Source coverage |
| :--- | :--- | :--- |
| Percent | Monthly record | Oct 2025 – Nov 2026 |

## Method

Normalized score for reconstructing apartment layouts. Zero is the random baseline and 100% is a perfect layout.

Date results by model release month. Carry the best score forward until a higher score appears.

## Limitations

This score compares room connections and geometry. Partial reconstructions can earn credit. Source file `blueprint_bench_2_external.csv`. The horizontal axis dates the model release. Testing can happen later.

<details>
<summary>Coverage notes</summary>

The oldest model scored in this evaluation was released on 2025-10-15. Earlier models have no result under this protocol. Dates refer to model release, even for retrospective tests.

</details>

## Sources

- [Epoch AI](https://epoch.ai/benchmarks/blueprint-bench-2)

Metric ID `sw_eval_blueprint_bench_2` · [December 2026 catalog](../README.md)
