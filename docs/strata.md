# Strata for Unraid

An Unraid Community Applications template for [Strata](https://github.com/Niko1221/Strata), which runs big AI models on consumer hardware. It keeps what fits on the graphics card and runs the rest from system RAM, so a model much larger than the card still answers at a usable speed. Its models include Qwen4-35B-A3B, Qwen3.8-Flash-Next and its variants, Qwen3.6-35B-A3B, Ornith-1.5-35B-A3B, inclusionAI Ling-3.2-Air, Inkling-2-Mini, Tencent Hy4.1-Flash, NemoChonk-Nano-95B-A7B, Meta Muse-Glimmer 1.5 and DeepSeek-V4.1-Flash-1214. It serves an OpenAI- and Anthropic-compatible API, a chat page and a live monitor.

Strata itself runs on NVIDIA, AMD, Intel and Apple hardware. This template is for **NVIDIA cards (CUDA) only**.

The template runs Strata's official image, `ghcr.io/niko1221/strata:latest-cuda13`. Report template or Unraid problems in this repository's [issues](https://github.com/williamkunz/unraid-templates/issues), and problems with Strata itself to the [Strata project](https://github.com/Niko1221/Strata/issues).

## Install

Search for **Strata** in the Apps tab. Before installing you need:

- the **Nvidia Driver plugin** on driver 580 or newer, and an RTX 20/30/40/50 card. For a GTX 10, P100 or V100, or a driver from 575 to 579, change the Repository tag to `latest-cuda12`.
- 32 GB of RAM or more for most models; more RAM allows a larger, better model ([Strata's model guide](https://github.com/Niko1221/Strata/blob/main/docs/MODELS.md)). Inkling-2-Mini runs on much less; Ling-3.2-Air wants 64 GB or more, Hy4.1-Flash 48 GB or more.
- room for the model on an SSD pool, mapped as a direct pool path (`/mnt/cache/...`), not `/mnt/user`

### Choosing a model

Leave **Model** and **Model family** on their blank first choice and Strata picks one for your server; the log says which and why. To choose yourself, set both. A good start on most servers is Qwen4-35B-A3B (Model family `qwen4-35b-a3b`), sized by graphics card.

The model names are compression levels: how the model's weights are squeezed into fewer bits. RAM in the tables below is the server's total RAM.

#### Reading the model names

A name is built from parts. `UD-Q5_K_XL`, for example, is Unsloth's file (`UD-`) at about 5 bits per weight (`Q5`), in the K-quant format (`_K`), in its largest mix (`_XL`).

| Part | Examples | What it means |
| --- | --- | --- |
| `Q` and a number | `Q2_0`, `UD-Q4_K_XL`, `Q8_0` | Quantized: the weights are stored in fewer bits. The number is roughly the bits per weight. Fewer bits mean a smaller download and less RAM, and lose a little more quality: 2 is small, 8 is almost the full model. |
| `IQ` and a number | `IQ2_XS`, `IQ3_S` | An i-quant: weights are stored as patterns picked from a fixed table, which keeps more quality at very low bit counts but takes more work to compute, so these are slower than a plain format of the same size. |
| `_0` | `Q2_0`, `Q8_0` | The simplest format: one scale for each small block of weights. Fast to compute. |
| `_K` | `UD-Q2_K_XL`, `UD-Q5_K_XL` | A K-quant: blocks are grouped into larger blocks with their own scales, a middle ground between quality and size. |
| `XXS`, `XS`, `S`, `M` | `IQ3_XXS`, `IQ3_S`, `UD-IQ1_M` | Size within the same bit count, from extra small to medium. A larger one keeps a little more precision. |
| `XL` | `UD-Q4_K_XL`, `UD-Q6_K_XL` | Unsloth's largest mix: the most important layers are kept above the name's bit count. |
| `UD-` | `UD-IQ2_XS`, `UD-Q5_K_XL` | Unsloth Dynamic: Unsloth's files, which choose the format layer by layer instead of using one for the whole model. |
| `GSQ-RCO-` | `GSQ-RCO-IQ2_S`, `GSQ-RCO-IQ3_S` | IST Austria DASLab's files: GSQ rounds each tensor to a low-bit type, and RCO chooses the type of every tensor under a size budget. |
| `NVFP4` | `NVFP4` | NVIDIA's 4-bit floating-point format. RTX 50 cards compute it directly; other NVIDIA cards run it at 8-bit precision. |
| `-NVIDIA`, `-QAD` | `NVFP4-NVIDIA`, `NVFP4-QAD` | `-NVIDIA` is NVIDIA's own 4-bit release, converted for Strata. `-QAD` is NVIDIA's model retrained to work well at 4 bits (quantization-aware distillation). |
| `Gyro-S`, `Gyro-M` | | agentionai's Gyro format, which compresses the model's experts in its own way; S is small, M is medium. |

The number is only a guide: `IQ3_S` is about 3.5 bits, and the Coder's `IQ1_M` is stored like `IQ3_S` but with half of the model's experts removed, so it is small for another reason.

#### Sizes by model

**Qwen3.8-Flash-Next**, a larger model for chat, code and tools, for servers with 48 GB of RAM or more. Model family `qwen`:

| Model | What it is | Download | RAM |
| --- | --- | ---: | ---: |
| `Q2_0` | the fastest, good quality | 66 GB | 48 GB |
| `IQ2_XS` | a little better, nearly as fast | 68 GB | 48 GB |
| `IQ3_XXS` | great quality, slower | 76 GB | 60 GB |
| `IQ3_S` | the best quality, matches the full model; the slowest | 84 GB | 64 GB |

**Other versions of Qwen3.8:**

| Model family | Model | What it is | Download | RAM |
| --- | --- | --- | ---: | ---: |
| `swift` | `IQ2_XS`, `IQ3_XXS`, `IQ3_S` (the `qwen` sizes except `Q2_0`) | UkisAI's fine-tune that thinks for less time before it answers | as `qwen` | as `qwen` |
| `coder` | `IQ1_M` | for code only, with half the model removed | 58 GB | 32 GB |
| `gyro` | `Gyro-S` | the least memory, lower quality | 59 GB | about 28 GB of RAM and graphics memory together |
| `gyro` | `Gyro-M` | about `IQ3_XXS` quality in less memory, 16–21% slower than `Q2_0` | 92 GB | about 35 GB together |
| `unsloth` | `UD-IQ1_M` | 1-bit, the smallest Unsloth file | 68 GB | ~49 GB |
| `unsloth` | `UD-Q2_0` | 2-bit | 71 GB | ~51 GB |
| `unsloth` | `UD-IQ2_XS` | 2-bit i-quant | 76 GB | ~56 GB |
| `unsloth` | `UD-Q2_K_XL` | 2-bit with some 3-bit experts | 80 GB | ~59 GB |
| `unsloth` | `UD-IQ3_XXS` | 3-bit i-quant | 84 GB | ~63 GB |
| `unsloth` | `UD-Q3_K_XL` | 3-bit with some 4-bit experts | 90 GB | ~69 GB |
| `unsloth` | `UD-IQ4_XS` | 4-bit, better than `IQ3_S` | 94 GB | 72 GB |
| `unsloth` | `UD-Q4_K_XL` | 4-bit | 111 GB | 88 GB |
| `unsloth` | `UD-Q5_K_XL` | 5-bit, close to `Q8_0` | 158 GB | 108 GB |
| `unsloth` | `UD-Q6_K_XL` | 6-bit | 169 GB | 118 GB |
| `unsloth` | `Q8_0` | 8-bit, the reference quality | 188 GB | 136 GB |
| `nvfp4` | `NVFP4`, `NVFP4-NVIDIA`, `NVFP4-QAD` | NVIDIA's 4-bit format, fastest on RTX 50 cards; `NVFP4` has the best quality of the three | 102–128 GB | 80 GB |

The `unsloth` RAM figures keep the whole model in memory. With less RAM (from 48 GB, for the 1- to 4-bit sizes) they still run, reading part of the model from the SSD, which is much slower. The 1- to 3-bit sizes are Unsloth's files of 11-04; their RAM figures are worked out from Strata's rule (all the experts plus 16 GB), not published by Strata.

Since 0.2.34, a new Qwen3.8 install also downloads the DFlash2 drafter, so **Drafting** `auto` uses it and the model answers one request at a time. To serve several requests at once, set Drafting to `mtp`.

**Qwen4-35B-A3B**, Qwen's newest model (35 billion parameters, 3 billion used per word), added in Strata 0.2.26. Model family `qwen4-35b-a3b`. Strata's own builds are sized by graphics card:

| Model | What it is | Model file | Download with the lookup table | Typical card |
| --- | --- | ---: | ---: | --- |
| `Compact` | the smallest | 15.3 GB | 26.8 GB | a 12 to 16 GB card |
| `Balanced` | the middle build | 24.9 GB | 36.4 GB | a 24 GB card |
| `Ultra` | the best quality | 28.1 GB | 39.6 GB | a card of 32 GB or more |

Every build reads an 11.5 GB lookup table (the PLE table) beside the model; when the RAM allows, Strata takes the better 21.8 GB one instead. On an NVIDIA card smaller than the build, Strata keeps what fits on the card and reads the rest from RAM and the SSD: slower, but it runs. Since 0.2.32, every Qwen4 build runs on Strata's main `strata` engine on NVIDIA cards, and the separate `strata-q4-lite` engine is gone from the NVIDIA image. An installed model moves over by itself at the next start, with nothing downloaded. Strata measured the main engine at up to 4 times faster on Compact when part of the model runs from RAM, and about the same when it fits on the card. The Strata builds go up to 512k of context.

#### Compact and Balanced v3

Since 0.2.30, Compact and Balanced are new, larger files (v3: 15.3 and 24.9 GB). A new install gets v3. An installed v2 file (11.5 or 22.6 GB) is never replaced on its own: it keeps running as before (on the main engine since 0.2.32). To update it, run:

```bash
docker exec Strata strata models update qwen4-35b-a3b-compact
```

(or `qwen4-35b-a3b-balanced`; add `--check` to only see whether an update is offered). It downloads v3 beside the old file, checks it, swaps it in and removes the old file last; if anything fails, v2 keeps working and the download resumes next time. Strata 0.2.31 fixed this update for installs that came from 0.2.29 and makes it bring the newer Qwen4 engine first. Restart the container afterwards. After the update, the first start with **Vision** on sets the picture reader up again (about a minute, nothing downloaded).

Since 0.2.29, ISTA-DASLab's GSQ-RCO files of the model are offered too, and Strata recommends them first where one fits. Each downloads Unsloth's 21.8 GB lookup table beside it (the same file `UD-Q6_K_XL` and `UD-Q8_K_XL` use), and the first start prepares it for the engine. The draft layer is inside the file, so there is no separate download for it.

| Model | What it is | Model file | Extra written at the first start | Typical card |
| --- | --- | ---: | ---: | --- |
| `GSQ-RCO-IQ2_S` | the smallest, 2.75 bits per weight | 13.4 GB | about 15.5 GB | a 16 GB card |
| `GSQ-RCO-IQ3_XXS` | 3.25 bits per weight, a little better | 15.5 GB | about 17.5 GB | a 16 to 24 GB card |
| `GSQ-RCO-IQ3_S` | the largest, 3.5 bits per weight | 16.6 GB | about 19.5 GB | a card of 24 GB or more |

Since 0.2.31 there are community versions of the same files, with the same sizes and cards:

| Model | What it is |
| --- | --- |
| `GSQ-RCO-IQ2_S-abliterated`, `GSQ-RCO-IQ3_XXS-abliterated` | SC117's abliterated versions of ISTA's IQ2_S and IQ3_XXS: changed to refuse less. Never picked by Strata on its own. |
| `UkisAI-GSQ-RCO-IQ2_S`, `UkisAI-GSQ-RCO-IQ3_XXS`, `UkisAI-GSQ-RCO-IQ3_S` | UkisAI's Swift fine-tune (it thinks for less time before it answers) as GSQ-RCO files. Named `UkisAI-` because `swift` is already the Qwen3.8 family. |

Since 0.2.32, ISTA-DASLab's four K-quant builds are offered too. Each has its own draft layer. The download is the model file plus the standard 8-bit word table and the picture reader, which the Qwen4 GGUF builds share, so a second GGUF build downloads much less.

| Model | Bits per weight | Model file | Download | Same top answer as the full model | Typical card |
| --- | ---: | ---: | ---: | ---: | --- |
| `GSQ-RCO-Q3_K_XXS` | 3.0 | 14.5 GB | 37.1 GB | 94.2% | a 16 GB card |
| `GSQ-RCO-Q3_K` | 3.5 | 16.6 GB | 39.3 GB | 95.7% | a 16 to 24 GB card |
| `GSQ-RCO-Q3_K_XL` | 4.0 | 18.8 GB | 41.4 GB | 96.6% | a 24 GB card |
| `GSQ-RCO-Q4_K_S` | 4.5 | 20.9 GB | 43.6 GB | 97.1% | a card of 24 GB or more |

For comparison, `UD-Q4_K_XL` scores 97.7% and Compact 94.6% on the same test. On an RTX 5060 Ti 16 GB, Strata measured `GSQ-RCO-Q3_K_XXS` (which fits on the card) writing at about 205 tokens per second and `GSQ-RCO-Q4_K_S` (part of it in RAM) at about 140. With that much running from RAM, Strata wants about 64 GB of RAM and warns below it.

Strata's app also offers a full-precision (BF16, 41 GB) word table for these builds and `GSQ-RCO-IQ3_S`. The Docker image has no setting for it, so this template uses the standard 8-bit table.

Since 0.2.37 two more builds of this kind run on NVIDIA cards:

| Model | What it is | Model file | Typical card |
| --- | --- | ---: | --- |
| `GSQ-RCO-Q2_K_XL` | ISTA-DASLab's 3.0 bits per weight K-quant mix, with its own draft layer (Intel Arc only before 0.2.37) | 14.5 GB | a 12 to 16 GB card |
| `GSQ-RCO-Q4_K_S-abliterated` | Abiray's version of `GSQ-RCO-Q4_K_S`, changed to refuse less | 21.1 GB | a card of 24 GB or more |

UkisAI's `Q2_K_XL` version is still for Intel Arc cards only, so this template does not list it.

Also since 0.2.37, AtomicChat's uncensored Qwen4 (Uncensored v6) comes in eight GGUF sizes, offered on NVIDIA cards only. Each brings its own word table (IQ4_NL for the two smallest, Q5_1 up to `Q5_K_M`, Q8_0 above). The graphics memory column is what Strata plans for the whole build on the card; with less, the rest runs from RAM.

| Model | Model file | Graphics memory to hold it all |
| --- | ---: | ---: |
| `AD-Uncensored-IQ2_XXS` | 11.6 GB | 14.8 GiB |
| `AD-Uncensored-IQ2_XS` | 12.7 GB | 15.8 GiB |
| `AD-Uncensored-IQ3_S` | 19.6 GB | 22.2 GiB |
| `AD-Uncensored-IQ4_XS` | 22.6 GB | 25.1 GiB |
| `AD-Uncensored-Q4_K_M` | 24.5 GB | 26.8 GiB |
| `AD-Uncensored-Q5_K_M` | 28.3 GB | 30.3 GiB |
| `AD-Uncensored-Q6_K` | 32.4 GB | 34.2 GiB |
| `AD-Uncensored-Q8_0` | 38.2 GB | 39.6 GiB |

`GSQ-RCO-IQ3_S` is also a size of Inkling-2-Mini, so set Model family to `qwen4-35b-a3b`. Strata measured them at roughly twice the speed of Compact on the same card (for example 418 against 217 tokens per second on an RTX 5090 Laptop).

Unsloth's files of the same model run too. Strata prepares them for its engine at the first start, which takes a few minutes and writes another 20–45 GB to the Data folder. Strata recommends about 64 GB of RAM for them, and they go up to 1m of context.

| Model | What it is | Download | Extra written at the first start |
| --- | --- | ---: | ---: |
| `UD-IQ3_XXS` | the smallest, for 12 to 16 GB cards | 28.7 GB | about 20 GB |
| `UD-IQ4_XS` | faster, fits fully on a 24 GB card | 32.0 GB | about 23 GB |
| `UD-Q4_K_M` | a little smaller than `UD-Q4_K_XL` (0.2.31) | 35.2 GB | about 26 GB |
| `UD-Q4_K_XL` | Unsloth's 4-bit file, Strata's default Unsloth pick | 36.2 GB | about 27 GB |
| `UD-Q5_K_XL` | higher quality | 43.2 GB | about 30 GB |
| `UD-Q6_K_XL` | near-lossless | 52.2 GB | about 33 GB |
| `UD-Q8_K_XL` | the highest quality Unsloth publishes | 62.3 GB | about 45 GB |

The larger files need more than a 16 or 24 GB card to stay on the card entirely; Strata's figures are about 31 GB for `UD-Q5_K_XL`, 48 GB for `UD-Q6_K_XL` and 60 GB for `UD-Q8_K_XL`. Below that, the rest is read from RAM and the SSD.

These names are also sizes of other families, so set Model family to `qwen4-35b-a3b`.

The MTP draft layer makes answers faster without changing them. Qwen published a better one on 2026-12-07, and 0.2.29 uses it on every build: about 7% faster with identical answers. **Drafting** controls it: `auto` and `mtp` use it, `off` turns it off. Since 0.2.29, `dflash2` is an opt-in alternative on RTX 20 cards and newer (since 0.2.33 also the P40, P100 and V100, with the `latest-cuda12` tag): it downloads a 0.8 GB drafter once, is faster than MTP for code, JSON and tool calls (Strata measured 1.05× to 1.27×), and uses about 800 MB less card memory, but plain chat on Compact, Balanced and Ultra can be a little slower. On those three, 0.2.32 quietly used MTP even with `dflash2` chosen; 0.2.33 fixes it.

The picture files (0.89 GB) always download with the model, and since 0.2.29 every build reads pictures when **Vision** is on. Since 0.2.37, **Vision** `on` runs the picture reader on the processor on an NVIDIA card under 23 GB (8 to 16 GB cards such as the RTX 5060 Ti), which leaves about 1.5 GB of graphics memory for the model; `gpu` still puts it on the card. Since 0.2.31 a picture sent while another chat is still answering waits for a free slot instead of failing, and the API's `/v1/models` says the model reads pictures.

**Download source**, an advanced setting added with 0.2.31, chooses where the Qwen4-35B-A3B files come from: `auto` (the default) measures Hugging Face and ModelScope for a few seconds when a download starts and keeps Hugging Face unless ModelScope is at least 1.25 times faster; `huggingface` or `modelscope` picks one. The files are byte-for-byte the same and checked against the same SHA-256. ModelScope mostly helps from mainland China.

**Loop (Qwen4)**, an advanced setting added with 0.2.28, makes the model go over each word twice: slower, a little better, with much less thinking. It downloads a 0.15 GB file once and turns the draft layer off while it is on. Setting it back to `off` clears an earlier `on`.

**inclusionAI Ling-3.2-Air**, a large model (104 billion parameters, 7.4 billion used per word), added in Strata 0.2.25. Model family `ling-3.2-air`, Model `SQ-96`, the one build: 86.9 GB.

It runs from a 12 GB card. With 128 GB of RAM it is fastest; with 64 GB it runs, but slower; with less, Strata reads part of the model from the SSD (much slower). Strata measured about 58 tokens per second on an RTX 4090 or 3090, and 113 on an RTX 5090, with 128 GB of RAM. Its MTP draft layer (0.99 GB) is used where Strata finds it helps, never on a card of 12 GB or less; **Drafting** does not apply. Thinking is off unless a request asks for it. Vision adds 0.87 GB. Context goes up to 256k.

`SQ-96` is also a size of Hy4-Flash, so set Model family to `ling-3.2-air`.

**Qwen3.6-35B-A3B**, a smaller model for servers with less RAM. Model family `qwen36`:

| Model | What it is | Download | RAM Strata plans for |
| --- | --- | ---: | ---: |
| `UD-Q4_K_XL` | 4-bit, the smallest | 22.9 GB | 32 GB |
| `UD-Q6_K_XL` | 6-bit, closer to the full model | 32.6 GB | 44 GB |
| `Q8_0` | 8-bit, the closest to the full model | 37.8 GB | 52 GB |

These three names are also `unsloth` sizes of Qwen3.8, so set Model family to `qwen36` to get Qwen3.6. Qwen3.6 has 35 billion parameters, 3 billion of them used per token. Vision adds 0.9 GB to the download. Before 0.2.34, Qwen3.6 quietly ignored **KV cache type** `int8` and `q4_0` and used a full-size cache, which slowed it to a few tokens per second at long context ([#9303](https://github.com/Niko1221/Strata/issues/9303)); update the container if you run it.

The RAM figures are what Strata plans for, not a promise. The engine keeps as many of the model's experts as fit on the graphics card and computes the rest on the CPU, from system RAM. On a 12 or 16 GB card most experts stay in RAM, so free RAM after Unraid and your other containers has to cover them; if it does not, the start fails with `no host memory for the experts`. Strata measured `UD-Q4_K_XL` decoding at about 60 tokens per second on an RTX 3060 12 GB with most experts on the CPU, and about 118 on a 32 GB Radeon AI PRO R9700. [Strata's Qwen3.6 guide](https://github.com/Niko1221/Strata/blob/main/docs/QWEN36.md) has the full measurements.

**Ornith-1.5-35B-A3B**, Ornith AI's model with the same design as Qwen3.6 (35 billion parameters, 3 billion used per token, the same tokenizer), so it runs on the same engine path with the same settings, pictures and parallel requests. Model family `ornith`:

| Model | What it is | Download | RAM Strata plans for |
| --- | --- | ---: | ---: |
| `Q4_K_M` | 4-bit, the smallest | 21.7 GB | 21.7 GB |
| `Q5_K_M` | 5-bit | 25.3 GB | 25.3 GB |
| `Q6_K` | 6-bit, closer to the full model | 29.2 GB | 29.2 GB |
| `Q8_0` | 8-bit, the closest to the full model | 37.8 GB | 37.8 GB |

`Q8_0` is also a size of `qwen36` and `unsloth`, so set Model family to `ornith`. Vision adds 0.9 GB to the download. The same caveat as Qwen3.6 applies on a 12 or 16 GB card: the experts that do not fit on the card need free system RAM.

**Inkling-2-Mini**, from Thinking Machines: small and fast, and the one to pick when the card is the limit rather than the RAM. Model family `inkling-2-mini`. It reads pictures with a 0.64 GB file and drafts with DFlash 2.

Strata offers five builds:

| Model | What it is | Download | Typical card |
| --- | --- | ---: | --- |
| `SQ-20` | Strata's build with the full model's answers | 19.4 GB | a 24 GB card |
| `SQ-15` | Strata's build, the best balance | 14.3 GB | a 16 GB card |
| `SQ-10` | Strata's build, compact and the fastest | 10.5 GB | a 12 GB card, or a smaller one with the rest in RAM |
| `GSQ-RCO-IQ3_S` | IST Austria DASLab's 3.5-bit file; its model card measures 99.2% of the full model | 11.4 GB | a 12 to 16 GB card, or a smaller one with the rest in RAM |
| `UD-Q4_K_XL` | Unsloth's 4-bit file | 17.6 GB | a 16 to 24 GB card |

Since 0.2.23 the other nine Unsloth sizes (`UD-IQ1_S` to `UD-Q8_K_XL`) are no longer offered for download. A file you already have in the Data folder keeps working. `SQ-20` is a new file in 0.2.23 (19.4 GB, was 19.3); an older one keeps running, and Strata says a newer file is available.

Every build also downloads its DFlash 2 drafter (0.55 GB), which replaced DSpark in 0.2.23. Whether it stays on is decided by a measurement: at the first start Strata times the model with it and without it, and keeps it only where it is at least 10% faster. That makes the first start of a new setup a few minutes longer. It is also left out where loading it would push part of the model off the card. Context goes up to 256k.

Since 0.2.24 its conversation memory is FP8 on NVIDIA cards, which halves it: faster on long documents on RTX 50 cards, 1–2% slower on cards without FP8 hardware such as the RTX A6000. Inkling ignores the Qwen formats `int8` and `q4_0`, so with the template's default it uses FP8 and the log says so. Set **KV cache type** to `fp16` to get 0.2.23's exact answers.

**Tencent Hy4.1-Flash**, a large model, in place of Hy4-Flash since 0.2.43. Model family `hy4-flash` (the name did not change). Strata downloads it from three makers (ISTA-DASLab and Xylolabs since 0.2.45):

| Model | Made by | Model file | Lookup table | Together | RAM Strata plans for |
| --- | --- | ---: | ---: | ---: | ---: |
| `GSQ-RCO-IQ2_XXS` | ISTA-DASLab, 2.25 bits per weight | 44.4 GB | 126.7 GB | 171 GB | 48 GB |
| `GSQ-RCO-IQ2_S` | ISTA-DASLab, 2.75 bits | 54.1 GB | 126.7 GB | 181 GB | 64 GB |
| `GSQ-RCO-Q2_K_XL` | ISTA-DASLab, 3.0 bits | 58.9 GB | 126.7 GB | 186 GB | 64 GB |
| `GSQ-RCO-Q3_K_S` | ISTA-DASLab, 3.5 bits | 68.7 GB | 126.7 GB | 195 GB | 80 GB |
| `IQ2_CH` | AngelSlim, the smallest of its three | 62.7 GB | 63.4 GB | 126 GB | 64 GB |
| `IQ2_AH` | AngelSlim, a balance of quality and size | 71.6 GB | 63.4 GB | 135 GB | 80 GB |
| `Q4_K_M` | AngelSlim, the closest to the full model | 105.0 GB | 63.4 GB | 168 GB | 128 GB |
| `IQ2_M` | Xylolabs (93.6% top-1) | 56.3 GB | 35.6 GB | 92 GB | 64 GB |
| `IQ3_XXS` | Xylolabs (95.6%) | 64.9 GB | 35.6 GB | 101 GB | 64 GB |
| `IQ3_S` | Xylolabs (96.7%) | 72.2 GB | 35.6 GB | 108 GB | 64 GB |
| `IQ4_XS` | Xylolabs (96.8%) | 86.9 GB | 35.6 GB | 123 GB | 96 GB |

Builds from the same maker share one lookup table, so a second one downloads only its model file. The table is read from the Data folder while the model runs, which makes a direct pool path on an NVMe drive matter more here than anywhere else. Setup also wants about 40 GB of free space beyond the download. Several of these names are also sizes of other families, so set Model family to `hy4-flash`.

The DFly2.1 drafter (0.91 GB) is on by default, so leave **Drafting** on `auto`. Pictures need 0.78 GB more; the picture reader runs on the processor on cards under 22 GB. **KV cache type** takes `int8` (the template's default) and `fp16`. Context goes up to 1m.

**The older Hy4-Flash builds** `SQ-64`, `SQ-96` and `SQ-128` stay in the Model list for installs that already have the files. Strata no longer lists them for download, so choose one of the builds above for a new install. Their context goes up to 128k. The lookup table of the older Hy4-Flash GGUF files does not work with Hy4.1.

**NemoChonk-Nano-95B-A7B**, new in Strata 0.2.35: a mixture-of-experts model with 95 billion parameters, 7 billion of them used per token. Model family `nemochonk`.

| Model | What it is | Download | Graphics memory and RAM together, for full speed |
| --- | --- | ---: | ---: |
| `Ultra` | the closest to the full model (Strata measured 97.4% top-1 agreement) | 47.22 GiB (50.7 GB) | about 47 GiB |
| `Compact` | part of the experts re-coded to 3 and 2 bits, close to Ultra's quality (93.0%) | 35.53 GiB (38.1 GB) | about 40 GiB |

Since 0.2.42 ISTA-DASLab's GSQ-RCO files run too, and are smaller:

| Model | Quality Strata lists, against the full model | Download |
| --- | ---: | ---: |
| `GSQ-RCO-IQ3_S` | 99.9% | 40.0 GB |
| `GSQ-RCO-IQ3_XXS` | 99.8% | 37.0 GB |
| `GSQ-RCO-IQ2_S` | 98.7% | 34.1 GB |
| `GSQ-RCO-IQ2_XS` | 95.0%, fits whole on a 32 GB card | 31.1 GB |
| `GSQ-RCO-IQ2_XXS` | 95.8%, fits whole on a 32 GB card | 28.1 GB |

Since 0.2.41 there are also `CHiPS-Ultra` and `CHiPS-Compact`, Kujirachan's abliterated versions of Ultra and Compact: the same sizes, changed to refuse less.

`Ultra` and `Compact` are also Qwen4-35B-A3B sizes, so set Model family to `nemochonk`. The engine fills the card with the most-used experts, keeps the rest in RAM where the processor runs them, and moves experts between the two as you chat. It reads from the SSD only when the card and RAM together are too small, which is much slower. Context goes up to 1m (the template sets 32k; Strata's own default for this model is 128k). Strata measured about 214 tokens per second writing with `Ultra` and 242 with `Compact` on an RTX 5090.

With **Vision** on, the picture reader downloads too (1.62 GiB). On a card under 24 GB it runs on the processor; on 24 GB or more, on the card. The DMTP-5 draft layer (1.00 GiB) gives the same text token for token. In 0.2.35 it was off by default on NVIDIA; since 0.2.36 Strata turns it on by itself on RTX 50 cards of 16 GB or more, 24 GB RTX 30 and 40 cards and the V100, and leaves it off elsewhere, so leave **Drafting** on `auto`. The conversation memory grows with the chat. **KV cache type** takes `bf16` (its default), `q8_0` (half the memory) and `q4_0`; any other value leaves `bf16`. RTX 20 and newer run it on the `latest-cuda13` image; a GTX 10, Tesla P40 or V100 on `latest-cuda12`. The Tesla P100 is not supported.

The 0.2.35 image did not carry the NemoChonk engine: its first start downloaded it from Strata's signed feed (about 0.5 GB for CUDA 13, 0.75 GB for CUDA 12) into the container, so recreating the container downloaded it again. Since 0.2.36 the engine is inside the image. The model files come from Hugging Face (`strata-engine/NemoChonk-Nano-95B-A7B-Preview-Strata`), or ModelScope by the **Download source** setting.

**Meta Muse-Glimmer 1.5 30B**, new in Strata 0.2.38. Model family `glimmer`.

| Model | What it is | Download | Card |
| --- | --- | ---: | --- |
| `GSQ-RCO-IQ2_XS` | ISTA-DASLab, 2.50 bits per weight (Strata's catalog: 95.9% recovery) | 11.0 GB | 12 GB |
| `GSQ-RCO-IQ2_S` | ISTA-DASLab, 2.75 bits (98.1%) | 11.8 GB | 12 to 16 GB |
| `GSQ-RCO-IQ3_XXS` | ISTA-DASLab, 3.00 bits (99.7%) | 12.6 GB | 16 GB |
| `GSQ-RCO-IQ3_S` | ISTA-DASLab, 3.24 bits (98.8%) | 13.4 GB | 16 to 24 GB |
| `NVFP4` | Unsloth, NVIDIA's 4-bit format, made for RTX 50 (98.9% top-1) | 16.4 GB | an RTX 50 of 20 GB or more |
| `UD-Q4_K_XL` | Unsloth, 4-bit (98.8% top-1) | 15.7 GB | 20 to 24 GB |
| `UD-IQ4_XS` | Unsloth, 4-bit, importance-weighted | 15.7 GB | 16 to 24 GB |
| `INT4-Q4_K` | Meta's own 4-bit file | 15.7 GB | 20 to 24 GB |
| `UD-Q5_K_XL` | Unsloth, 5-bit | 21.8 GB | 24 to 32 GB |
| `UD-Q6_K_XL` | Unsloth, 6-bit, close to the full model (99.7% top-1) | 26.2 GB | 32 GB and up |
| `Q8_0`, `BF16` | 8-bit and the full weights | 29.6 GB, 55.7 GB | 32 GB and up, or several cards |

Unsloth's other files run too (`UD-Q5_K_L`, `UD-Q5_K_M`, `UD-Q3_K_XL`, `UD-IQ3_M`, `UD-IQ3_XXS`, `UD-Q2_K_XL`, `UD-IQ2_M`, `UD-IQ2_XS`, `UD-IQ2_XXS`, 10.7 to 19.8 GB). With **Model** blank Strata picks by card: `GSQ-RCO-IQ2_XS` under 15 GB, `GSQ-RCO-IQ3_XXS` from 15 GB, `GSQ-RCO-IQ3_S` from 19 GB, `UD-Q6_K_XL` from 30 GB. Most of these names are also sizes of other families, so set Model family to `glimmer`.

Since 0.2.41 Kujirachan's abliterated versions, changed to refuse less, run too, in the same sizes: `GSQ-RCO-CHiPS-` followed by `IQ2_XS`, `IQ2_S`, `IQ3_XXS` or `IQ3_S`, and `CHiPS-` in front of the Unsloth names, `Q8_0`, `BF16` and `NVFP4`.

Meta's DFlash-2 drafter (1.65 GB) downloads with the model and is on by default on cards of 12 GB or more (on a 12 GB card only with `GSQ-RCO-IQ2_XS`); it gives the same text token for token, so leave **Drafting** on `auto`. With **Vision** on, the picture reader downloads too (2.06 GB); on a card under 24 GB it runs on the processor, on 24 GB or more on the card. Context goes up to 1m (Strata's default for this model is 128k). **KV cache type** takes `auto` (its default), `fp16`, `q8_0`, `q5_0`, `q4_1`, `nvfp4` and `q4_0`; any other value, `int8` included, leaves `auto`. In normal chat and code Strata measured 58 to 64 tokens per second on an RTX 5060 Ti (`GSQ-RCO-IQ3_S`, `GSQ-RCO-IQ2_XS`) and 180 to 210 on an RTX 5090.

RTX 20 and newer run it on the `latest-cuda13` image, the V100 on `latest-cuda12`; GTX 10 cards, the P40 and the P100 are not supported. On AMD the `rocm-gfx120x`, `rocm-gfx110x` and `rocm-gfx1151` images run it. The Intel Arc (`sycl`) image does not: Strata's feed has no Linux Intel engine for it yet.

The Glimmer engine is part of the image since 0.2.40; the 0.2.38 image downloaded it at the first start. The model files come from Hugging Face (`ISTA-DASLab/Muse-Glimmer-1.5-30B-GSQ-RCO-GGUF`, `unsloth/Muse-Glimmer-1.5-30B-GGUF` and `meta-models/Muse-Glimmer-1.5-30B-GGUF`).

**The `UD-` names, `Q8_0`, `SQ-96` and the `GSQ-RCO-IQ` names belong to several families.** `UD-Q4_K_XL`, for example, is a size of Qwen3.8, Qwen4, Qwen3.6 and Inkling-2-Mini; `Q8_0` of Qwen3.8, Qwen3.6 and Ornith; `SQ-96` of Ling-3.2-Air and the older Hy4-Flash; `Q4_K_M` of Ornith and Hy4.1-Flash; `IQ3_XXS` and `IQ3_S` of Qwen3.8 and Hy4.1-Flash; `GSQ-RCO-IQ3_S` of Qwen4, Inkling-2-Mini and NemoChonk; `Ultra` and `Compact` of Qwen4 and NemoChonk; `GSQ-RCO-IQ2_S`, `GSQ-RCO-IQ3_XXS`, `NVFP4` and several `UD-` names of Muse-Glimmer too. Set Model family as well as Model, or Strata picks for you.

**DeepSeek-V4.1-Flash-1214**, back since Strata 0.2.39 and the largest model here. Model family `deepseek41`: `GSQ-RCO-IQ1_S` 96.7 GB (the default), `GSQ-RCO-IQ1_M` 112.7 GB, `GSQ-RCO-IQ2_XXS` 129.3 GB, plus a lookup table of about 111 GB. It runs from a 12 GB card. The DeepSeek models Strata ran up to 0.2.13 are still not supported: a container set to one stops at the start and says so, and their files (191–274 GB) stay in the Data folder until you delete them.

### First start

The first start downloads the model and prepares it. Later starts go straight to serving. The template's Overview explains each setting, and Strata's [Docker guide](https://github.com/Niko1221/Strata/blob/main/docs/DOCKER.md) covers them in full.

An API key is always on. If you leave it empty, the first start makes one; show it with:

```bash
docker exec Strata strata launch --show-key --preset docker
```

(With your own **Preset** name, put that name in place of `docker`.)

### Presets

Strata saves the settings and their tuning under a preset name in the Data folder, `docker` unless you set **Preset** (an advanced setting). Each start saves the current settings into it. To try another model and keep the current setup, give Preset a new name when you change Model, for example `qwen4-q4ks`. Going back is then a matter of entering the old preset name and its Model. A preset name that is already saved for another model stops the start (see Troubleshooting below).

## Troubleshooting

### The model loads, then the start stops with "layer 0 never rang"

```
a window failed: verify: layer 0 never rang (operation not supported on global/shared address space)
```

This is a bug in **engine 0.1.66**, the engine that shipped with Strata **0.2.20**. Four of its kernels stage weights into shared memory and then read them back with an instruction that only addresses global memory, so the first warm-up window after the model loads faults. It stops every CUDA card from sm_80 up — RTX 30, 40 and 50 — on any model whose hyper-connection weights are `Q8_0`, Gyro included. Strata's maintainer confirmed it in [#6713](https://github.com/Niko1221/Strata/issues/6713).

**The fix is to update the container.** Strata 0.2.21 and newer carry engine 0.1.67, which fixes it; `latest-cuda13` points there. On the Docker tab, *Check for Updates*, then *Force update* on the container. The engine lives in the image, so this replaces it without touching the models or tuning in your Data folder.

If you want to stay on 0.2.20, put **both** of these in **Engine settings** (`STRATA_SET`), space separated:

```
STRATA_HC_Q8_TC=0 STRATA_HC_Q8_BF16TC=0
```

Both are needed: with only one, the other set of kernels keeps faulting. Strata measured the cost on an RTX 4090 as no change to decoding speed, −2% on long prompts and +22% on short cold ones.

On an RTX 30-series card, if the message comes back after the update but says `an illegal memory access was encountered` instead, see [#7019](https://github.com/Niko1221/Strata/issues/7019) and use the two settings above.

### The start stops with "The saved launch ... belongs to ..."

```
strata: The saved launch at /data/state/strata/launch/docker.json belongs to qwen4-35b-a3b-gsq-rco-iq3_xxs, not qwen4-35b-a3b-gsq-rco-q4_k_s. ... Run again with --name "..." (any name will do) to keep the two apart.
```

You changed **Model**, and the preset name is already saved for the previous model. Give **Preset** a new name and start again. The old preset stays in the Data folder for going back, and nothing that already downloaded is downloaded again. The `--name` in the message is the command-line form of the same thing; in the container, Preset is how you set it.

### The log is full of `driverInitFileInfo ... result=11`

Noise from the NVIDIA driver starting up inside the container. It is not a failure on its own; read the lines below it.

### The first start after updating to 0.2.29 sits on "Saving the model's settings 100%"

It is downloading Qwen4's new draft layer, once: about 1.7 GB for the `UD-` builds, a new MTP file for Compact, Balanced and Ultra, and only the end of the file for the GSQ-RCO builds. Let it finish. If the download fails, the old draft layer stays and works.

### An API client sometimes skips a tool call

A request that sends no sampling settings gets the model's default temperature of 1.0, and then about 1 or 2 replies in 100 skip a tool call. Ask again, or have the client send a low temperature and a seed for repeatable tool calls.

## Updates

Strata is in rapid development and changes often, so expect this template to change along with it: settings get added, renamed or removed as new releases come out. Installed apps keep their saved copy of the template, so a new setting only appears after you reinstall or add it by hand.

Since 0.2.28, **Drafting** `auto` uses only a drafter already in the Data folder. A new model's download still brings its drafter, but a later start never downloads one. If you had a model from before and want its drafter, set Drafting to `mtp` or `dflash2` for one start.

Since 0.2.33, the Qwen4 GGUF builds (`UD-` and `GSQ-RCO-`) use a calibrated expert order on NVIDIA, set up once at the next start. It is faster when part of the model runs from RAM, but about 1.5% of words can differ from 0.2.32's answers.

0.2.34 is mostly work for AMD, Intel and Mac; it brings the 0.1.84 Qwen4 and Flash-Next engines and no change to the container's settings. For NVIDIA it fixes a saved Qwen4 Compact, Balanced or Ultra preset with **Parallel requests** of 2 or more, which answered one request at a time in 0.2.32 and 0.2.33. It also adds two opt-in **Engine settings**: `STRATA_REPEATABLE=1` gives the same answer to the same chat on every run when the model does not fit on the card (without it, the RAM free at the start decides where some experts run, which can change a few words), and `STRATA_KQP_CUDA_FAST=1` reads prompts faster with Q2_K and Q3_K expert layers, such as the GSQ-RCO K-quants, on RTX 30, 40 and 50 cards.

0.2.35 and 0.2.36 add NemoChonk-Nano-95B-A7B (above) and change none of the container's settings; the other engines are the same as in 0.2.34. 0.2.35 also fixes tool calls that came back as an empty answer when the model wrote one right after text in its reasoning (#10174), and makes the server say when the card is nearly full and requests may stall (#10201).

0.2.37 rebuilds the Qwen4 engine (0.1.89) and changes none of the container's settings; NemoChonk and the other engines are unchanged. Strata measured Qwen4 faster on every NVIDIA card it tested, most of all where part of the model runs from RAM. DFlash2 now uses a full-precision selector on cards of 16 GB or more, which Strata measured at about 7% faster writing. Saved setups are refreshed once at the first start; your own settings are kept and nothing is downloaded. After this update, one start with **Tuning** `quick` and **Tune again** `1` is worth it.

0.2.38 adds Meta Muse-Glimmer 1.5 30B (above) and changes none of the container's settings; the Qwen4, NemoChonk and other engines are the same as in 0.2.37. It fixes a Qwen4 answer that opened with a code block right after the thinking, which could stay stuck in the reasoning instead of reaching the client. The template's **KV cache type** list gains the values NemoChonk and Muse-Glimmer take.

0.2.41 to 0.2.45 add the CHiPS builds, NemoChonk's GSQ-RCO files and Hy4.1-Flash (all above). None of the template's settings were renamed or removed. Two advanced ones are new, both off unless you set them: **Vision tokens** (`VISION_TOKENS`) raises or lowers the detail a picture is read at, and **Allow engine updates** (`ALLOW_ENGINE_UPDATE`) lets the container download a newer engine than the one in its image.

The template follows `latest-cuda13`, which Strata's maintainer moves to each new release when its image is published. Unraid shows the update on the Docker tab. To stay on one release, change the tag to a version such as `0.2.45-cuda13`.

The engine is part of the image, so updating the container is what updates the engine, unless you set **Allow engine updates** to `1`; `strata update` inside it is not the way. A new engine can make an old tuning result less useful, so after a big jump it is worth one start with **Tuning** `quick` and **Tune again** `1`, then setting Tune again back to `0`.

## Credits and licence

[Strata](https://github.com/Niko1221/Strata) and its image are by Niko1221 and the Strata contributors, under the MIT licence. The icon is Strata's own. This repository is MIT licensed; see [LICENSE](../LICENSE).
