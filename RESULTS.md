# How the numbers were measured

**Task test.** 892 fixed tasks: GSM8K 60, MATH-500 levels 3 to 5 140, MGSM Russian 100, HumanEval 164, MMLU-Pro 308 (22 per subject), IFEval 120. Same prompts for every model. This project: sampled answers, thinking stopped at 3000 tokens. INT4: greedy, thinking not stopped, so that comparison is not exact. The thinking part is not graded. The test tasks were not used to make the model: calibration questions come from public training sets of similar kinds (for example the training part of MATH), and every question sharing eight words in a row with a test task was removed.

Version 15 has been run on 705 of the 892 tasks so far, all models on the same ones:

| Kind | v15 | v13 | v12.2 | Official INT4 | Tasks |
|---|---:|---:|---:|---:|---:|
| GSM8K | 53 | 53 | 51 | 54 | 55 |
| MGSM Russian | 82 | 83 | 82 | 84 | 88 |
| IFEval | 95 | 94 | 92 | 97 | 103 |
| HumanEval | 136 | 131 | 133 | 141 | 143 |
| MATH-500 | 31 | 32 | 31 | 36 | 36 |
| MMLU-Pro | 213 | 207 | 188 | 243 | 280 |
| **Total** | **610** | **600** | **577** | **655** | **705** |

Against v13, v15 won 39 tasks and lost 29 (p = 0.28, can be chance); against v12.2 it won 61 and lost 28 (p = 0.001). The tasks were run on an earlier build of these weights, before the new vision file. After it about 2 % of the weights were changed, which brought the outputs 2 % closer to the original (KL divergence 0.240 to 0.235); the tasks were not run again.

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

**Pictures.** 296 questions with one picture each (reading text, tables, charts, counting) from public data sets, temperature 0, GTX 1080, all with the same text model. Vision file of this version (291 MiB): 186 right. Official INT4 vision file (1041 MiB): 185. The differences are within chance. The vision file was calibrated on 320 other pictures; one of them turned out to be a recoloured version of a table of one question.

**Long texts.** Finding facts in ten texts of about 110k tokens; on the seven texts tested with the package of v7: 89 of 280 (32 %), official INT4 205 of 280 (73 %).

**Memory.** Read from the driver on a Tesla T4 (Linux) after a picture, context window 200,000 tokens.

**Speed.** Tesla T4, Vulkan, server with a 200k window, short text, no pictures: 13.3 to 13.6 tokens per second.

## GeForce GTX 1080, Windows 11

Version 15, 2 January 2027, driver 582.78, test.bat of the release files, context window 200,000: started in 33 s, all six answers correct (math, code, Russian, editing, picture, long text), peak 6121 MiB dedicated, 105 MiB shared. Another program used the card during a part of this run, so its speeds (27.6 to 28.0 tokens/s in the first answers, far lower in the disturbed ones) are not a measurement. The speeds below are from version 14, which was not published and has the same text weights.

Version 14, 1 January 2027, driver 582.78, context window 200,000, one run of the release files.

| Question | Read, tokens | Reading, tokens/s | Written, tokens | Writing, tokens/s | Answer |
|---|---:|---:|---:|---:|---|
| Math (first question) | 155 | 145.0 | 218 | 27.23 | correct |
| Math | 33 | 92.4 | 325 | 31.63 | correct |
| Code | 25 | 75.8 | 497 | 30.05 | correct |
| Russian | 15 | 61.1 | 123 | 29.40 | correct |
| Editing a file | 116 | 152.1 | 463 | 50.86 | correct |
| Picture | 1013 | 115.6 | 314 | 28.77 | correct |
| Long text | 7531 | 170.1 | 427 | 27.10 | correct |

Two earlier runs, with other programs busy on the PC, read the long text at only 40 and 47 tokens/s; three runs in a row after that gave 171 to 174.

Peak video memory of the program as counted by Windows: 6128 MiB dedicated, 107 MiB shared.

### Before: version 13

31 December 2026, one run: writing 28.6 to 33.4 tokens/s, editing 51.8, long text read at 137.9 (173.6 in an earlier run), peak 6135 MiB.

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
