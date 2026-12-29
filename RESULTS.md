# How the numbers were measured

**Task test.** 892 fixed tasks: GSM8K 60, MATH-500 levels 3 to 5 140, MGSM Russian 100, HumanEval 164, MMLU-Pro 308 (22 per subject), IFEval 120. Same prompts and same limit of 3000 thinking tokens for every model. The thinking part is not graded. The test tasks were not used to make the model: calibration questions come from public training sets of similar kinds (for example the training part of MATH), and every question sharing eight words in a row with a test task was removed.

| Kind | v10 | Official INT4 | Tasks |
|---|---:|---:|---:|
| GSM8K | 58 | 58 | 60 |
| MGSM Russian | 91 | 94 | 100 |
| IFEval | 105 | 114 | 120 |
| HumanEval | 144 | 162 | 164 |
| MATH-500 | 122 | 140 | 140 |
| MMLU-Pro | 198 | 265 | 308 |
| **Total** | **718** | **833** | **892** |

Answers are sampled, so one run has a random error. The difference between v10 and v7 (+18 tasks) is not statistically certain (p = 0.17). The task test ran with an uncompressed context cache; the package itself uses a compressed one.

**Long texts.** Finding facts in ten texts of about 110k tokens; on the seven texts tested with the package of v7: 89 of 280 (32 %), official INT4 205 of 280 (73 %).

**Memory.** Read from the driver on a Tesla T4 (Linux) after a picture, context window 200,000 tokens.

**Speed.** Tesla T4, Vulkan, server with a 200k window, short text, no pictures: 13.3 to 13.6 tokens per second.

## GeForce GTX 1080, Windows 11

Version 11b, 29 December 2026, driver 582.78, context window 200,000, one run. The desktop used 1083 MiB of video memory before the start.

| Question | Read, tokens | Reading, tokens/s | Written, tokens | Writing, tokens/s | Answer |
|---|---:|---:|---:|---:|---|
| Math | 178 | 32.7 | 244 | 14.78 | correct |
| Code | 25 | 22.5 | 465 | 16.96 | correct |
| Russian | 15 | 3.4 | 167 | 16.92 | correct |
| Picture | 511 | 32.2 | 398 | 16.57 | correct |
| Long text | 7531 | 51.1 | 1530 | 15.35 | correct |

Start: 41 s. Peak video memory of the program as counted by Windows: 6168 MiB dedicated, 462 MiB shared.
