# METR 1.1 · task length at 80% success (historical)

[AI evaluations](../README.md#ai-evaluations) · [Open chart](https://singularity-index.org/?chart=master_133) · [Suggest a correction](../CONTRIBUTING.md#correct-a-metric)

| Unit | Reporting period | Source coverage |
| :--- | :--- | :--- |
| Hours | Monthly record | Feb 2019 – Apr 2026 |

## Method

Longest estimated human task duration at which a model succeeds 80% of the time on METR’s software tasks. Model runtime can differ. METR stopped updating this series. The last model in the archive was released in April 2026.

## Limitations

Time Horizon 1.1 only. Estimates have wide uncertainty, particularly for the longest tasks. Monthly record among covered models released by each month. A flat stretch carries the previous record forward. Tests may have run later. Coverage and test settings vary. The early record is based on just two releases before March 2022. In November 2026 METR published new estimates using different task sets and fits. They cannot be appended to this series.

<details>
<summary>Coverage notes</summary>

The METR 80% task durations start with GPT-2 in February 2019. Kept this stricter success threshold separate.

</details>

## Sources

- [METR](https://metr.org/time-horizons/)
- [Supporting reference](https://metr.org/assets/benchmark_results_1_1.yaml)

Metric ID `master_133` · [December 2026 catalog](../README.md)
