# Python projects releasing again in 7–30 days

[Software development](../README.md#software-development) · Reviewed only · [Suggest a correction](../CONTRIBUTING.md#correct-a-metric)

| Unit | Reporting period | Source coverage |
| :--- | :--- | :--- |
| Projects | Monthly | Jan 2012 – Feb 2026 |

## Method

First surviving upload per normalized project name, grouped by month. Requires a subsequent release 7–30 days later.

Take the mean of each non-overlapping group of 3 consecutive months. The last group in this snapshot ends in Feb 2026. Skip groups with missing readings or a change of method.

## Limitations

Open Index, April 2026 snapshot, ODC-By. Each project counts once regardless of pip installs. Spam and deletions affect coverage.

<details>
<summary>Coverage notes</summary>

The Open Index sample used here starts in January 2012. Extending it would require reconstructing both the first upload and the next 30 days of releases for older projects.

</details>

## Sources

- [Open Index](https://huggingface.co/datasets/open-index/open-pypi)

Metric ID `pypi-repeat` · [December 2026 catalog](../README.md)
