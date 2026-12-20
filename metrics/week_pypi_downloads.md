# Weekend pip downloads · PyPI

[Weekend activity](../README.md#weekend-activity) · Reviewed only · [Suggest a correction](../CONTRIBUTING.md#correct-a-metric)

| Unit | Reporting period | Source coverage |
| :--- | :--- | :--- |
| Percent | Annual · January to November | 2019 – 2026 |

## Method

Python package downloads from PyPI that identify pip as the installer. Each point is the median across full Monday–Sunday weeks from January through November. For each week, divide daily weekend downloads by daily weekday downloads and multiply by 100.

## Limitations

The share of PyPI downloads tagged pip fell from 86% in 2024 to 51% in 2026. Automated builds and caches affect downloads. Early data have coverage changes and two dates in April 2019 are missing. PyPI changed metadata counting in August 2026.

<details>
<summary>Coverage notes</summary>

ClickPy records downloads by project, version, installer and file type. We summed requests tagged pip over 34 non-overlapping project ranges. The independent all-installer table differs on 16 days in 2026, by up to 0.99% per day. The comparison file includes both all-installer estimates.

</details>

## Sources

- [ClickPy · PyPI download logs](https://clickpy.clickhouse.com/)
- [Weekly comparisons (CSV)](https://singularity-index.org/weekend-weeks.csv)

Metric ID `week_pypi_downloads` · [December 2026 catalog](../README.md)
