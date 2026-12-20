# npm package downloads per day

[Software development](../README.md#software-development) · [Open chart](https://singularity-index.org/?chart=obs_npm) · [Suggest a correction](../CONTRIBUTING.md#correct-a-metric)

| Unit | Reporting period | Source coverage |
| :--- | :--- | :--- |
| Billion downloads per day | Annual · January to November | 2016 – 2026 |

## Method

Median daily downloads across the entire npm registry from January through November each year. The registry counts downloads from automated systems and people alike.

## Limitations

Days reported as zero are excluded because the entire registry is unlikely to have stopped. Caches, mirrors and repeated builds can move the count.

<details>
<summary>Coverage notes</summary>

The registry endpoint returns no usable dates in 2014. Its first positive day in 2015 is February 27, leaving only 277 days through November. The full January–November comparison starts in 2016.

</details>

## Sources

- [npm registry](https://api.npmjs.org/downloads/range/2026-01-01:2026-11-30)
- [Historical source](https://api.npmjs.org/downloads/range/2015-01-01:2015-11-30)
- [Download npm-coverage.csv](https://singularity-index.org/npm-coverage.csv)

Metric ID `obs_npm` · [December 2026 catalog](../README.md)
