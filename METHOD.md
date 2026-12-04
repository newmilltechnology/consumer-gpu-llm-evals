# Method

## Hardware and software

- One desktop: NVIDIA RTX 5070 Ti 16 GB, AMD Ryzen 9 9950X, 192 GB DDR5, Windows 11 Pro build 26300.
- NVIDIA driver 610.88. CUDA toolkit 13.4.
- Engines: llama.cpp b11435 (`llama-server`, commit 43fe9c642, the official Windows CUDA 13.4 release) for the Qwen3.5 models; Strata 0.2.10 (engine build 0.1.56) for Qwen3.8-Flash-Next.
- Versions were read on 2026-12-03, just after the runs (27 November to 1 December 2026).
- One model loaded at a time, one request at a time (`--parallel 1`).

## Models and settings

| Model | File | Engine | Context | Sampling | Output limits |
|---|---|---|---|---|---|
| Qwen3.8-Flash-Next | Unsloth UD-IQ4_XS GGUF | Strata | 262,144 | temperature 1.0, top_p 0.95, top_k 20, min_p 0, presence penalty 0 | up to 65,536 tokens per answer |
| Qwen3.5-9B | Q8_0 GGUF | llama.cpp b11435 | 262,144 | temperature 1.0, top_p 0.95, top_k 20, min_p 0, presence penalty 1.5, thinking on | thinking capped at 32,768 tokens; up to 65,536 tokens per answer |
| Qwen3.5-2B | Q8_0 GGUF | llama.cpp b11435 | 262,144 | same as 9B | same as 9B |
| Qwen3.5-0.8B | Q8_0 GGUF | llama.cpp b11435 | 262,144 | same as 9B | same as 9B |

llama.cpp flags for the Qwen3.5 models: `--fit off --n-gpu-layers 99 -c 262144 --parallel 1 -b 4096 -ub 1024 -fa on -t 16 --jinja --reasoning-budget 32768`. The runner asks for up to 65,536 tokens per answer, and the answers that hit the limit stopped at 65,536.

When thinking reaches the 32,768-token cap, llama.cpp inserts a short message telling the model to stop thinking and answer.

Sampling follows each model's card. Thinking text is never stored or scored; only the final answer is.

## GPQA Diamond

- All 198 questions.
- The four options are shuffled once with a fixed seed, so the right letter is spread roughly evenly across A to D (44 to 54 per letter). The same order is used for every model.
- Zero-shot. The model is asked to end with one line, `FINAL ANSWER: <letter>`. The last such line counts. No line means wrong.
- Range: 95% bootstrap interval (10,000 resamples, seed 0).

## LiveCodeBench v6

- Our source is LiveCodeBench's `test6.jsonl`, the 175 problems added in release v6, dated 2025-01-04 to 2025-04-06. We use a fixed-seed sample of 100 (seed 20261127), in proportion to difficulty: 25 easy, 30 medium, 45 hard. The ids are in `data/livecodebench_v6_per_problem.csv`.
- One answer per problem. A problem counts only when every public and hidden test passes, with 10 seconds per test.
- Makers usually average several attempts per problem. With one attempt our figure is noisier, about ±10 points at 100 problems.

## Speed

- Prompts of about 2,500, 20,000 and 77,000 tokens (3, 3 and 2 prompts), each asking for 1,024 tokens of output, all with the model loaded at 262,144 context.
- Reading speed = prompt tokens ÷ time to first token. Writing speed = output tokens ÷ time after the first token.
- The first request after the model loads is left out of the medians, since it can include warm-up.
- GPU power and memory are read with `nvidia-smi` once a second; the tables give the median power and the highest memory seen.
- Speed is from one session per model, so treat small differences as noise.

## Known limits

- One run per model. Ranges cover question sampling, not run-to-run variation.
- Quantized files, not the full-precision weights the makers report on.
- Answers cut off at the length limit count as wrong. The count per model is in `data/scores.csv`.
- Qwen3.5-9B at 262K context used nearly all of the card's memory and was far slower than expected, in two separate runs. Its speed is reported as measured, with that note.
