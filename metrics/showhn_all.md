# Show HN submissions

[Software development](../README.md#software-development) · [Open chart](https://singularity-index.org/?chart=showhn_all) · [Suggest a correction](../CONTRIBUTING.md#correct-a-metric)

| Unit | Reporting period | Source coverage |
| :--- | :--- | :--- |
| Submissions | Monthly | Mar 2009 – Nov 2026 |

## Method

Monthly posts tagged Show HN on Hacker News. The tag is used to share things people have built.

Take the mean of each non-overlapping group of 3 consecutive months. The last group in this snapshot ends in Nov 2026. Skip groups with missing readings or a change of method.

## Limitations

Counts use the Show HN tag. Early posts are sparse. A changing audience or retroactive tagging can affect comparisons.

<details>
<summary>Coverage notes</summary>

An exhaustive Show HN tag query finds eight submissions before 2010, all in 2009. The first is in March. Months with no matches in the queried interval have a count of zero.

</details>

## Sources

- [HN Algolia](https://hn.algolia.com/api)
- [Historical source](https://hn.algolia.com/api/v1/search_by_date?tags=show_hn&hitsPerPage=100&numericFilters=created_at_i%3C1262304000)

Metric ID `showhn_all` · [December 2026 catalog](../README.md)
