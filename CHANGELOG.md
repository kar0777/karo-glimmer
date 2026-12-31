# Changelog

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
