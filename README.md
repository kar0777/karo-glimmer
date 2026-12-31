# Karo Glimmer 30B

<img src="assets/hero.webp" alt="Memory map of a 6 GB budget, one square per MiB: weights 4872, correction 92, vision 373, context and buffers 798, free 9" width="100%">

**Muse Glimmer 1.5 30B with vision, squeezed into 6 GB and built for 8 GB cards.**
Weights, vision, the token table and a 200,000-token context all stay in video memory. No layers are offloaded to RAM or disk, and no language or token was cut out.

| 5.1 GB | 6135 MiB | about 30 tokens/s | 601 / 706 |
|:---:|:---:|:---:|:---:|
| model file, INT4 is 15.7 GB | video memory with 200k context and vision | writing speed on a GTX 1080, Windows 11 | tasks solved, INT4 solves 656 |

## Download and run

Windows 10 or 11, a video card with 8 GB and about 6.1 GB of it free, 6 GB of disk space. **Checked on a GeForce GTX 1080 only**; Radeon and Intel cards are not checked yet.

1. Download the folder [`windows`](https://huggingface.co/Karo-Gore/Muse-Glimmer-1.5-30B-6GB-GGUF/tree/main/windows) (5.7 GB) and keep its files together:
   `hf download Karo-Gore/Muse-Glimmer-1.5-30B-6GB-GGUF --include "windows/*" --local-dir karo-glimmer`
2. Run `tune.bat` once. It finds the fastest settings for your card in a few minutes.
3. Run `start-32k.bat` (or `start-200k.bat`) and open http://127.0.0.1:8080.

`test.bat` checks speed, memory, a picture and a long text on your card and writes `result.txt`. Reports from other cards are welcome.

- The model works only with the programs in this folder. **Ordinary llama.cpp, Ollama and LM Studio cannot open it**, because the weights are in a format of their own.
- The programs are a modified llama.cpp, given as ready files without their source. They are not signed, so Windows may warn at the first start; the checksums are in `SHA256.txt`.
- The server listens only on your own computer and sends nothing anywhere.

## On a real 8 GB card

<img src="assets/gtx1080.png" alt="GTX 1080, Windows 11: writing speed 30.1 to 33.4 tokens per second, 51.8 when editing a file, check questions correct, peak video memory of the model 6135 MiB" width="100%">

A GeForce GTX 1080 from 2016, Windows 11, 200,000-token window, pictures on. Six simple check questions, all answered correctly. This shows that the package works, the 706 tasks below show how good it is.

- **Memory:** 6135 MiB at the peak, under the 6 GB goal (6144). Windows also counted 129 MiB of shared system memory for the program.
- **Writing:** 30 to 33 tokens per second. Files that are edited go faster (52), because repeated passages are guessed ahead.
- **Reading:** 138 tokens per second on a 7,500-token text with a warm card in this run, 174 in an earlier run of the same model. Filling the whole 200k window still takes 20 minutes or more.

## What you give up

<img src="assets/tasks.png" alt="Tasks solved by kind, version 13 against the official INT4" width="100%">

The file is a third of the size of INT4, and it shows in some places:

- **Knowledge** is the biggest gap: 208 of 281 questions against 244 for INT4.
- **Facts deep inside very long texts:** 32 % found against 73 % for INT4 (version 7, 280 questions). The 200k window runs, but do not rely on it for exact lookups.

Got 16 GB of video memory or more? Use the official INT4, it is better.

Method and full table: [RESULTS.md](RESULTS.md)

## Log

| | Tasks | |
|---|---:|---|
| **v13**, 31 Dec 2026 | 601 of 706 | New weights for a part of the model: 23 more of the same 706 tasks than v12.2 (578), outputs 7 % closer to the original, answers 15 % shorter. Same size and speed |
| **v12.2**, 30 Dec 2026 | 735 of 892 | Same weights as v11b, new runtime: writing 17 → 30, reading 51 → 164 tokens per second on a GTX 1080, under 6 GB on Windows |
| **v11b**, 29 Dec 2026 | not measured | v11 tuned further: outputs 2 % closer to the original, same size. First run on a GTX 1080 |
| **v11**, 29 Dec 2026 | partial test: 321 of 398 | Outputs 5 % closer to the original, same size. In tasks about equal to v10 (316 to 324 of the same 398) |
| **v10**, 28 Dec 2026 | 718 of 892 | Competition math 106 → 122 of 140 |
| **v7**, Dec 2026 | 700 of 892 | First complete package inside 6 GB |

## Next

- [x] 200k context and vision inside 6 GB
- [x] GeForce GTX 1080 under Windows
- [x] Under 6144 MiB on Windows too
- [ ] Radeon under Windows with the current version
- [x] Weights and program ready to download (Windows)
- [ ] Linux
- [ ] Closer to INT4 at the same size
- [x] Faster decoding
- [ ] KaroX running fully on this model

## Who makes this

The author of [KaroX](https://github.com/kar0777/KaroX), an open-source coding agent for the terminal. KaroX talks to local models, so running it on Karo Glimmer is on the list to test.

## License

Apache 2.0, like the original [Muse Glimmer 1.5 30B](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B). Changes: weights quantized to a custom low-bit format and calibrated against the original model. Independent community project, not affiliated with or endorsed by the authors of the original.
