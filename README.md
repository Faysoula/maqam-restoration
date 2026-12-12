# Maqam-Preserving Restoration of Historical Arab Music Recordings

<p align="center">
  <a href="https://faysoula.github.io/listening-library/"><img src="https://img.shields.io/badge/%E2%96%B6%20Listen%20to%20the%20restorations-faysoula.github.io%2Flistening--library-1F2050?style=for-the-badge" alt="Listen to the restorations"></a>
</p>

<p align="center"><b>Start here: <a href="https://faysoula.github.io/listening-library/">hear the results</a>.</b><br>
All 53 real Arabic 78s from our test set, in every version (the original, Aalto and our Models 1–5) at the same loudness, with spectrograms and a step-by-step look at how the model cleans a record.</p>

---

CMPS 364 Advanced Machine Learning, American University of Beirut, Fall 2026
Faysal Elestwani · Leen Samidi · Wassim Al Harake

Early Arab music survives mostly on 78 rpm records full of hiss, crackle and clicks. Deep-learning restorers exist, but
they were trained and tested on Western music. Arabic maqam uses quarter tones that fall between the notes of the
Western scale, so a restorer could remove the noise **and** bend those notes. We train restoration models on Arabic
music, fine-tune them on real damaged Arabic 78s, and measure both noise removal and maqam fidelity. We compare them
with the state-of-the-art pretrained restorer from Aalto University (Moliner & Välimäki, 2022).

**Links:** [listening gallery](https://faysoula.github.io/listening-library/) ([code](https://github.com/Faysoula/listening-library)) ·
[blind listening test](https://faysoula.github.io/listening-test/) ([code](https://github.com/Faysoula/listening-test)) ·
[trained weights](https://drive.google.com/drive/folders/1XAwMLHnlZRjfeNKx6jfrTnDfvBrpFa7-?usp=sharing)

## Main results

53 real Arabic 78s (17 light, 20 medium, 16 heavy damage) and 200 clips with simulated damage, all held out from training.

| Method | SI-SDR gain, simulated (dB) ↑ | Noise floor, real 78s, mean (dB) ↓ | Noise floor, heavy, median (dB) ↓ | Pull to Western notes (cents) ↓ | Listeners: chance of beating the original 78 |
|---|---|---|---|---|---|
| Noisy input | 0.0 | 0.0 | 0.0 | 0.95 | |
| Spectral gating | 1.6 | −2.9 | | 0.81 | |
| Aalto (pretrained) | 10.2 | −3.5 | −6.6 | 0.45 | 88% |
| Model 1: mask U-Net | 11.0 | −4.4 | −9.3 | 0.40 | not tested |
| Model 2: phase-aware U-Net | **11.2** | −4.0 | −8.8 | 0.43 | 81% |
| Model 3: Aalto fine-tuned on Arabic | 11.0 | −3.1 | −5.2 | 0.42 | 88% |
| Model 4: Model 2 + real 78s (Noisier2Noise) | 10.8 | −4.5 | −9.4 | 0.43 | 87% |
| Model 5: Model 2 + more real record noise | 10.9 | **−4.6** | **−9.6** | **0.39** | not tested |
| *Westernizer (positive control)* | | | | *36.6* | |

- **No model bends the quarter tones.** Every restorer's pull toward Western notes is under half a cent, against 36.6 cents for a control that snaps every quarter tone to the Western grid.
- **On heavy damage, our U-Nets leave less noise than Aalto:** 1.1–1.3 dB less, record by record (median of paired differences, 13 of 16 heavy records, p ≤ 0.003). On light and medium damage they roughly tie.
- **Blind listening test (39 listeners, 518 votes):** every restoration is clearly preferred to the original 78. Model 4, Aalto and Aalto fine-tuned on Arabic are statistically tied, and listeners clearly hear the real-78 fine-tuning (Model 4 beats Model 2 by 29 votes to 7, Holm-corrected p = 0.002). On heavy records listeners favour Aalto, even though it leaves more noise: removing more noise is not the same as sounding better.
- **BABE-2 pilot (extension):** running the generative restorer BABE-2 after Model 5 brings back much of the 5–11 kHz band that 78s lose, without Westernizing (−1.0 cents) or adding noise, but it takes about 100 GPU-seconds per second of audio, and it was not in the listening test.

## Repository layout

```
notebooks/
  1_data_and_baselines.ipynb          1. Setup · 2. Data · 3. Metrics, test set and baselines (spectral gating, Aalto)
  2_models.ipynb                      4. Models 1–5 (training, scoring, head-to-head) · 4.7 live demo (Gradio)
  3_listening_test_and_evidence.ipynb 5. Listening test (clips + analysis) · 6. Evidence checks · 7.1 gallery export
  4a_babe2_pilot.ipynb                Extension: BABE-2 after Model 5 (synthetic maqam melodies + 16 heavy real 78s)
  4b_routing_analysis.ipynb           Extension: damage-based routing between Model 5, Aalto and BABE-2
  4c_router_tool.ipynb                Extension: the router as a tool (damage scorer → Model 5 → BABE-2 + pitch guard)
drive/                                small files from the project's Google Drive folder, in the same layout
  splits/  meta/                      which records and clips went into train / validation / test, screening scores
  data/testset44/                     the fixed test set: simulated pairs, synthetic maqam melodies, real 78 excerpts
  results/                            every score table behind the report (per clip and per record), training logs,
                                      listening-test results and anonymised votes, evidence checks
  babe2_pilot/                        BABE-2 pilot, routing and router results
requirements.txt                      exact package versions (Google Colab)
```

Every notebook keeps its outputs, so the results can be read without running anything.

## Data

| Data | Used for | Source |
|---|---|---|
| 228 Arabic 78 rpm sides (53 test, 175 fine-tuning) | real damaged records; test set and Models 4–5 | [Great 78 Project](https://great78.archive.org/), Internet Archive (list in `drive/meta/real78_list.csv`, split in `drive/splits/real78.csv`) |
| Gramophone Record Noise Dataset | real record noise for simulated damage | [Aalto University](https://research.spa.aalto.fi/publications/papers/icassp22-denoising/) |
| Ar-MGC (takht, layali, qasa'id, muwashahat) | clean Arabic music | [Kaggle: araraltawil/audio-classifier](https://www.kaggle.com/datasets/araraltawil/audio-classifier) |
| Maqam in Holy Quran | clean recitation (quarter-tone maqams) | [Kaggle: murtadhanajim/maqam-in-holy-quran-dataset](https://www.kaggle.com/datasets/murtadhanajim/maqam-in-holy-quran-dataset) |
| Arab-Andalusian corpus | clean music (capped at 20%) | [Zenodo 1291776](https://zenodo.org/records/1291776) |
| Free Music Archive (13 tracks) | clean music | [FMA](https://github.com/mdeff/fma) |
| Maqam tunings (Cairo Congress 1929) | exact pitches for the synthetic test melodies | [DiArMaqAr](https://diarmaqar.net), AUB Music Intelligence Lab |

Notebook 1 downloads all of these itself. The audio is not in this repository: it belongs to its owners, and the
project folder is several GB. Respect each source's terms of use.

## Models and third-party code

| Name | What it is | Code |
|---|---|---|
| Aalto | pretrained restorer (two U-Nets: noise estimate, then refinement) | [eloimoliner/denoising-historical-recordings](https://github.com/eloimoliner/denoising-historical-recordings) (Moliner & Välimäki, ICASSP 2022) |
| Model 1 | one U-Net that predicts a mask over the spectrogram | ours |
| Model 2 | Model 1 made phase-aware (complex mask) with a multi-resolution STFT loss | ours |
| Model 3 | Aalto fine-tuned on Arabic music | Aalto's code, our training loop |
| Model 4 | Model 2 fine-tuned on real Arabic 78s with Noisier2Noise, using run-in groove noise | ours |
| Model 5 | Model 2 fine-tuned like Model 4, with 838 s of noise mined from whole training records (vs 39 s of run-in noise) | ours |
| BABE-2 | generative (diffusion) restorer, used only in the pilot | [eloimoliner/BABE2-music-restoration](https://github.com/eloimoliner/BABE2-music-restoration) (Moliner et al.) |
| MaqamNet | maqam classifier, used as a judge in section 3.4 | [Music-Intelligence-Lab/maqamnet](https://github.com/Music-Intelligence-Lab/maqamnet) |
| CREPE | pitch tracker behind the drift and pull metrics | [torchcrepe](https://github.com/maxrmorrison/torchcrepe) (Kim et al., 2018) |
| Spectral gating | baseline | [noisereduce](https://github.com/timsainb/noisereduce) |

**Trained weights:** https://drive.google.com/drive/folders/1XAwMLHnlZRjfeNKx6jfrTnDfvBrpFa7-?usp=sharing

| File | Model |
|---|---|
| `checkpoints/unet_best.pt` | Model 1 |
| `checkpoints/unet2_best.pt` | Model 2 |
| `checkpoints/aalto_arabic/best/` | Model 3 (TensorFlow checkpoint) |
| `checkpoints/unet2_real78_best.pt` | Model 4 |
| `checkpoints/unet2_real78_more_noise_best.pt` | Model 5 |
| `checkpoints/maqamnet.pt` | MaqamNet judge |

Aalto's pretrained weights and BABE-2's checkpoint are downloaded from their authors by the notebooks.

## How to run

Everything runs in **Google Colab** (a free T4 GPU is enough). Each notebook reads and writes the project folder
`My Drive/maqam-restoration/` (the `ROOT` setting in its first cell). Every expensive step saves its result there and is
skipped the next time, so re-running only does new work.

**Option A: check our results with the trained weights (no training).**
1. Create `My Drive/maqam-restoration/` and put the trained weights above into its `checkpoints/` folder.
2. Open `notebooks/1_data_and_baselines.ipynb` in Colab (*Runtime → Change runtime type → T4 GPU*) and run it. It downloads the data, builds the fixed test set and scores the baselines (this can take a few hours the first time, mostly downloading and decoding audio).
3. Run `2_models.ipynb`. Its first cell loads notebook 1 automatically. All `TRAIN_* = False` flags are already set, so it loads the weights, scores each model on the test set once (20–40 min per model) and prints the results table (cell "All models on the same fixed test set; only Model 5 needs to be scored").
4. Run `3_listening_test_and_evidence.ipynb` (no GPU). To repeat the listening-test analysis (5.2), copy `drive/results/listening_test/` from this repository into the same place in Drive (it has the anonymised votes and the answer key). Run 5.2 before section 6.
5. The extensions are optional: `4a_babe2_pilot` (about 6.6 GPU hours on a T4), then `4b_routing_analysis` (no GPU, uses the pilot's saved audio), then `4c_router_tool` (T4; BABE-2 takes about 20 minutes per 12 s of audio).

**Option B: retrain everything.** Same order, but set the flags in `2_models.ipynb` to `True`: `TRAIN_UNET` (Model 1),
`TRAIN_UNET2` (Model 2, about 2 h), `TRAIN_AALTO` (Model 3, 5,000 steps), `TRAIN_REAL78` (Model 4, about 1.5 h) and
`TRAIN_MORE_NOISE` (Model 5, 3,000 steps). Each training cell can be stopped and run again: it continues from its last
checkpoint. Run only one Colab session on the project folder while anything trains, because two sessions overwrite
each other's checkpoints.

**Notes**
- Seeds are fixed (`SEED = 42`), but the data sources can change over time, so a rebuilt dataset may differ slightly. `drive/splits/` lists exactly which records and clips we used.
- Kaggle may ask for credentials the first time notebook 1 downloads its datasets.
- TensorFlow (Aalto, Model 3) and PyTorch share the GPU in `2_models`. If the GPU runs out of memory, restart the session and run again: cached steps are skipped.
- `requirements.txt` lists the exact versions we ran on Colab. The notebooks install the packages Colab lacks.
