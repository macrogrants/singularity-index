# Weekend npm downloads vs. weekdays

[Weekend activity](../README.md#weekend-activity) · Reviewed only · [Suggest a correction](../CONTRIBUTING.md#correct-a-metric)

| Unit | Reporting period | Source coverage |
| :--- | :--- | :--- |
| Percent | Annual · January to November | 2016 – 2026 |

## Method

For each full Monday–Sunday week from January through November, divide the npm registry’s mean downloads per weekend day by the mean per weekday and multiply by 100. Use the median of the weekly ratios for each year.

## Limitations

Nine zero days removed seven weeks in 2025. Caching, continuous integration and repeated machine downloads can all change this ratio. It cannot identify people or AI agents.

<details>
<summary>Coverage notes</summary>

All eight packages in the cross-check rose from 2024 to 2026. Restricting all three years to the same 39 weeks gives 24.4%, 30.2%, 45.4% in 2024, 2025 and 2026.

</details>

## Sources

- [npm registry](https://api.npmjs.org/downloads/range/2026-01-01:2026-11-30)
- [Weekly comparisons (CSV)](https://singularity-index.org/weekend-weeks.csv)

Metric ID `obs_weekend` · [December 2026 catalog](../README.md)
