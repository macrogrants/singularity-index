# Propose a metric

A useful proposal lets someone else reproduce one reading from a public source. A single Markdown file is enough. You can do the whole thing on GitHub.

1. Search the [catalog](README.md#browse-by-topic) for the measure, including the extra reviewed metrics under its topic. If it already exists, [suggest a correction](#correct-a-metric).
2. Copy the template below. [Create a file in proposals](https://github.com/macrogrants/singularity-index/new/main/proposals) and give it a short name such as `library-loans.md`. Sign in and fork the repository if GitHub prompts you.
3. Paste the template and fill it in. Include a source link and one observation a reviewer can check.
4. Choose **Propose changes** or **Commit changes**, then open a pull request into `macrogrants/singularity-index` on `main`. A title like “Add monthly public library loans” works well.

## Template

```markdown
# Metric name

What does this measure, and why might AI affect it?

## Source

Link to the public table, release, or API. Identify the series, fields, population,
location, time range, and reporting frequency.

## Method

Give the unit, filters, and formula. For a ratio, name both the numerator and
denominator. Explain how to handle missing periods or revisions.

## Example

Show the date, input values, and calculation for one reading. Link to the
source for that reading so a reviewer can check it.

## Limitations

What else could move the result? Note changes in coverage, collection methods,
seasonality, or uncertainty that might affect comparisons.
```

For an example of how to describe a source change, see [public GitHub pushes](metrics/gh_global.md). For a ratio with real inputs, see [AI mentions in the Federal Register](metrics/series_473.md).

## Correct a metric

Open the linked method page in the [catalog](README.md), choose GitHub’s pencil icon, and edit the file. Explain the change in the pull request and link to evidence. Keep the existing filename so shared links continue to work. If the title changes, update the corresponding row in the catalog too.

## Review

We look for a clear definition, traceable source, comparable history, and a reason the measure could add information. Flat results and counterexamples are welcome. If only part of the series is available, describe the gap. Link to published sources and leave credentials, personal records, and restricted datasets out of public submissions.

A merged contribution updates this documentation. The live charts and the 21 headline components are selected separately. To discuss an idea before doing the calculation, [open an issue](https://github.com/macrogrants/singularity-index/issues/new).
