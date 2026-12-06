# Sawt: a Saudi Arabic speech recognition benchmark and live captioning engine

Omar Althobaiti · [LinkedIn](https://www.linkedin.com/in/omar-althobaiti)

Sawt (صوت, "voice") began with a practical question: which speech model can caption a live stream in Saudi dialect, with English mixed in, on a 6 GB graphics card? Answering it properly took two pieces of work, and this repository documents both.

- **A benchmark.** Open and commercial speech recognition systems scored on about five hours of Saudi speech, with one text normaliser and one metric for all of them.
- **A live captioning engine.** Captions for OBS that appear word by word while the speaker is still talking, and stay silent on coughs, laughter and game noise.

Built between February and October 2026 on a single RTX 2060. The project is still in progress: this repository holds the write-up, the results and the figures, and the code is not published here yet.

![Character accuracy on 1,340 Saudi YouTube sentences: open models run in this project against published system outputs](docs/results-saudi-youtube.svg)

## Results

- **A jury of open models reaches 91.8% character accuracy on Saudi YouTube speech.** That is level with Google Chirp 3 at 91.6% (difference +0.19, 95% CI −0.09 to +0.46, so a tie; on the half of the set held out from tuning the jury leads by 0.34) and ahead of the published outputs of Azure, Deepgram Nova-3, Gemini 3.0 Flash, ElevenLabs Scribe v2 and GPT-4o-transcribe on the same audio. Two commercial Qwen models score higher, at 92.6 and 92.2.
- **The best single model that fits a 6 GB card scores 91.3%.** It is Cohere Transcribe Arabic with the NAMAA Saudi adapter and anti-deletion rescoring.
- **Captions invented on non-speech sounds fall from 95.5% to 0.8%.** The engine's guards bring it to 15.6%, and a two-model veto does the rest, at a cost of 1.3% of real speech segments.
- **Live, a word appears about 1 to 2.5 seconds after it is spoken** on an idle machine, down from 6 to 11 seconds before streaming passes were added.
- **English inside Arabic sentences is still unsolved.** The best system keeps 29% of English words in Latin script. Every other system, paid ones included, writes most of them in Arabic letters.

### Every tier

Character accuracy (%), higher is better.

| System | Target clip, 1 min | SADA, 9 min | SADA, 115 min | Saudi YouTube, 2.5 h | Clean MSA | Fits 6 GB |
|---|---:|---:|---:|---:|---:|---|
| Jury (5 transcripts, 2 judges) | 85.1 | 88.0 | 92.1 | 91.8 | 97.6 | no |
| Cohere + NAMAA adapter + anti-deletion rescoring | 85.1 | 86.7 | 89.7 | 91.3 | 97.6 | yes |
| Cohere + NAMAA adapter, beam 5 | 84.4 | 85.3 | 88.7 | 90.6 | 97.5 | yes |
| Audar-ASR-V1-Turbo + loop-gated re-decode | 84.4 | 87.1 | 91.2 | 88.4 | 96.6 | yes |
| Cohere Transcribe Arabic, live-engine recipe | 81.4 | 83.9 | 86.9 | 89.9 | 97.9 | yes |
| Qwen3-ASR-1.7B | 76.1 | 80.5 | 85.4 | 90.2 | 93.6 | yes |
| Jais-ASR | 78.4 | 85.1 | – | – | 94.6 | no (11 GB) |
| Whisper large-v3-turbo (where the project started) | 80.7 | 63.6 | – | – | 91.4 | yes |
| Soniox (paid API) | 86.7 | 82.1 | – | – | – | cloud |

The jury's settings were tuned on the 115-minute SADA tier, so its 92.1 there is not a held-out number. Its other columns are. Every system I ran, on every tier, is in the [full leaderboard](docs/leaderboard.md).

<details>
<summary>Numbers behind the chart (Saudi YouTube, 1,340 sentences)</summary>

| System | Character accuracy | Source |
|---|---:|---|
| Qwen3.5-Omni-Plus | 92.6 | published output |
| Qwen3-ASR-Flash | 92.2 | published output |
| Jury of open models | 91.8 | run here |
| Google Chirp 3 | 91.6 | published output |
| Cohere + NAMAA adapter + anti-deletion rescoring | 91.3 | run here |
| Cohere + NAMAA adapter, beam 5 | 90.6 | run here |
| Azure Speech | 90.6 | published output |
| Qwen3-ASR-1.7B | 90.2 | run here |
| Deepgram Nova-3 | 90.2 | published output |
| Cohere Transcribe Arabic, live-engine recipe | 89.9 | run here |
| Gemini 3.0 Flash | 89.9 | published output |
| NVIDIA NeMo | 88.8 | published output |
| Audar-ASR-V1-Turbo + loop-gated re-decode | 88.4 | run here |
| Meta OmniASR-3B | 88.4 | published output |
| Whisper large-v3 | 85.6 | published output |
| ElevenLabs Scribe v2 | 76.9 | published output |
| GPT-4o-transcribe | 70.7 | published output |

</details>

## What is new here

These are the parts I designed and measured in this project. The last column names the nearest existing technique, so the difference is clear.

| Idea | What it does | Measured effect | Nearest existing technique |
|---|---|---|---|
| **Acoustic jury** | Several models transcribe a segment. Two models from different families then score every candidate against the audio by teacher forcing, and the best total wins. | +0.45 over the best single model, level with Google Chirp 3 | ROVER voting and N-best rescoring. Here the judges are speech models listening to the audio, so no word alignment or language model is needed. |
| **Cross-family no-speech veto** | Model families invent different text on noise but agree on speech. Strong disagreement together with low VAD confidence marks a caption as invented. | 15.6% → 0.8% invented captions, with no extra real speech lost | Filters that trust one model's own confidence, or VAD alone. |
| **Anti-deletion rescoring** | A per-word bonus when choosing from the beam's N-best list, so a transcript that dropped words stops winning on score. | +0.94 | The word-insertion bonus of classic decoders, applied to an end-to-end model. |
| **Loop-gated re-decode** | Decode normally, and re-decode with repeated n-grams banned only when the output really loops. | +2.0, with 32 looping clips fixed | A blanket ban on repeated n-grams, which costs accuracy because Gulf speakers repeat phrases on purpose. |
| **Skeleton-matched English repair** | Keep the jury's transcript, and take an English word from a code-switch model only where its consonants match the Arabic letters at the same position (سبسكرايب = subscribe). | 79.4 → 81.0 on code-switched sentences; 9 clips better and none worse on the whole set | Adding the code-switch model as one more voter, which did nothing because both judges prefer Arabic spelling. |
| **Non-speech tier** | 244 everyday sounds that get past the live VAD, scored by how often a system writes text. | Every model but one wrote text on almost all of them | Speech-only benchmarks, which cannot see this failure. |
| **English-kept-in-Latin measure** | The share of English words a system writes in Latin script. | Best system 29%, Google Chirp 3 0% | Error rates alone, which hide the difference. |
| **Live replay** | The real streaming engine replayed frame by frame over recorded audio and scored like any offline system. | The offline winner is not the live winner | Offline scoring of whole clips. |

## How the benchmark works

![Benchmark flow: test tiers, transcribe, normalise, score, decide. Combination flow: saved transcripts, acoustic judges, pick per segment, no-speech veto, scored as a system](docs/eval-pipeline.svg)

**Why several tiers.** The first version of this project ranked 14 engines on one 60-second clip. When I added 110 real Saudi clips the ranking flipped, so every claim here rests on the larger tiers.

![Slope chart: character accuracy of six systems on the one-minute target clip and on 110 SADA clips. The paid API leads on the clip and falls to fourth; Whisper large-v3-turbo drops from 80.7 to 63.6](docs/one-clip-vs-110.svg)

| Tier | Size | What it answers |
|---|---|---|
| Target clip | 1 min | The actual use case: one minute of my own speech, Saudi dialect with English mixed in |
| SADA test | 110 clips, then 1,199 more (115 min) | Spontaneous Saudi and Gulf speech |
| Saudi YouTube | 1,340 sentences (2.5 h) from [GigaSpeechBench](https://arxiv.org/abs/2606.28884) | Comparison with commercial systems on identical audio |
| Common Voice Arabic | 24 Gulf-tagged, 150 MSA | Regression check on clean read speech |
| Non-speech sounds | 244 ESC-50 clips that trigger the live VAD | Does the model invent words when nobody is speaking? |

**One scorer.** Every transcript goes through the same normaliser before scoring: alef, ya and ta marbuta variants are unified with CAMeL Tools, diacritics and punctuation are removed, and Arabic digits are converted. The ranking metric is character accuracy (100 − CER). Raw WER punishes spelling variants that an Arabic reader would not call errors, so WER and BERTScore are reported next to it and not used for ranking. English words are kept in Latin script and never transliterated, which means a model that writes "اوبريت" for "operate" pays for it.

**Comparable to the published numbers.** GigaSpeechBench ships the transcripts each commercial system produced, so I re-scored those with my normaliser. As a check, my own run of Qwen3-ASR-1.7B scores 90.2 against 90.0 for the benchmark's published output of the same model.

**Tuned on one tier, reported on another.** Each setting that needed tuning (jury members, rescoring weight, veto thresholds) was chosen on one tier or split and reported on another. Gains are checked with a paired bootstrap.

## What moved the numbers

![Forest plot: gains in character accuracy with 95% confidence intervals. NAMAA adapter +1.85, anti-deletion rescoring +0.94, jury over the best single model +0.45, jury against Google Chirp 3 +0.19 with an interval that includes zero](docs/gains-with-ci.svg)

| Change | Effect | Measured on |
|---|---|---|
| High-pass + gain control front-end, beam 5, loop-gated fallback | 59.5 → 67.5 mean accuracy over far-mic, quiet, noisy and fast speech | 111 clips × 4 degraded conditions |
| NAMAA Saudi adapter on Cohere | +1.85 (95% CI 1.06 to 2.70) | SADA, 115 min |
| Anti-deletion rescoring of the N-best list | +0.94 (0.68 to 1.23) | SADA, 115 min |
| Loop-gated re-decode for Audar | +2.0, fixing 32 looping clips | SADA, 115 min |
| Jury over the best single model | +0.45 (0.16 to 0.76) | Saudi YouTube |
| Two-model no-speech veto | 15.6% → 0.8% invented captions | 122 held-out non-speech clips |
| English repair from a code-switch model | 79.4 → 81.0 | 54 code-switched sentences |

**The jury.** Five transcripts of each segment come from three model families. Two of the models then act as judges: each computes log p(text | audio) for every candidate by teacher forcing, and the candidate with the best summed score wins, with a small per-word bonus so that short transcripts with dropped words do not win by default. Because the combination writes the same prediction file as any single model, it goes through the same scorer.

**Loop-gated re-decode.** Repetition loops were the most expensive error class. Banning repeated n-grams everywhere hurts, because Gulf speakers repeat words on purpose. The ban is applied only to clips where a loop is detected.

**The no-speech veto.** Different model families invent different text on noise but agree on speech. A segment is dropped when two families disagree by more than 80% and VAD confidence is low. Two variants of the same family catch only about 62% of these cases, because they invent the same phrases.

![Bar chart: share of non-speech clips that still produce a caption. Model on its own 95.5%, with the engine's guards 15.6%, guards plus two-model veto 0.8%](docs/invented-captions.svg)

**English repair.** Adding a code-switch model (Jais) to the jury as a sixth member does nothing, because both judges spell English in Arabic letters and almost never pick it. A targeted swap works: keep the jury's transcript, and where Jais wrote a lowercase English word whose consonant skeleton matches the Arabic letters at the aligned position (سبسكرايب = subscribe, ستيج = stage), take the English word. Names, translations (فرنسا is not swapped for France) and loanwords that Saudis write in Arabic (اوكي, فيديو) are left alone.

## What did not work

- **Text-only correction with an LLM.** Dialect CER went from 29.8% to 32.0%. The model added punctuation, rewrote dialect as Modern Standard Arabic and could not recover English from text alone.
- **Denoising before recognition.** Lower accuracy on clean, far-mic and quiet speech, for a small gain on noisy speech only.
- **Voting across systems (MBR, ROVER).** No gain over the best member.
- **A learned selector.** It learned one test set's preference for one model and scored 91.65% against the jury's 91.8%.
- **Fine-tuning a small model.** LoRA on Whisper-small with 2.35 hours of SADA lifted it a long way but left it far below large models used as they are. The same recipe on Whisper large-v3-turbo collapsed into repetition.
- **Context prompts and hotword lists.** They deleted words, invented a speaker name and, on game noise, repeated a phrase dozens of times.
- **Longer audio segments.** Slightly more word and character errors than the default limits.

## Live captioning engine

![Live engine: microphone, VAD segmenter, front-end, ASR passes, commit and guards, OBS overlay, with measured latency, compute cost and hallucination rate](docs/live-captions.svg)

- **Segmenter.** Silero VAD with hysteresis. An utterance is cut softly at a pause, or hard at a length limit with the remainder carried into the next utterance, so no audio is decoded twice or lost.
- **Streaming passes.** The first pass runs after 2.4 seconds of speech and then every second. A word is committed once two consecutive passes agree on it (LocalAgreement-2), and a committed word never changes on screen.
- **Guards.** Loop detection, plus a list of 26 phrases the model is known to produce on non-speech audio. A phrase from the list is rejected only when the audio evidence is not clearly speech, so a streamer who really says "اشتركوا بالقناة" is still captioned.
- **Overlay.** A browser source for OBS fed over a local WebSocket. A test rig drives a real browser and records the position of every word in every frame: across four layouts the caption box never moves, and every word appears once and in order.
- **Long streams.** The engine reopens the microphone by name if the device drops, decodes faster when more than 18 seconds of speech are waiting, and skips the oldest audio past 40 seconds so that captions stay live.

Offline scores overstate live quality, because the live path adds VAD boundaries. A replay tool runs the real engine frame by frame over recorded audio, and that changed a decision: the NAMAA adapter wins offline, but on the target clip in streaming mode the plain Cohere recipe scores 84.8 against 83.2, because the adapter pushes English words into Arabic letters. The live default is therefore not the offline winner.

## Limits

- The target clip is one minute long (435 scored characters), so one point there is about four characters. Rankings rest on the 115-minute and 2.5-hour tiers.
- Audar, Jais and the NAMAA adapter do not disclose their training data. If it overlaps SADA or YouTube, their scores on those tiers are inflated.
- The jury needs a 24 to 32 GB GPU, and its latency on such a card has not been measured.
- Fine-tuning on the speaker's own streams is the next step and has not been done. The data tools and the training script are written and checked.

## What is in this repository

- `README.md`: this write-up.
- `docs/`: the figures and the [full leaderboard](docs/leaderboard.md).

The code (benchmark harness, jury, live engine and overlay, training scripts) still changes from week to week, so it is not published yet. I am glad to walk through any part of it.

## Data and licences

No audio, datasets or model weights are in this repository.

- SADA is CC-BY-NC-SA and ESC-50 is CC-BY-NC, and GigaSpeechBench states no licence. All three are used for evaluation only.
- Common Voice Arabic is CC0.
- The text and figures in this repository are released under [CC BY 4.0](LICENSE.md): reuse them with credit.
- Cohere Transcribe Arabic, the NAMAA adapter, Qwen3-ASR and Jais are Apache-2.0. Audar is under its own community licence.

## Earlier phase

The first version (February 2026) compared 14 engines on one clip and built a three-layer pipeline for Gulf Arabic: FastConformer CTC, then a table of Gulf spelling rules, then masked-language-model rescoring with SaudiBERT. It also ran Whisper through CTranslate2, reaching up to 49 times real time with greedy decoding on the RTX 2060. Two findings from it shaped everything after: audio preprocessing made Whisper worse (WER 46.2% to 59.8%), and one clip cannot rank models.

## Cite this work

```
Omar Althobaiti. Sawt: a Saudi Arabic speech recognition benchmark and live captioning engine. 2026.
https://github.com/Omar0042/saudi-asr-benchmark
```

## نبذة بالعربية

<div dir="rtl">

«صوت» مشروع يقيس دقة أنظمة التعرف على الكلام في اللهجة السعودية، ويبني محرك ترجمة نصية مباشرة للبث يعمل على كرت شاشة بذاكرة 6 قيقابايت.

- قارنت النماذج المفتوحة والتجارية على نحو خمس ساعات من الكلام السعودي، بمقياس واحد وتطبيع واحد للنص.
- «لجنة» من نماذج مفتوحة تصل إلى دقة 91.8٪ على مستوى الحرف، وهذا يعادل Google Chirp 3 (91.6٪).
- نسبة النصوص المخترعة على الأصوات غير الكلامية نزلت من 95.5٪ إلى 0.8٪.
- الكلمات الإنجليزية داخل الجملة العربية ما زالت مشكلة لم يحلها أي نظام، وهي الخطوة القادمة.

</div>
