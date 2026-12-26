# GPU rental price · H100 index

The median on-demand price, in US dollars per GPU-hour, to rent one Nvidia H100 SXM GPU across public clouds. Rented GPUs are the marginal input for training and serving models. If AI demand outruns new supply, the price should hold or rise. If supply catches up, or newer chips push H100s down the stack, it should fall.

Disclosure: Max Hager, who is proposing this metric, runs United Compute, the source below.

## Source

- United Compute GPU Price Index, H100 series (ticker `UC-H100`, GPU id `h100-sxm-80gb`): <https://unitedcompute.ai/gpu-price-index>
- Methodology (version 1.0, November 24, 2026): <https://unitedcompute.ai/gpu-price-index#methodology>
- Public JSON API, no key: <https://unitedcompute.ai/api/v1/index?index=h100&history=daily>. Fields: `indexes[0].value` (current reading), `clouds` (clouds in the reading), `constituents` (each cloud's cheapest price), and `daily` (`date`, `close`, `high`, `low`, `clouds`).
- Offer-level history (every price, stock or region change per cloud, finished UTC days): <https://unitedcompute.ai/api/v1/history?gpu=h100-sxm-80gb>
- Population: clouds that list a self-serve, on-demand price for a single H100 SXM GPU. Resellers are excluded. Datacenter clouds and marketplaces are both included and also reported separately (`datacenter`, `marketplace`).
- Coverage: global list prices in USD, updated every 15 minutes, history from November 19, 2026 (first full daily close November 20).
- License: CC BY 4.0 with a link to unitedcompute.ai.

## Method

Unit: US dollars per GPU-hour.

1. Each update, take each cloud's cheapest rentable on-demand price for one H100 SXM GPU.
2. The index is the median of those per-cloud prices (the mean of the two middle prices when the count is even). A reading needs at least five clouds; otherwise no value is published.
3. Monthly value: the mean of the daily closes (`daily[].close`) in the calendar month. Report the current month as a partial value until it ends.
4. Missing days are skipped, not filled. Methodology changes are versioned on the methodology page; flag a break if the version changes.

## Example

December 20, 2026, 14:49 UTC (`updated_at` 2026-12-20T14:49:30Z): the API returned `value` 3.8958 with `clouds` 16. The 16 per-cloud prices, sorted and rounded, were 2.16, 2.56, 3.02, 3.43, 3.49, 3.50, 3.75, **3.80**, **3.99**, 4.29, 4.39, 5.14, 5.73, 5.76, 6.19 and 8.29. With an even count, the median is the mean of the eighth and ninth prices: (3.8016 + 3.99) / 2 = **$3.90 per GPU-hour**. The live value changes during the day; the finished daily close for December 20 appears in `daily` after midnight UTC.

November 2026 monthly value: 11 daily closes from November 20 to 30 (3.49 on seven days, plus 3.0949 on November 26, 3.29 on November 28, 3.09 on November 29 and 3.29 on November 30). Mean = 37.1949 / 11 = **$3.38 per GPU-hour**.

Check either reading at <https://unitedcompute.ai/api/v1/index?index=h100&history=daily>.

## Limitations

- **Short history.** Data starts November 19, 2026, with the first full daily close on November 20, so there is no pre-2020 or pre-ChatGPT baseline. Comparable years build only from now on. The first month is partial.
- **Growing panel.** The number of clouds in a reading has ranged from 11 to 16 in daily closes so far. New clouds can move the median even when no price changes. The `clouds` count is published with every reading so breaks can be flagged.
- **On-demand list prices only.** Reserved, committed, spot and negotiated contract prices, where most large-scale H100 capacity is sold, are not covered. List prices can lag real market clearing prices.
- **Availability.** A listed price may not mean capacity is free at that moment. Marketplaces and datacenter clouds can diverge.
- **Chip mix.** H100 prices can fall because buyers move to newer chips, not because compute is cheaper overall.
- **Source independence.** The proposer runs the source. The methodology and raw constituents are public so readings can be recomputed.
