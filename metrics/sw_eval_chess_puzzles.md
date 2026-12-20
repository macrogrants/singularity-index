# Chess puzzles · choosing the best move

[AI evaluations](../README.md#ai-evaluations) · Reviewed only · [Suggest a correction](../CONTRIBUTING.md#correct-a-metric)

| Unit | Reporting period | Source coverage |
| :--- | :--- | :--- |
| Percent | Monthly record | Mar 2024 – Nov 2026 |

## Method

Mean accuracy on 100 generated chess puzzles, each with one best next move.

Date results by model release month. Carry the best score forward until a higher score appears.

## Limitations

This measures single-move puzzle solving. A chess engine can play a full game under different constraints. Source file `chess_puzzles.csv`. The horizontal axis dates the model release. Testing can happen later.

<details>
<summary>Coverage notes</summary>

The oldest model scored in this evaluation was released on 2024-02-29. Moved Claude 3 Opus from the February checkpoint to Anthropic’s March 4, 2024 public launch. Earlier models have no result under this protocol. Dates refer to model release, even for retrospective tests.

</details>

## Sources

- [Epoch AI](https://epoch.ai/benchmarks/chess-puzzles)

Metric ID `sw_eval_chess_puzzles` · [December 2026 catalog](../README.md)
