# Wikipedia views · all editions

[Web traffic and searches](../README.md#web-traffic-and-searches) · [Open chart](https://singularity-index.org/?chart=traffic_wikipedia) · [Suggest a correction](../CONTRIBUTING.md#correct-a-metric)

| Unit | Reporting period | Source coverage |
| :--- | :--- | :--- |
| Views | Monthly | Jan 2008 – Nov 2026 |

## Method

Add the monthly pageviews for all 364 Wikipedia language editions in the directory. Each edition enters the total at its first available reading. Large editions contribute more because each pageview has equal weight.

Take the mean of each non-overlapping group of 12 consecutive months. The last group in this snapshot ends in Nov 2026. Skip groups with missing readings or a change of method.

The chart opens in reduction mode. With the mean of the underlying 2022 readings as the baseline, the reduction is `100 × (baseline − value) / baseline`. A negative result means the value rose.

Lower smoothed values raise the [headline index](../METHODOLOGY.md#index-components). The first eligible reading is Jan 2019.

## Limitations

Early counts cover desktop sites and include automated requests. From July 2015 the figures cover all devices and only traffic Wikimedia classifies as user views. Compare changes within each segment. Bot detection and changes in search referrals can also affect the counts.

<details>
<summary>Coverage notes</summary>

The daily pagecount files start on December 9, 2007. January 2008 is the first full month. 289 of the 364 editions have earlier desktop counts. Older site requests include other traffic. The definition changes to user pageviews across devices in July 2015.

</details>

## Sources

- [Wikimedia](https://stats.wikimedia.org/)
- [Supporting reference](https://wikitech.wikimedia.org/wiki/Analytics/Archive/Pageviews)
- [Historical source](https://dumps.wikimedia.org/other/pagecounts-raw/)
- [Download traffic-data.zip](https://singularity-index.org/traffic-data.zip)

Metric ID `traffic_wikipedia` · [December 2026 catalog](../README.md)
