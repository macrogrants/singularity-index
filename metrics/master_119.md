# Lowest cost to reach 70% on GPQA

[Computing and energy](../README.md#computing-and-energy) · [Open chart](https://singularity-index.org/?chart=master_119) · [Suggest a correction](../CONTRIBUTING.md#correct-a-metric)

| Unit | Reporting period | Source coverage |
| :--- | :--- | :--- |
| US$ per 1,000 attempts | Monthly record | Jan 2025 – Aug 2026 |

## Method

For each price date, retain the tested output budgets that reach at least 70% accuracy on GPQA. Convert each qualifying cost to US dollars per 1,000 attempted questions and keep the cheapest qualifying result seen to date.

The step falls only when a cheaper qualifying result appears.

The chart opens in reduction mode. With the first comparable reading as the baseline, the reduction is `100 × (baseline − value) / baseline`. A negative result means the value rose.

Lower smoothed values raise the [headline index](../METHODOLOGY.md#index-components). The first eligible reading is Jan 2025.

## Limitations

The results depend on truncated runs and sampled API prices. A past offer can remain the historical record after the provider withdraws it.

<details>
<summary>Coverage notes</summary>

The price archive reaches July 2023. Before 2025 the best accuracy at the sampled GPQA budgets was 59.5%. January 17, 2025 is the first priced run reaching 70%. Earlier dates have no qualifying cost.

</details>

## Sources

- [Epoch AI](https://epoch.ai/publications/the-plunging-price-of-thought)
- [Supporting reference](https://raw.githubusercontent.com/droodman/inference-cost/main/data/cost_truncated_curves.csv)

Metric ID `master_119` · [December 2026 catalog](../README.md)
