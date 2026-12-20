# left-pad per 1,000 React downloads

[Software development](../README.md#software-development) · Reviewed only · [Suggest a correction](../CONTRIBUTING.md#correct-a-metric)

| Unit | Reporting period | Source coverage |
| :--- | :--- | :--- |
| Per 1,000 | Monthly | Feb 2015 – Nov 2026 |

## Method

Monthly npm downloads of left-pad divided by downloads of react and multiplied by 1,000.

Take the mean of each non-overlapping group of 3 consecutive months. The last group in this snapshot ends in Nov 2026. Skip groups with missing readings or a change of method.

## Limitations

Only complete months with at least 1,000 numerator downloads. Automated builds and indirect dependencies count. Downloads do not identify users or AI-written projects.

<details>
<summary>Coverage notes</summary>

Individual dependency updates can shift downloads abruptly. The longer decline predates ChatGPT.

</details>

## Sources

- [npm](https://api.npmjs.org/downloads/point/2026-11-01:2026-11-30/left-pad)

Metric ID `pilot_left-pad` · [December 2026 catalog](../README.md)
