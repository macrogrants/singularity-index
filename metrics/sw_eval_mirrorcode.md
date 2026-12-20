# MirrorCode · recreating program behavior

[AI evaluations](../README.md#ai-evaluations) · [Open chart](https://singularity-index.org/?chart=sw_eval_mirrorcode) · [Suggest a correction](../CONTRIBUTING.md#correct-a-metric)

| Unit | Reporting period | Source coverage |
| :--- | :--- | :--- |
| Percent | Monthly record | Aug 2025 – Nov 2026 |

## Method

Mean benchmark score for reimplementing programs without seeing their source. Hidden tests compare outputs with the original.

Date results by model release month. Carry the best score forward until a higher score appears.

## Limitations

Tests cover sampled behavior and cannot establish that every edge case matches. Source file `mirrorcode.csv`. The horizontal axis dates the model release. Testing can happen later.

<details>
<summary>Coverage notes</summary>

The oldest model scored in this evaluation was released on 2025-08-07. Earlier models have no result under this protocol. Dates refer to model release, even for retrospective tests.

</details>

## Sources

- [Epoch AI](https://epoch.ai/benchmarks/mirrorcode)
- [Supporting reference](https://epoch.ai/data/benchmark_data.zip)

Metric ID `sw_eval_mirrorcode` · [December 2026 catalog](../README.md)
