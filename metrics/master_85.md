# Peak FP32 performance per watt · CPUs and GPUs

[Computing and energy](../README.md#computing-and-energy) · [Open chart](https://singularity-index.org/?chart=master_85) · [Suggest a correction](../CONTRIBUTING.md#correct-a-metric)

| Unit | Reporting period | Source coverage |
| :--- | :--- | :--- |
| GFLOP/s per watt | Monthly record | Mar 1994 – Dec 2025 |

## Method

Peak theoretical single-precision throughput per rated watt among the sampled chips. Earlier processors use maximum CPU power ratings. The GPU series uses board ratings.

Carry each record forward until a higher one appears. The chart uses a logarithmic scale, so equal vertical distances indicate equal ratios.

### Estimate · December 15, 2026

A flat projection assumes the last measured FP32 record holds. The 2026 releases in this sample lack paired FP32 and power ratings, so the actual record could be higher.

## Limitations

Early CPUs use selected dated configurations and worst-case or maximum rated power. The 601, 603e and 750 can issue one single-precision multiply-add per cycle (two operations). The 7400 can issue four (eight operations). GPU figures from November 2006 use board ratings.

<details>
<summary>Coverage notes</summary>

Four additional PowerPC chips pair dated product introductions with manufacturer power tables. March 1994 is the earliest matched configuration in this sample. No claim of a global hardware record.

</details>

## Sources

- [NXP, GPU specifications and Epoch AI](https://epoch.ai/data/ml_hardware.csv)
- [Supporting reference](https://www.nxp.com/docs/en/white-paper/PPCCORESWP.pdf#page=2)
- [Historical source](https://www.nxp.com/docs/en/data-sheet/MPC601EC.pdf#page=5)

Metric ID `master_85` · [December 2026 catalog](../README.md)
