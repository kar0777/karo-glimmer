# How the numbers were measured

**Task test.** 892 fixed tasks: GSM8K 60, MATH-500 levels 3 to 5 140, MGSM Russian 100, HumanEval 164, MMLU-Pro 308 (22 per subject), IFEval 120. Same prompts for every model. This project: sampled answers, thinking stopped at 3000 tokens. INT4: greedy, thinking not stopped, so that comparison is not exact. The thinking part is not graded. The test tasks were not used to make the model: calibration questions come from public training sets of similar kinds (for example the training part of MATH), and every question sharing eight words in a row with a test task was removed.

Version 13 has been run on 706 of the 892 tasks so far, all models on the same ones:

| Kind | v13 | v12.2 | Official INT4 | Tasks |
|---|---:|---:|---:|---:|
| GSM8K | 53 | 51 | 54 | 55 |
| MGSM Russian | 83 | 82 | 84 | 88 |
| IFEval | 94 | 92 | 97 | 103 |
| HumanEval | 131 | 133 | 141 | 143 |
| MATH-500 | 32 | 31 | 36 | 36 |
| MMLU-Pro | 208 | 189 | 244 | 281 |
| **Total** | **601** | **578** | **656** | **706** |

Against v12.2, v13 won 59 tasks and lost 36 (p = 0.02).

All 892 tasks:

| Kind | v12.2 | Official INT4 | Tasks |
|---|---:|---:|---:|
| GSM8K | 56 | 58 | 60 |
| MGSM Russian | 92 | 94 | 100 |
| IFEval | 108 | 114 | 120 |
| HumanEval | 151 | 162 | 164 |
| MATH-500 | 124 | 140 | 140 |
| MMLU-Pro | 204 | 265 | 308 |
| **Total** | **735** | **833** | **892** |

Answers are sampled, so one run has a random error. v10 solved 718 and v7 700; v12.2 against v10 is not statistically certain (p = 0.15), against v7 it is (p = 0.006). v12.2 ran with the compressed context cache of the package, v10 and v7 with an uncompressed one.

**Long texts.** Finding facts in ten texts of about 110k tokens; on the seven texts tested with the package of v7: 89 of 280 (32 %), official INT4 205 of 280 (73 %).

**Memory.** Read from the driver on a Tesla T4 (Linux) after a picture, context window 200,000 tokens.

**Speed.** Tesla T4, Vulkan, server with a 200k window, short text, no pictures: 13.3 to 13.6 tokens per second.

## GeForce GTX 1080, Windows 11

Version 13, 31 December 2026, driver 582.78, context window 200,000, one run of the published files.

| Question | Read, tokens | Reading, tokens/s | Written, tokens | Writing, tokens/s | Answer |
|---|---:|---:|---:|---:|---|
| Math (first question) | 155 | 139.0 | 226 | 28.61 | correct |
| Math | 33 | 92.0 | 339 | 33.36 | correct |
| Code | 25 | 78.4 | 531 | 33.01 | correct |
| Russian | 15 | 60.3 | 124 | 30.09 | correct |
| Editing a file | 116 | 150.4 | 419 | 51.75 | correct |
| Picture | 1013 | 86.2 | 520 | 30.31 | correct |
| Long text | 7531 | 137.9 | 1339 | 33.37 | correct |

The card was warm and slowed down in this run. An earlier run of the same model read the long text at 173.6 tokens/s.

Peak video memory of the program as counted by Windows: 6135 MiB dedicated, 129 MiB shared.

### Before: version 12.2

Version 12.2, 30 December 2026, driver 582.78, context window 200,000, one run. The desktop used 937 MiB of video memory before the start.

| Question | Read, tokens | Reading, tokens/s | Written, tokens | Writing, tokens/s | Answer |
|---|---:|---:|---:|---:|---|
| Math (first question, the card prepares its programs) | 178 | 9.7 | 244 | 10.64 | correct |
| Code | 25 | 76.8 | 518 | 31.58 | correct |
| Russian | 15 | 58.7 | 191 | 28.28 | correct |
| Editing a file | 116 | 144.3 | 462 | 46.43 | correct |
| Picture | 1013 | 66.9 | 326 | 28.60 | correct |
| Long text | 7531 | 164.0 | 1527 | 27.17 | correct |

Start: 22 s. Peak video memory of the program as counted by Windows: 6134 MiB dedicated, 127 MiB shared.

### Before: version 11b

Version 11b, 29 December 2026, driver 582.78, context window 200,000, one run. The desktop used 1083 MiB of video memory before the start.

| Question | Read, tokens | Reading, tokens/s | Written, tokens | Writing, tokens/s | Answer |
|---|---:|---:|---:|---:|---|
| Math | 178 | 32.7 | 244 | 14.78 | correct |
| Code | 25 | 22.5 | 465 | 16.96 | correct |
| Russian | 15 | 3.4 | 167 | 16.92 | correct |
| Picture | 511 | 32.2 | 398 | 16.57 | correct |
| Long text | 7531 | 51.1 | 1530 | 15.35 | correct |

Start: 41 s. Peak video memory of the program as counted by Windows: 6168 MiB dedicated, 462 MiB shared.
