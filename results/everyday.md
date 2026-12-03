# Everyday tasks (private test set)

Four sections of 40 problems each, written by us for this project. The problems, answer keys and model answers stay private, so the test stays fair for models we run later and can't leak into training data. Only scores are published.

| Section | What it tests |
|---|---|
| Long reading | Combine facts that sit far apart in a long document. 30 problems at about 8K tokens and 10 at about 32K. |
| Instruction following | Write answers that follow exact, checkable rules. |
| Tool calling | Pick the right tools and arguments, in the right order, or none. |
| Conversation | Keep track of rules and facts across many turns with a scripted user. |

Each section has four difficulty tiers of 10 problems, from easy to very hard. The hardest tier was built to challenge frontier cloud models, so a score here is not "the share of everyday tasks the model gets right". Scoring is automatic: every answer is checked by a program, not judged by another model.

## Scores (correct out of 40, with 95% range)

| Model | Long reading | Instruction following | Tool calling | Conversation |
|---|---|---|---|---|
| Qwen3.8-Flash-Next UD-IQ4_XS | 26 (20–32) | 38 (35–40) | 25 (19–31) | 23 (17–29) |
| Qwen3.5-9B Q8_0 | 15 (9–21) | 21 (15–27) | 19 (13–25) | 22 (16–28) |
| Qwen3.5-2B Q8_0 | 0 (0–0) | 13 (7–19) | 12 (7–18) | 15 (9–21) |
| Qwen3.5-0.8B Q8_0 | 0 (0–0) | 1 (0–3) | 3 (0–7) | 6 (2–11) |

Per-tier counts: [../data/everyday_scores.csv](../data/everyday_scores.csv).

Settings are the same as for the public benchmarks ([../METHOD.md](../METHOD.md)). For Qwen3.8, the 9B and the 2B these sections came from an earlier run on the same machine with the same sampling settings; the problems are identical.
