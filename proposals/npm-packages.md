# New npm package names per month

AI coding tools could make it easier to turn a small project into a published package. Repeated installs can increase [npm downloads](../metrics/obs_npm.md) even when no new packages appear. Counting first appearances gives a JavaScript counterpart to [PHP packages added](../metrics/php.md).

## Source

[Dataset and build instructions](https://github.com/HarryLuUMN/npm-release-dataset) · [Monthly CSV](https://github.com/HarryLuUMN/npm-release-dataset/blob/45d48d7087d11c585b6636bc6f42306fe1d0decf/data/new_packages_monthly.csv) · [Interactive dashboard](https://harryluumn.github.io/npm-release-dataset/)

The series covers the public npm registry worldwide from November 2010 through December 2026. Use `month` (UTC) and `new_packages`, retaining `method` and `status`. On the dashboard, select **New packages** under **Highlights** to switch from cumulative to monthly counts.

## Method

Count each full package name once. Different scopes make `@one/widget` and `@two/widget` distinct. Later versions and returning names add nothing.

- **November 2010–April 2022.** Group the [July 2023 archive](https://huggingface.co/datasets/hyperparam/npm/tree/dabd5355dd27783d1e48cc36a60c53bf5e1f435c) by `name` and use the earliest `created` timestamp after the Unix epoch. The first month starts on November 9.
- **From May 2022.** Initialize the history with all earlier names and the May 2022 baseline list. For each month, count names in the next month's first list that are absent from the history. Then add the whole list to the history. The [manifest](https://github.com/HarryLuUMN/npm-release-dataset/blob/45d48d7087d11c585b6636bc6f42306fe1d0decf/pipeline/snapshots.csv) identifies each [public npm archive](https://registry.npmjs.org/all-the-package-names). Read `package/names.json` from each one.

The June 1, 2025 list is missing. The [unfilled series](https://github.com/HarryLuUMN/npm-release-dataset/blob/45d48d7087d11c585b6636bc6f42306fe1d0decf/data/new_packages_observed.csv) leaves May and June blank. The monthly CSV splits the observed 102,019 names into **49,190 for May and 52,829 for June**, both estimates. The [calculation](https://github.com/HarryLuUMN/npm-release-dataset/tree/45d48d7087d11c585b6636bc6f42306fe1d0decf/pipeline/evidence) uses creation dates from Open Index and a stratified sample of 3,000 registry lookups, separately for scoped and unscoped names.

Flag late cutoffs. Replace the provisional December 27 reading at the next monthly cutoff. After revisions, recompute from the earliest changed list using the same baseline.

## Example

The [November 2026 interval](https://github.com/HarryLuUMN/npm-release-dataset/blob/45d48d7087d11c585b6636bc6f42306fe1d0decf/data/intervals.csv#L55) opened with 4,626,324 listed names and closed with 4,751,758. Add back the 19 names that disappeared and subtract 54 returning names.

**4,751,758 − 4,626,324 + 19 − 54 = 125,399 new names.** The [monthly row](https://github.com/HarryLuUMN/npm-release-dataset/blob/45d48d7087d11c585b6636bc6f42306fe1d0decf/data/new_packages_monthly.csv#L194) gives the same total from 88,602 scoped and 36,797 unscoped names.

## Limitations

Treat May 2022 as a method break. Earlier counts omit names removed before July 2023. Later counts retain names after removal but can miss packages published and removed between snapshots. The [list builder](https://github.com/nice-registry/all-the-package-names/blob/master/script/build.js) filters numeric-looking names. Creation dates can precede first appearances, making the estimated split uncertain. Spam, bulk publishing and registry cleanup can move counts independently of AI use.
