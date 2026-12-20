# Public GitHub pushes worldwide

[Software development](../README.md#software-development) · [Open chart](https://singularity-index.org/?chart=gh_global) · [Suggest a correction](../CONTRIBUTING.md#correct-a-metric)

| Unit | Reporting period | Source coverage |
| :--- | :--- | :--- |
| Pushes | Quarterly | Q2 2011 – Q2 2026 |

## Method

For each quarter from 2020 onward, sum public Git pushes across economies in GitHub’s Innovation Graph. Omit the EU aggregate to avoid counting member economies twice. For earlier quarters, count public PushEvent records in GH Archive. One push can contain several commits.

Higher smoothed values raise the [headline index](../METHODOLOGY.md#index-components). The first eligible reading is Mar 2020.

## Limitations

Before 2020 we count archived public PushEvent records. From 2020 GitHub reports pushes in economies with at least 100 active developers for this measure. In Q1 2020 the archive counted 92.0M and GitHub reported 80.8M. The two levels are not directly comparable.

<details>
<summary>Coverage notes</summary>

GH Archive begins in February 2011. Q2 is the first full quarter. Each month used here has events on every date, though some hours may be missing. GitHub’s country series begins in 2020.

</details>

## Sources

- [GitHub Innovation Graph](https://innovationgraph.github.com/global-metrics/git-pushes)
- [Supporting reference](https://github.com/github/innovationgraph/blob/main/data/git_pushes.csv)
- [Historical source](https://www.gharchive.org/)
- [Daily archive counts (CSV)](https://singularity-index.org/github-daily.csv)
- [Archive coverage (CSV)](https://singularity-index.org/github-coverage.csv)

Metric ID `gh_global` · [December 2026 catalog](../README.md)
