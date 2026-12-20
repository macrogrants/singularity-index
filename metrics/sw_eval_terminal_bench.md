# Terminal-Bench 2.0 · command-line tasks

[AI evaluations](../README.md#ai-evaluations) · [Open chart](https://singularity-index.org/?chart=sw_eval_terminal_bench) · [Suggest a correction](../CONTRIBUTING.md#correct-a-metric)

| Unit | Reporting period | Source coverage |
| :--- | :--- | :--- |
| Percent | Monthly record | Jun 2025 – Apr 2026 |

## Method

Mean task accuracy for model and agent combinations on version 2.0 of Terminal-Bench.

Date results by model release month. Carry the best score forward until a higher score appears.

## Limitations

Agent software can improve after a model is released. The model date can therefore precede availability of the complete system. Source file `terminalbench_external.csv`. The horizontal axis dates the model release. Testing can happen later.

<details>
<summary>Coverage notes</summary>

Among 201 dated model and agent combinations, June 17, 2025 is the first model release. The three other rows lack dates. Terminal-Bench 1.0 used different tasks and cannot extend the version 2.0 comparison.

</details>

## Sources

- [Epoch AI](https://epoch.ai/benchmarks/terminal-bench)
- [Supporting reference](https://epoch.ai/data/benchmark_data.zip)

Metric ID `sw_eval_terminal_bench` · [December 2026 catalog](../README.md)
