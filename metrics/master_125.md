# METR 1.1 · task length at 50% success (historical)

[AI evaluations](../README.md#ai-evaluations) · [Open chart](https://singularity-index.org/?chart=master_125) · [Suggest a correction](../CONTRIBUTING.md#correct-a-metric)

| Unit | Reporting period | Source coverage |
| :--- | :--- | :--- |
| Hours | Monthly record | Feb 2019 – Apr 2026 |

## Method

Longest estimated human task duration at which a model succeeds 50% of the time on METR’s software tasks. Model runtime can differ. METR stopped updating this series. The last model in the archive was released in April 2026.

The chart uses a logarithmic scale, so equal vertical distances indicate equal ratios.

Higher smoothed values raise the [headline index](../METHODOLOGY.md#index-components). The first eligible reading is Feb 2019.

## Limitations

Time Horizon 1.1 only. Estimates have wide uncertainty, particularly for the longest tasks. Monthly record among covered models released by each month. A flat stretch carries the previous record forward. Tests may have run later. Coverage and test settings vary. The early record is based on just two releases before March 2022. In November 2026 METR published new estimates using different task sets and fits. They cannot be appended to this series.

<details>
<summary>Coverage notes</summary>

The METR time-horizon estimates begin with GPT-2, released February 14, 2019. The archive contains no earlier model with a measured 50% human-duration threshold for this task set.

</details>

## Sources

- [METR](https://metr.org/time-horizons/)
- [Supporting reference](https://metr.org/assets/benchmark_results_1_1.yaml)

Metric ID `master_125` · [December 2026 catalog](../README.md)
