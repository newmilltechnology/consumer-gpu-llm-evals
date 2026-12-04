# consumer-gpu-llm-evals

How well and how fast local LLMs run on consumer GPUs: GPQA Diamond and LiveCodeBench v6 scores with 95% ranges, plus speed, VRAM and power, and the exact settings used.

Every number here was measured on one desktop with a single 16 GB graphics card, using the model files anyone can download. Nothing was run in the cloud.

## Results so far (December 2026)

| Model (quant, engine) | GPQA Diamond | LiveCodeBench v6 | Writing speed | Fits in 16 GB at 262K context? |
|---|---|---|---|---|
| Qwen3.8-Flash-Next (UD-IQ4_XS, Strata) | **89.4%** (84.8–93.4) | **88%** (81–94) | 67–71 tok/s | Yes, 15.1 GB used |
| Qwen3.5-9B (Q8_0, llama.cpp) | **79.8%** (74.2–84.8) | **48%** (38–58) | 12–45 tok/s (see note) | Barely: 15.7 GB used, and it slows sharply |
| Qwen3.5-2B (Q8_0, llama.cpp) | **54.5%** (47.5–61.6) | **22%** (14–30) | 194–252 tok/s | Yes, 6.5 GB used |
| Qwen3.5-0.8B (Q8_0, llama.cpp) | **15.2%** (10.1–20.2) | **12%** (6–19) | 268–384 tok/s | Yes, 6.0 GB used |

The range in brackets is a 95% bootstrap interval. With 198 GPQA questions and 100 coding problems, two models whose ranges overlap may not really differ.

The 9B is the odd one out. At 262K context the Q8_0 file plus its context cache uses 15.5 to 15.7 GB, and it runs far slower than a 9B model should: 37 to 45 tok/s on a short prompt, down to 12 to 16 tok/s on a 77K one, with a 6-minute wait before the first token. Two separate runs agree. We think part of it spills out of GPU memory, but haven't confirmed it. A smaller context or a smaller quant should fit; we haven't measured that yet. Its accuracy scores are unaffected.

Writing speed is the spread of medians across prompt lengths of about 2.5K, 20K and 77K tokens. Full speed table: [results/speed.md](results/speed.md).

### Against the makers' published numbers

| Model | GPQA Diamond: ours / published | LiveCodeBench v6: ours / published |
|---|---|---|
| Qwen3.8-Flash-Next | 89.4 / 91.7 | 88 / 91.9 |
| Qwen3.5-9B | 79.8 / 81.7 | 48 / 65.6 |
| Qwen3.5-2B | 54.5 / none found | 22 / none found |
| Qwen3.5-0.8B | 15.2 / 11.9 | 12 / none found |

Published figures are from each model's Hugging Face card, at full precision with settings not stated. Ours are quantized files on a home GPU.

Every published figure falls inside our range except one: Qwen3.5-9B on LiveCodeBench, where we measured 48 against 65.6. We haven't found the cause yet. Two things that may explain part of it: our run capped thinking at 32,768 tokens and answers at 65,536 (8 answers hit that), and Qwen doesn't state which LiveCodeBench date window it used (ours is January to April 2025). See [results/accuracy.md](results/accuracy.md).

### Everyday tasks (our own private test set)

Four sections of 40 problems each. Problems stay private so the test stays fair for later models; only scores are published. Correct out of 40, with 95% range:

| Model | Long reading | Instruction following | Tool calling | Conversation |
|---|---|---|---|---|
| Qwen3.8-Flash-Next UD-IQ4_XS | 26 (20–32) | 38 (35–40) | 25 (19–31) | 23 (17–29) |
| Qwen3.5-9B Q8_0 | 15 (9–21) | 21 (15–27) | 19 (13–25) | 22 (16–28) |
| Qwen3.5-2B Q8_0 | 0 (0–0) | 13 (7–19) | 12 (7–18) | 15 (9–21) |
| Qwen3.5-0.8B Q8_0 | 0 (0–0) | 1 (0–3) | 3 (0–7) | 6 (2–11) |

Each section runs from easy to very hard, with the hardest problems built to challenge frontier cloud models. What each section tests: [results/everyday.md](results/everyday.md).

## The machine

- GPU: NVIDIA RTX 5070 Ti, 16 GB
- CPU: AMD Ryzen 9 9950X
- RAM: 192 GB DDR5
- OS: Windows 11 Pro (build 26300)
- NVIDIA driver 610.88
- Engines: llama.cpp b11435 (official Windows CUDA 13.4 build); Strata 0.2.10 (engine build 0.1.56)

## How it was measured

- **GPQA Diamond:** all 198 questions, zero-shot, options shuffled once with a fixed seed, one final letter, scored right or wrong.
- **LiveCodeBench v6:** a fixed-seed sample of 100 of the 175 problems added in release v6 (2025-01-04 to 2025-04-06) (25 easy, 30 medium, 45 hard). A problem counts only if every public and hidden test passes, 10 seconds per test. One attempt per problem.
- **Sampling:** each model's own recommended settings from its model card. One run per model.
- **Speed:** 8 prompts at about 2.5K, 20K and 77K tokens, each asking for 1,024 tokens, with the model loaded at 262,144 context. The first request after loading is left out; the rest are reported as median and range. GPU power and memory are sampled once a second with nvidia-smi.

Details, exact settings per model and caveats: [METHOD.md](METHOD.md).

## Data

- [data/scores.csv](data/scores.csv): every score with its range and how many answers hit the length cap.
- [data/livecodebench_v6_per_problem.csv](data/livecodebench_v6_per_problem.csv): pass or fail per model for each LiveCodeBench question id.
- [data/speed.csv](data/speed.csv): speed, memory and power per prompt length.
- [data/everyday_scores.csv](data/everyday_scores.csv): everyday-task scores per section and difficulty tier.

GPQA questions and per-question answers are not published here. The GPQA authors ask that the questions not appear in plain text online, so they stay out of training data.

## Coming next

More models on the same hardware, added as their runs finish.

## Who made this

[New Mill Technology](https://github.com/newmilltechnology). We also maintain a Windows build of the Avalon inference engine: [newmilltechnology/Avalon](https://github.com/newmilltechnology/Avalon).

## Licence

Results, data and docs: [CC BY 4.0](LICENSE-DATA.md), credit New Mill Technology. Code: [MIT](LICENSE).
