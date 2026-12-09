# Hephaestus: mrpheus use-case articles on real data (2026-12-09)

Task from Lucas: vignettes and website docs for all functions, with use cases, outputs and figures, downloading a sample PSG if needed.

## What was made

Six executed pkgdown articles in `vignettes/articles/` (not built into the package: `^vignettes/articles$` is in `.Rbuildignore`, so package size and `R CMD check` time are unchanged), registered in `_pkgdown.yml` under "Use cases on real data":

| Article | Functions |
|---|---|
| `uc-ingest-prepare` | `read_edf`, `read_annotations`, `prepare_psg`, `preprocess_psg`, `remove_dc`, `detect_powerline`, `notch_filter`, `bandpass_filter`, `detect_artifacts`, `correct_eog_regression`, `correct_eog_ica` |
| `uc-staging-spectral` | `stage_epochs`, `export_hypnogram`, `compute_band_power`, `compute_temporal_bandpower`, `compute_spectrogram`, `compute_swa` |
| `uc-spindles-so` | `compute_spindles`, `compute_slow_oscillations`, `compute_spindle_density`, `compute_so_spindle_coupling` |
| `uc-rem-limbs-arousals` | `detect_arousals`, `detect_rems`, `compute_rswa`, `detect_plms` |
| `uc-respiratory` | `detect_apneas`, `compute_ahi`, `summarise_ahi`, `compute_spo2`, `summarise_spo2`, `compute_odi`, `compute_hypoxic_burden` |
| `uc-cardiac` | `detect_qrs`, `compute_hr_signal`, `compute_hrv_sleep`, `compute_hrv_freq`, `compute_hrv_freq_windowed`, `read_philips_physlog` |

`palette_orpheus` is used in every figure. `read_philips_physlog()` and the QRS and RR steps on the scanner log are also in the existing `mri-physiology` vignette. The older guides (`getting-started`, `sleep-staging`, `eeg-preprocessing`, `spectral-analysis`) are unchanged and still use `eval = FALSE`.

## Data (`vignettes/articles/data/`, rebuilt by `data-raw/make_sample_data.py`)

Both are open PhysioNet databases, Open Data Commons Attribution License v1.0; the attribution is in `data/README.md` and in each article.

- `cap-plm5-excerpt.edf` (5.5 MB): CAP Sleep Database `plm5`, epochs 601 to 680 (REM, N2, N3). C4-A1 EEG, ROC-LOC EOG (converted from mV to uV), chin EMG, ECG, both tibialis anterior EMGs, ribcage and abdomen effort, SpO2. The 512 Hz channels were decimated (EEG to 128 Hz, EMG and ECG to 256 Hz). Scorer's stages in `cap-plm5-excerpt-stages.csv`.
- `ucddb002-excerpt.edf` (2.1 MB): UCDDB `ucddb002`, epochs 441 to 620, byte-for-byte slice of the 8 Hz respiratory channels plus C3A2 (kept only so `prepare_psg()` can count epochs). Scored stages and respiratory events in two CSVs.

Rejected: UCDDB's EEG/EOG/EMG (declared range 0 to 1, unit "NV": uncalibrated); CAP `plm1` (tibialis EMG so noisy, even band-passed, that `detect_plms()` found 664 leg movements in 40 minutes); other CAP PLM recordings had clean legs (median about 0.25 uV).

## Verified in the sandbox

- Every article renders (5 to 11 s each, 33 figures in all) and one was built through `pkgdown::init_site()` and `build_article()` with no errors; figures looked at: raw signals, EOG correction, spectrogram, limb movements.
- Staging against the scorer on the excerpt: 90% agreement, kappa 0.85 (one short excerpt, not an accuracy claim).
- Respiratory detector against the technologist's scoring on the 90-minute excerpt: 35 detections, all inside scored events (precision 1.00), 35 of 70 scored events found (sensitivity 0.50); no events typed as apneas although 7 were scored. AHI 26.2 per hour against an ODI of 37.5.
- Spindle to slow-oscillation coupling on the excerpt is weak and not significant (N2 mean vector length 0.105, Rayleigh p 0.62); the article says it illustrates the output.
- Whole suite: 38 files, 570 tests, 1667 expectations, 0 failures. `pkgdown::check_pkgdown()`: no problems.

## Bug found and fixed

`correct_eog_ica()` subtracted `S_bad %*% t(A[, bad])`, but fastICA's model is `X = S %*% A` (A is components by channels). On a known blink mixture it left blink correlations of -0.52, 0.01 and 0.44 across three channels; the fix (`A[bad, , drop = FALSE]`, no transpose) leaves 0, 0.01 and 0. New test in `test-correct_eog.R` fails on the old code and passes on the fix. The earlier ICA tests only checked shapes and a weak "correlation went down".

## Limits and things noticed (not changed)

- `prepare_psg()` needs an EEG channel to count epochs, so a recording with none (respiratory polygraphy) cannot be prepared.
- `bandpass_filter()` fails with "computationally singular" for very low or narrow bands (0.01 Hz high-pass, 0.3 to 1 Hz, 0.3 to 1.5 Hz at 128 Hz). The slow-oscillation figure averages the raw EEG instead. A guard would help.
- Default channel patterns miss real labels: CAP `DX1`/`SX1` and `TIB` (leg), `TORACE`/`ADDOME` (effort), `Flusso` (airflow); UCDDB `Lefteye`/`RightEye` (EOG) and `ribcage`. The articles use the pattern arguments; adding patterns to the defaults is a separate decision. UCDDB lists lowercase `abdo`, which now has evidence.
- UCDDB's body-position coding is not documented, so AHI by position is not shown; the article says why.
- `read_edf(only_header = TRUE)` prints as a plain list (no print method for `mrpheus_edf_header`).
- The articles show output as the functions give it: experimental functions print their once-per-session message.

## Commit state

Not committed. Files: the six articles, the data folder (7 files), `data-raw/make_sample_data.py`, `R/correct_eog.R`, `tests/testthat/test-correct_eog.R`, `NEWS.md`, `_pkgdown.yml`, and this log. The first three groups came as a zip (binary data cannot be written with the file tool). Not yet run on Lucas's machine or in CI: the pkgdown workflow builds the articles on the runner, which needs `ggplot2` (already in `Config/Needs/website`) and the installed package.
