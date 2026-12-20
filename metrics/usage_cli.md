# Coding agent downloads · median day on npm

[Software development](../README.md#software-development) · [Open chart](https://singularity-index.org/?chart=usage_cli) · [Suggest a correction](../CONTRIBUTING.md#correct-a-metric)

| Unit | Reporting period | Source coverage |
| :--- | :--- | :--- |
| Downloads per day | Monthly | Mar 2025 – Nov 2026 |

## Method

For each day, add npm downloads of `@anthropic-ai/claude-code`, `@openai/codex`, and `@google/gemini-cli`. The monthly reading is the median of those daily totals.

Higher smoothed values raise the [headline index](../METHODOLOGY.md#index-components). The first eligible reading is Mar 2025.

## Limitations

The count excludes native installers and other registries. Repeated installs and automated builds can increase downloads without an increase in individual users.

<details>
<summary>Coverage notes</summary>

Claude Code launched on February 24, 2025. February supplies only a partial month for the first package. March is the first complete month, before Codex and Gemini CLI joined.

</details>

## Sources

- [npm downloads API](https://api.npmjs.org/downloads/range/2026-01-01:2026-11-30/@openai%2Fcodex)
- [Supporting reference](https://api.npmjs.org/downloads/range/2026-01-01:2026-11-30/@anthropic-ai%2Fclaude-code)
- [Historical source](https://www.anthropic.com/news/claude-3-7-sonnet)

Metric ID `usage_cli` · [December 2026 catalog](../README.md)
