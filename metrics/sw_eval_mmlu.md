# MMLU · knowledge across 57 subjects

[AI evaluations](../README.md#ai-evaluations) · Reviewed only · [Suggest a correction](../CONTRIBUTING.md#correct-a-metric)

| Unit | Reporting period | Source coverage |
| :--- | :--- | :--- |
| Percent | Monthly record | Feb 2019 – Oct 2026 |

## Method

Highest reported accuracy on the original 57-subject multiple-choice exam in this sample, by model release month. A score stands until a higher result appears.

Date results by model release month. Carry the best score forward until a higher score appears.

## Limitations

2019 uses retrospective five-shot scores from the archived Open LLM Leaderboard. Each correct answer has equal weight across 14,042 test questions. Scores near the 25% chance level vary with the prompt and evaluator. The later sources use different evaluators. Results change to the Kaggle runs in June 2024.

<details>
<summary>Coverage notes</summary>

The archived Hugging Face leaderboard tested all four 2019 GPT-2 releases on the original 57 subjects. February’s 124M model scored 3,670/14,042, May’s 355M scored 3,720/14,042. Larger variants did not improve the record.

</details>

## Sources

- [Epoch AI, MMLU authors and Kaggle via Benchmark Almanac](https://epoch.ai/benchmarks/mmlu)
- [Historical source](https://huggingface.co/datasets/open-llm-leaderboard-old/results/resolve/main/gpt2/results_2024-03-23T06-18-16.565546.json)

Metric ID `sw_eval_mmlu` · [December 2026 catalog](../README.md)
