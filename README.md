# Karo Glimmer 30B

<img src="assets/hero.webp" alt="Memory map of a 6 GB budget, one square per MiB: weights 4872, correction 92, vision 373, context and buffers 792, free 15" width="100%">

**Muse Glimmer 1.5 30B with vision, squeezed into 6 GB and built for 8 GB cards.**
Weights, vision, the token table and a 200,000-token context all stay in video memory. No layers are offloaded to RAM or disk, and no language or token was cut out.

| 5.1 GB | 6129 MiB | up to 17 tokens/s | 718 / 892 |
|:---:|:---:|:---:|:---:|
| model file, INT4 is 15.7 GB | video memory with 200k context and vision, Tesla T4 | writing speed on a GTX 1080, Windows 11 | tasks solved (v10), INT4 solves 833 |

> **Not released yet.** Results come first. Weights and the source of the runtime follow after tests on consumer cards.

## On a real 8 GB card

<img src="assets/gtx1080.png" alt="GTX 1080, Windows 11: writing speed 14.8 to 17.0 tokens per second, five of five check questions correct, peak video memory of the model 6168 MiB" width="100%">

A GeForce GTX 1080 from 2016, Windows 11, 200,000-token window, pictures on. Five simple check questions, all answered correctly. This shows that the package works, the 892 tasks below show how good it is.

- **Memory:** 6168 MiB at the peak, 24 MiB over the 6 GB goal (6144). The Tesla T4 stays under it with 6129. Windows also counted 462 MiB of shared system memory for the program.
- **Reading is slow:** 51 tokens per second on a 7,500-token text. Filling the whole 200k window would take over an hour.

## What you give up

<img src="assets/tasks.png" alt="Tasks solved by kind, version 10 against the official INT4" width="100%">

The file is a third of the size of INT4, and it shows in some places:

- **Knowledge** is the biggest gap: 198 of 308 questions against 265 for INT4.
- **Facts deep inside very long texts:** 32 % found against 73 % for INT4 (version 7, 280 questions). The 200k window runs, but do not rely on it for exact lookups.
- **Speed:** 15 to 17 tokens per second on a GTX 1080, 13 to 14 on a Tesla T4, both through Vulkan.

Got 16 GB of video memory or more? Use the official INT4, it is better.

Method and full table: [RESULTS.md](RESULTS.md)

## Log

| | Tasks | |
|---|---:|---|
| **v11b**, 29 Dec 2026 | not measured | v11 tuned further: outputs 2 % closer to the original, same size. First run on a GTX 1080 |
| **v11**, 29 Dec 2026 | partial test: 321 of 398 | Outputs 5 % closer to the original, same size. In tasks about equal to v10 (316 to 324 of the same 398) |
| **v10**, 28 Dec 2026 | 718 of 892 | Competition math 106 → 122 of 140 |
| **v7**, Dec 2026 | 700 of 892 | First complete package inside 6 GB |

## Next

- [x] 200k context and vision inside 6 GB
- [x] GeForce GTX 1080 under Windows
- [ ] Under 6144 MiB on Windows too
- [ ] Radeon under Windows with the current version
- [ ] Runtime source, then the weights
- [ ] Closer to INT4 at the same size
- [ ] Faster decoding
- [ ] KaroX running fully on this model

## Who makes this

The author of [KaroX](https://github.com/kar0777/KaroX), an open-source coding agent for the terminal. KaroX talks to local models, so running it on Karo Glimmer is on the list to test.

## License

Apache 2.0, like the original [Muse Glimmer 1.5 30B](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B). Changes: weights quantized to a custom low-bit format and calibrated against the original model. Independent community project, not affiliated with or endorsed by the authors of the original.
