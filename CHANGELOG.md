# Changelog

## v15, 2 January 2027
- New vision file: 291 MiB (v13: 373, INT4: 1041), made in a new way. Of 296 questions about tables, charts, text in pictures and counting it answers 186; the same text model with the vision file of INT4 answers 185. The difference to INT4 is chance. In the probabilities of the answers INT4 is still closer to the original.
- Everything listed under v14, which was not published: outputs about 21 % closer to the original than v13, 610 of 705 tasks.
- 6121 MiB at the peak on a GTX 1080 (v13: 6135).
- The model needs the new programs. The programs of v13 cannot read it.

## v14, 1 January 2027 (not published)
- Outputs about 21 % closer to the original model than v13 (KL divergence 0.235 against 0.299, v12.2: 0.321; 24 text windows).
- 610 of 705 tasks; on the same ones v13 solved 600, v12.2 577, official INT4 655. Against v13 it won 39 and lost 29 (p = 0.28, can be chance), against v12.2 it won 61 and lost 28 (p = 0.001). The tasks were run on the last build before the release, see RESULTS.md.
- Fewer answers run into the thinking limit: 27 of 705 (v13: 33, v12.2: 59).
- The correction file, the vision file and the context are smaller (24, 301 and 589 MiB instead of 92, 373 and 658), the place went to the weights.
- 6128 MiB at the peak on a GTX 1080 (v13: 6135). Writing as fast as before, very long chats read about 7 % slower.
- The model needs the new programs. The programs of v13 cannot read it.

## v13, 31 December 2026
- New weights for a part of the model, same file size. On the same 706 tasks: 601 solved, v12.2 578, official INT4 656. Against v12.2 it won 59 tasks and lost 36 (p = 0.02).
- Outputs about 7 % closer to the original model (KL divergence 0.299 against 0.321, 24 text windows).
- Answers are about 15 % shorter, and fewer of them run into the thinking limit (33 of 706, v12.2: 59).
- By kind against v12.2: professional knowledge +19, following instructions +2, grade-school math +2, competition math +1, math in Russian +1, code -2.
- The model needs the new programs. The programs of v12.2 cannot read it.

## Release, 31 December 2026
- The weights and the Windows programs of v12.2 can be downloaded from [Hugging Face](https://huggingface.co/Karo-Gore/Muse-Glimmer-1.5-30B-6GB-GGUF).

## v12.2, 30 December 2026
- New runtime for the weights of v11b. On a GeForce GTX 1080 with a 200k window: writing 27 to 32 tokens per second (was 15 to 17), reading 164 on a long text (was 51).
- 6134 MiB at the peak under Windows (was 6168), below the goal of 6144.
- 735 of 892 tasks (v10: 718), measured on the GTX 1080. The difference is not statistically certain (p = 0.15).

## v11b, 29 December 2026
- v11 tuned further: output distance to the original about 2 % lower, same file size. The tasks are not measured for it.
- First run on a GeForce GTX 1080 under Windows 11: 15 to 17 tokens per second, 6168 MiB at the peak.

## v11, 29 December 2026
- Output distance to the original model about 5 % lower than v10, same file size.
- Partial test on 398 tasks: 321 solved; v10 316 to 324, official INT4 370. No visible difference to v10 yet.
- 200k context with vision: 6129 MiB on a Tesla T4.

## v10, 28 December 2026
- 718 of 892 tasks (v7: 700). Gain mostly in math: 122 of 140 against 106.

## v7, December 2026
- First complete package inside 6 GB. 700 of 892 tasks.
