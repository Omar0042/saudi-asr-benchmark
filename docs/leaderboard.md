# Full leaderboard

Character accuracy (%) after the shared normaliser, higher is better. One row per distinct system; parameter sweeps of the same system are left out. A dash means the system was not run on that tier.

| System | SADA, 110 clips | SADA, 115 min | Saudi YouTube, 2.5 h | Common Voice, Gulf | Common Voice, MSA | Target clip, 1 min | Speed |
|---|---:|---:|---:|---:|---:|---:|---:|
| Jury (5 transcripts, 2 acoustic judges) | 88.0 | 92.1 | 91.8 | 97.3 | 97.6 | 85.1 | – |
| Audar-ASR-V1-Turbo + loop-gated re-decode | 87.1 | 91.2 | 88.4 | 96.0 | 96.6 | 84.4 | 2.9× |
| Audar-ASR-V1-Turbo | 87.1 | 89.2 | 87.5 | 96.0 | 96.6 | 84.4 | 2.9× |
| Cohere + NAMAA adapter + anti-deletion rescoring | 86.7 | 89.7 | 91.3 | 95.8 | 97.6 | 85.1 | – |
| ROVER voting over 4 systems | 86.6 | – | – | 96.0 | 96.9 | 84.8 | – |
| MBR voting over 4 systems | 86.6 | – | – | 97.0 | 97.5 | 84.4 | – |
| Cohere + NAMAA adapter, beam 5 | 85.3 | 88.7 | 90.6 | 96.4 | 97.5 | 84.4 | 8.4× |
| Jais-ASR, code-switch mode | 85.1 | – | – | 96.0 | 94.6 | 78.4 | 0.4× |
| Cohere Transcribe Arabic, live-engine recipe | 83.9 | 86.9 | 89.9 | 96.4 | 97.9 | 81.4 | 11.4× |
| Soniox (paid API) | 82.1 | – | – | 94.3 | – | 86.7 | 0.8× |
| Qwen3-ASR-1.7B + context prompt | 81.1 | – | – | 91.8 | 93.9 | 72.4 | 7.4× |
| Qwen3-ASR-1.7B | 80.5 | 85.4 | 90.2 | 92.2 | 93.6 | 76.1 | 3.0× |
| Voxtral-Mini-4B-Realtime-Arabic | 79.3 | – | – | – | – | 77.9 | 0.1× |
| Cohere Transcribe Arabic, default settings | 78.0 | – | – | 95.8 | 97.9 | 82.3 | 14.8× |
| Whisper large-v3, beam 5 | 71.8 | – | – | 91.6 | 94.1 | 65.5 | 6.3× |
| Community dialectal fine-tune of Cohere | 65.2 | – | – | 77.4 | 87.4 | 83.2 | 6.4× |
| Whisper large-v3-turbo, beam 5 | 63.6 | – | – | 92.0 | 91.4 | 80.7 | 11.3× |
| Whisper small + LoRA on 2.35 h of SADA | 60.4 | – | – | 78.1 | 83.4 | below 0 | 10.9× |
| wav2vec2 XLSR-53 Arabic | 59.1 | – | – | 84.8 | 92.1 | 61.1 | 40.0× |
| Whisper medium, Egyptian code-switch fine-tune | 50.4 | – | – | 77.0 | 82.7 | 60.5 | 5.1× |
| Whisper large-v3-turbo + LoRA on 2.35 h of SADA | 44.9 | – | – | 89.5 | 87.5 | 65.5 | 10.6× |
| Whisper small, no fine-tuning | below 0 | – | – | 84.0 | 72.3 | 40.0 | 6.7× |

Notes:

- **Tiers.** SADA is spontaneous Saudi and Gulf speech. Saudi YouTube is the 1,340-sentence Saudi set of GigaSpeechBench. Common Voice is clean read speech, kept as a regression check. The target clip is one minute of dialect with English mixed in.
- **Speed** is seconds of audio transcribed per second of compute, where it was measured: on an RTX 2060, or on the CPU for models that did not fit the card. Above 1× is faster than real time.
- **Below 0** means the character error rate was above 100%, which happens when a model falls into a repetition loop.
- The jury's settings were tuned on the 115-minute SADA tier, so its score there is not a held-out number.
