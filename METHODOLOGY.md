# How the Singularity Index works

[All metrics](README.md) · [View the component charts](https://singularity-index.org/?collection=index) · [Propose a metric](CONTRIBUTING.md)

The black line summarizes changes in 21 measures of AI capability, adoption, infrastructure, and activity. The lowest value in the available history is 0 and the highest is 100. A reading of 100 means a historical high. The scale cannot tell us how close we are to a singularity.

## Calculation

1. **Start with comparable observations.** Use the underlying series from January 2019 or the first comparable observation after that. Respect changes in definition. Exclude incomplete periods, the separate provisional readings, and older annual figures attached to monthly or quarterly series. Use the underlying levels even when a chart opens in reduction mode.
2. **Set the direction.** Multiply four inputs by −1 before smoothing. They are the cost of reaching 70% on GPQA, Wikipedia views, Stack Overflow questions, and US translation industry jobs. Their declines raise the index. These signs reflect hypotheses about substitution. Demand, prices, and other causes can also move the series.
3. **Smooth each input twice.** Use a trailing exponential moving average with a three-month half-life on each pass. Start each pass at its first value. If the next observation comes `d` months later, use `w = 1 − 2^(−d / 3)` and compute `previous smoothed value + w × (new observation − previous smoothed value)`. The second pass uses the first pass as its input.
4. **Give each input a common scale.** Subtract its smoothed minimum and divide by its smoothed range. Each input now spans 0 to 1 over its own history. A quarterly observation enters at quarter end and remains available for that month and the next two. It expires when the next quarter is due. A monthly reading contributes only in its own month.
5. **Match adjacent months.** For a month with at least two inputs, keep the components present in both that month and the preceding month. Compute each component’s change on the common scale, take the arithmetic mean, and add it to the running total. Start at zero. If no pair matches, leave the total unchanged. A new component first contributes a change when it has a prior month to compare with.
6. **Scale the result.** Smooth the running total once with a 1½-month half-life using the same formula with 1.5 in place of 3. Apply `100 × (value − minimum) / (maximum − minimum)` to that smoothed total. New extremes or source revisions can change past scores. Zooming a chart leaves its scale fixed.

For example, suppose two matched inputs rise from 0.40 to 0.46 and fall from 0.70 to 0.68. Their mean change is `(+0.06 − 0.02) / 2 = +0.02`. A third input appearing for the first time that month adds nothing to the calculation. The running total rises by 0.02 before the final smoothing and scaling.

## Index components

The first month is the first eligible observation in this snapshot. The direction column describes the sign of each input before smoothing. The overall index can move in the opposite direction when other components outweigh it.

| Component | First month | Direction that raises the index |
| :--- | :--- | :--- |
| [Largest estimated AI training run](metrics/master_68.md) | Jan 2019 | An increase |
| [Estimated AI data center power capacity](metrics/review_70.md) | Jan 2021 | An increase |
| [METR 1.1 · 50% horizon (historical)](metrics/master_125.md) | Feb 2019 | An increase |
| [Best ARC-AGI-2 score](metrics/master_124.md) | Jul 2024 | An increase |
| [Cost to reach 70% on GPQA](metrics/master_119.md) | Jan 2025 | A decrease |
| [Monthly OpenRouter tokens · daily top 50 models](metrics/review_115.md) | Jan 2025 | An increase |
| [Ramp customers paying for AI](metrics/master_269.md) | Jul 2023 | An increase |
| [Public GitHub pushes](metrics/gh_global.md) | Mar 2020 | An increase |
| [CVE publications](metrics/cve_published_fixedcna.md) | Jan 2019 | An increase |
| [Hyperscaler capital spending](metrics/master_51.md) | Mar 2019 | An increase |
| [Monthly Wikipedia views](metrics/traffic_wikipedia.md) | Jan 2019 | A decrease |
| [Global semiconductor sales](metrics/series_84.md) | Mar 2019 | An increase |
| [Stack Overflow questions](metrics/se_stackoverflow_q.md) | Mar 2019 | A decrease |
| [Computer science papers on arXiv](metrics/arxiv_cs_q.md) | Mar 2019 | An increase |
| [Nvidia data center revenue](metrics/master_64.md) | Jan 2019 | An increase |
| [US data center construction spending](metrics/pdf74.md) | Jan 2019 | An increase |
| [US translation industry jobs](metrics/wild-translation.md) | Jan 2019 | A decrease |
| [Coding agent downloads · median day on npm](metrics/usage_cli.md) | Mar 2025 | An increase |
| [SWE-bench Verified · issues resolved](metrics/master_141.md) | Nov 2024 | An increase |
| [TSMC monthly revenue](metrics/pdf76.md) | Jan 2019 | An increase |
| [Millennium problems with proof claims](metrics/millennium_solved.md) | Jan 2019 | An increase |

In the [overview](https://singularity-index.org/), most gray lines show a smoothed history on a 0–100 scale. Four dashed lines use reported shares for display. Ramp, ARC-AGI-2, and SWE-bench Verified show percentages. The Millennium line divides the number of problems with a recorded proof claim by seven. For the index calculation, those four series receive the same smoothing and normalization as the others. Clay prize decisions are a separate comparison.

## Reading an individual chart

Each [metric page](README.md#browse-by-topic) identifies its source unit, reporting period, coverage, calculation, and limitations. For live metrics, follow **Open chart** to inspect the readings and download a CSV. The reporting period describes the observations. Publication schedules and refresh dates can differ.

- **Grouping.** Three-month and twelve-month groups use disjoint intervals. The mean, median, or sum is specified on each page. A missing observation or a change in definition breaks a group. Matched annual means compare the same months or quarters each year.
- **Records and gaps.** A step can hold a record between improvements. The date can be a model’s release month even if testing took place later. Dotted connections span missing reports or a change of method. They add no readings.
- **Open circles.** The latest observation can be partial, estimated, a snapshot, a proxy, or a forecast. A dashed connection and the fill under it preserve the distinction from a completed observation. Each affected page explains the endpoint used in this snapshot.
- **Growth.** A year-over-year growth rate compares a reading with the same period a year earlier. Rates and shares use differences in percentage points. For a positive base, relative growth is `100 × (new / old − 1)`. Standard growth calculations skip incomplete pairs and changes of method.
- **Reductions.** Some charts show the percentage decline from a reference value. A fall from 80 to 60 is a 25% reduction. The underlying level remains available on the chart.

## Scope and source files

This is a static snapshot of the public catalog on December 20, 2026. The gallery favors sustained changes and reversals, so the proportion of rising or falling charts cannot estimate how common those trends are. Data from different populations can overlap. A trend alone cannot establish that AI caused it.

The [metric review](https://singularity-index.org/chart-review.csv) identifies which measures appear in the gallery. The [history review](https://singularity-index.org/history-review.csv) documents source coverage. The [supplementary observations](https://singularity-index.org/current-year.csv) explain the open circles. The site updates these files independently of this catalog. Use a metric’s ID to match its page to the downloads.
