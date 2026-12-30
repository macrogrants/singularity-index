# Federal civil self-representation at a fixed case mix

Would the share of filings with a self-represented plaintiff still rise if courts received the same mix of cases every month? AI tools could make it easier to file without counsel. A surge in a type of case where people often represent themselves can also raise the national share.

The [existing series](https://github.com/macrogrants/singularity-index/blob/main/metrics/fjc_prose_share_nonprisoner.md) already flags case mix as a limitation. This companion series measures the difference using the same filings.

## Source

Use the Federal Judicial Center’s [civil case ZIP](https://www.fjc.gov/sites/default/files/idb/textfiles/cv88on_0.zip) and [codebook](https://www.fjc.gov/sites/default/files/idb/codebooks/Civil%20Codebook%201988%20Forward%2010252023.pdf). This comparison covers October 2020 through September 2026, using the December 28, 2026 download. FY2021 is the first complete year with all 77 groups present every month in the period checked (January 2012 onward). Code 880 had no eligible filings in FY2020.

## Method

1. Group US federal civil filing records by `FILEDATE` month. Exclude nature-of-suit codes (`NOS`) 500–599 and records with an assigned multidistrict docket (`MDLDOCK` is −8 when unassigned). Count `PROSE` 1 or 3 in the numerator and 0–3 in the denominator. Count filings, including reopenings, so a dispute can appear more than once.
2. Use FY2022 (October 2021 through September 2022), the last full federal fiscal year before ChatGPT launched. To avoid empty monthly groups for rare codes, give each code with at least 100 eligible filings that year its own group and pool the rest, including new codes, into Other. This leaves 76 separate codes and one residual group. Other holds 232 of 175,779 baseline filings (0.13%).
3. Each month, divide self-represented filings by total filings within each group. Multiply each rate by the group’s share of all FY2022 filings, sum, and express as a percentage. The observed series uses that month’s actual shares instead.
4. Average the 12 monthly percentages equally for each year ending in September. If any group is absent or any eligible representation code is missing, leave that month and year blank. Recompute history after source revisions and check for coding changes.

## Example

In September 2026, 7,774 of 35,849 eligible filings had a self-represented plaintiff (21.685%).

Of 8,444 [immigration-detention habeas petitions](https://www.uscourts.gov/sites/default/files/js_044_code_descriptions.pdf#page=4) (`NOS 463`), 3,963 had a self-represented plaintiff. This group’s contribution at FY2022 weights was `100 × (326 / 175779) × (3963 / 8444) = 0.0870` percentage points. Summing all 77 contributions gives **16.436%**.

| Year ending in September | Observed | FY2022 mix |
|---|---:|---:|
| 2021 | 10.479% | 10.362% |
| 2022 | 11.891% | 11.714% |
| 2023 | 12.770% | 12.804% |
| 2024 | 14.849% | 13.860% |
| 2025 | 17.849% | 15.933% |
| 2026 | 21.258% | 16.847% |

The FY2026 increase was 3.41 percentage points overall and 0.91 at the FY2022 mix. The two columns can differ even in FY2022 because the adjustment holds the mix constant across months within the year.

## Limitations

Holding the mix at FY2025 levels gives an increase of **0.86 points**. Using FY2026 instead gives a decline of **3.36 points**. Why does the direction change?

Immigration-detention habeas petitions grew from 1.08% to 25.19% of eligible filings. Within that group, the average monthly self-representation rate fell from 43.46% to 26.86%. With FY2026 weights, that drop subtracts **4.18 points** from the overall change. The other 76 groups together add **0.82 points**.

This last comparison gives the group a quarter of the weight in every month, even in October 2024, when only 33 such petitions were filed.

The mix of districts, access to counsel and case complexity can still change within a group. The data do not record AI use. [Criterica](https://criterica.com/research/pdf/DR-039-self-represented-federal-v1.0.pdf) also examines excluding detainee petitions in a different population. This comparison retains them.

<details>
<summary>Reproduce the table and both weight checks with Python 3 and the civil ZIP</summary>

```python
from collections import Counter
from statistics import mean
from zipfile import ZipFile


def fiscal_months(year):
    fall = [f"{year - 1}-{month}" for month in (10, 11, 12)]
    return fall + [f"{year}-{month:02d}" for month in range(1, 10)]


filings = Counter()
self_represented = Counter()
with ZipFile("cv88on_0.zip") as archive, archive.open("cv88on.txt") as rows:
    header = next(rows).decode("ascii").strip().split("\t")
    date_column = header.index("FILEDATE")
    case_type_column = header.index("NOS")
    docket_column = header.index("MDLDOCK")
    # Read from the right because free text before PROSE can contain tabs.
    representation_column = header.index("PROSE") - len(header)

    for row in rows:
        fields = row.split(b"\t")
        date = fields[date_column].decode("ascii")  # MM/DD/YYYY
        month = date[6:] + "-" + date[:2]
        if not "2020-10" <= month <= "2026-09":
            continue
        case_type = int(fields[case_type_column])
        if 500 <= case_type < 600 or fields[docket_column] != b"-8":
            continue
        representation = int(fields[representation_column])
        if representation not in (0, 1, 2, 3):
            raise ValueError(f"Check missing representation data in {month}")
        filings[month, case_type] += 1
        if representation in (1, 3):
            self_represented[month, case_type] += 1

# Keep the same groups even when testing a different reference year.
baseline_counts = Counter()
baseline_months = fiscal_months(2022)
for (month, case_type), count in filings.items():
    if month in baseline_months:
        baseline_counts[case_type] += count

group_filings = Counter()
group_self_represented = Counter()
for (month, case_type), count in filings.items():
    group = case_type if baseline_counts[case_type] >= 100 else "Other"
    group_filings[month, group] += count
    group_self_represented[month, group] += self_represented[month, case_type]

groups = {group for month, group in group_filings}


def monthly_rates(month, weights):
    totals = {group: group_filings[month, group] for group in groups}
    if min(totals.values()) == 0:
        raise ValueError(f"Check missing case groups in {month}")
    self_counts = {group: group_self_represented[month, group] for group in groups}
    observed = sum(self_counts.values()) / sum(totals.values())
    fixed = sum(weights[group] * self_counts[group] / totals[group] for group in groups)
    return 100 * observed, 100 * fixed


for reference_year in (2022, 2025, 2026):
    months = fiscal_months(reference_year)
    counts = {group: sum(group_filings[month, group] for month in months) for group in groups}
    total = sum(counts.values())
    weights = {group: count / total for group, count in counts.items()}
    print("Reference FY", reference_year, "groups", len(groups), "filings", total)
    for year in range(2021, 2027):
        rates = [monthly_rates(month, weights) for month in fiscal_months(year)]
        observed, fixed = zip(*rates)
        print(year, mean(observed), mean(fixed))
    print("September 2026", *monthly_rates("2026-09", weights))
```

</details>
