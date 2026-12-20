# ProofBench · formally checked math proofs

[AI evaluations](../README.md#ai-evaluations) · [Open chart](https://singularity-index.org/?chart=sw_eval_proofbench) · [Suggest a correction](../CONTRIBUTING.md#correct-a-metric)

| Unit | Reporting period | Source coverage |
| :--- | :--- | :--- |
| Percent | Monthly record | Aug 2025 – Nov 2026 |

## Method

Share of graduate-level mathematics problems where the generated Lean 4 proof passes formal verification.

Date results by model release month. Carry the best score forward until a higher score appears.

## Limitations

The benchmark’s finite set of statements leaves little room to track gains once scores reach 100%. Source file `proofbench_external.csv`. The horizontal axis dates the model release. Testing can happen later.

<details>
<summary>Coverage notes</summary>

Of 85 ProofBench rows, 83 have release dates. GPT-5 on August 7, 2025 is the earliest dated model. The two undated MiMo v2.5 variants supply no earlier timestamp. Other Lean problem sets differ.

</details>

## Sources

- [Epoch AI](https://epoch.ai/benchmarks/proofbench)
- [Supporting reference](https://epoch.ai/data/benchmark_data.zip)

Metric ID `sw_eval_proofbench` · [December 2026 catalog](../README.md)
