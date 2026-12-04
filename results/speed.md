# Speed, memory and power

One RTX 5070 Ti 16 GB, each model loaded at 262,144 context, one request at a time. Each prompt asks for 1,024 tokens. Figures are medians of the warm requests (the first request after loading is left out), with the range in brackets. Method: [../METHOD.md](../METHOD.md).

## Writing speed (tokens per second)

| Model | ~2.5K prompt | ~20K prompt | ~77K prompt |
|---|---|---|---|
| Qwen3.8-Flash-Next UD-IQ4_XS (Strata) | 71.2 (69.7–72.7) | 66.9 (65.7–70.8) | 67.0 (64.2–69.8) |
| Qwen3.5-2B Q8_0 (llama.cpp) | 252.1 (252.0–252.2) | 234.9 (233.8–235.6) | 193.8 (193.5–194.0) |
| Qwen3.5-0.8B Q8_0 (llama.cpp) | 383.7 (377.1–390.3) | 343.7 (343.4–356.0) | 268.0 (267.9–268.1) |

## Reading speed (prompt tokens per second) and wait for the first token

| Model | ~2.5K prompt | ~20K prompt | ~77K prompt |
|---|---|---|---|
| Qwen3.8-Flash-Next UD-IQ4_XS | 2,114 tok/s, 1.2 s | 3,502 tok/s, 5.7 s | 3,642 tok/s, 21.2 s |
| Qwen3.5-2B Q8_0 | 14,781 tok/s, 0.2 s | 17,817 tok/s, 1.1 s | 14,476 tok/s, 5.3 s |
| Qwen3.5-0.8B Q8_0 | 19,158 tok/s, 0.1 s | 24,749 tok/s, 0.8 s | 18,525 tok/s, 4.2 s |

## Memory and power

| Model | Highest GPU memory used | GPU power, median (~2.5K / ~20K / ~77K) |
|---|---|---|
| Qwen3.8-Flash-Next UD-IQ4_XS | 15,453 MiB | 148 / 171 / 201 W |
| Qwen3.5-2B Q8_0 | 6,608 MiB | 179 / 191 / 231 W |
| Qwen3.5-0.8B Q8_0 | 6,123 MiB | 150 / 175 / 224 W |

Samples per figure: 2 at ~2.5K, 3 at ~20K, 2 at ~77K. Raw figures: [../data/speed.csv](../data/speed.csv).

## Qwen3.5-9B Q8_0 at 262K context: doesn't fit well

Same settings as above, two separate runs (28 November and 3 December 2026):

| | ~2.5K prompt | ~20K prompt | ~77K prompt |
|---|---|---|---|
| Writing, 28 Nov | 45.2 (45.2–45.3) | 31.8 (31.8–31.8) | 16.1 (16.1–16.1) |
| Writing, 3 Dec | 37.3 (37.1–37.5) | 26.4 (26.4–26.5) | 12.5 (12.1–12.8) |
| Reading, 28 Nov | 360 tok/s, 7.0 s | 313 tok/s, 63 s | 208 tok/s, 372 s |
| Reading, 3 Dec | 393 tok/s, 6.4 s | 330 tok/s, 60 s | 206 tok/s, 374 s |
| GPU memory, highest | 15,500–15,537 MiB | 15,524–15,544 MiB | 15,521–15,704 MiB |
| GPU power, median | 118–124 W | 88 W | 74 W |

Reading speed here is a few hundred tokens per second, against thousands for the other models, and GPU power falls as the prompt grows. Both point to the GPU waiting on memory rather than working. We think the 262K context cache pushes part of the model out of GPU memory, but haven't confirmed it. A run at a smaller context or with a smaller quant should show what the 9B does when it fits; we haven't measured that yet.
