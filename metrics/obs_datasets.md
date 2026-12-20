# NHANES titles per UK Biobank title

[Research and publishing](../README.md#research-and-publishing) · Reviewed only · [Suggest a correction](../CONTRIBUTING.md#correct-a-metric)

| Unit | Reporting period | Source coverage |
| :--- | :--- | :--- |
| Ratio | Annual | 2017 – 2025 |

## Method

Works with NHANES in the title divided by works with UK Biobank in the title. Both queries group by publication year and include all work types.

## Limitations

The resources cover different populations and research topics. UK Biobank’s early publication counts were small, and indexing can change.

<details>
<summary>Coverage notes</summary>

Coverage begins when UK Biobank title counts pass 100. The current publication year is excluded.

</details>

## Sources

- [OpenAlex · publication titles](https://api.openalex.org/works?filter=title.search:NHANES&group_by=publication_year)

Metric ID `obs_datasets` · [December 2026 catalog](../README.md)
