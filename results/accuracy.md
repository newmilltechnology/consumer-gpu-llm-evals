# Accuracy

All runs on one RTX 5070 Ti 16 GB. Settings per model are in [../METHOD.md](../METHOD.md). Ranges are 95% bootstrap intervals.

## GPQA Diamond (198 questions)

| Model | Correct | Score | 95% range | Published | Answers cut at length limit |
|---|---|---|---|---|---|
| Qwen3.8-Flash-Next UD-IQ4_XS | 177 | 89.4% | 84.8–93.4 | 91.7 | 0 |
| Qwen3.5-9B Q8_0 | 158 | 79.8% | 74.2–84.8 | 81.7 | 2 |
| Qwen3.5-2B Q8_0 | 108 | 54.5% | 47.5–61.6 | none found | 4 |
| Qwen3.5-0.8B Q8_0 | 30 | 15.2% | 10.1–20.2 | 11.9 | 3 |

Random guessing scores 25%. 57 of the 0.8B's 198 answers never gave a final letter, and those count as wrong.

## LiveCodeBench v6 (100 problems: 25 easy, 30 medium, 45 hard)

| Model | Solved | Score | 95% range | Published | Answers cut at length limit |
|---|---|---|---|---|---|
| Qwen3.8-Flash-Next UD-IQ4_XS | 88 | 88% | 81–94 | 91.9 | 0 |
| Qwen3.5-9B Q8_0 | 48 | 48% | 38–58 | 65.6 | 8 |
| Qwen3.5-2B Q8_0 | 22 | 22% | 14–30 | none found | 26 |
| Qwen3.5-0.8B Q8_0 | 12 | 12% | 6–19 | none found | 19 |

Pass or fail for each problem id: [../data/livecodebench_v6_per_problem.csv](../data/livecodebench_v6_per_problem.csv).

## Where the published numbers come from

Each model's Hugging Face model card (Qwen), read 2026-11-27. The cards don't state sampling settings or, for LiveCodeBench, the date window. They report full-precision weights; we ran quantized files.

## Open question: Qwen3.5-9B on LiveCodeBench

We measured 48% (38–58). Qwen reports 65.6. That gap is larger than our range explains. Not yet checked:

- Our run capped thinking at 32,768 tokens and answers at 65,536. 8 answers hit the 65,536 limit.
- Qwen's LiveCodeBench date window isn't stated; ours is January to April 2025.
- Our rule is strict: every hidden test must pass within 10 seconds.
- Q8_0 rather than full precision.

We'll update this page when we know more.
