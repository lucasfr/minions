# Handoff: mrpheus Phase 2, the research layer (six functions, no tests yet)

**Minion:** Hephaestus
**Date:** 2026-12-08 (one chat)
**Chat:** HEPHAESTUS - mrpheus Phase 2 research layer (title proposed; Lucas applies it from the chat menu)
**Continues:** `2026-12-07-hephaestus-mrpheus-phase1-handoff.md`, `2026-11-30-morpheus-mrpheus-psg-metrics-roadmap.md` (the plan; read from the Morpheus chat that wrote it, see the note at the end)
**Repo touched:** `mrpheus` (working tree, not committed). Read only: `hypnos`.
**Requested by Lucas:** "Can you implement the phase 2 4 analyses without tests for now?" So the code and docs are written and **no tests were written**. This log is the handoff for the testing.

## Status in one paragraph

The four Phase 2 analyses are implemented as six exported functions, documented, listed in the README, `DESCRIPTION`, pkgdown and NEWS, and written to Lucas's working tree. They were run on synthetic signals with known structure and gave the expected results. They have **no tests**, are **not validated** against any reference, and are marked experimental everywhere (each function says so once per session). The parity-tested `compute_spindles()` and `compute_slow_oscillations()` were not touched. Existing suite in the sandbox with the new code: unchanged (32 files, 492 tests, 1374 expectations, 0 failures). Sandbox `R CMD check`: tests OK, Rd and code/documentation checks OK, the usual locale WARNING and size NOTE only.

## What exists

| Function | File | What it does |
|---|---|---|
| `compute_swa()` | `R/compute_swa.R` | SWA (0.5 to 4 Hz absolute power per epoch from `compute_band_power(relative = FALSE)`) by stage, by hour since sleep onset, and a decay across the night: the log-linear fit of SWA against time over NREM epochs (slope per hour, half-life, R squared). |
| `compute_spindle_density()` | `R/compute_spindle_density.R` | Spindles per minute of each stage (and NREM) from the `compute_spindles()` tibble, with a slow and fast split at `split_hz` (default 13.5 Hz). |
| `compute_so_spindle_coupling()` | `R/compute_so_spindle_coupling.R` | For each spindle the slow-oscillation phase at its peak (same FIR band-pass as `compute_slow_oscillations()`, then `gsignal::hilbert`), whether it is inside a detected SO, and per stage the circular mean phase, mean vector length, Rayleigh p (Zar approximation) and the share of SOs with a spindle. Phase 0 is the positive peak. |
| `detect_rems()` | `R/detect_rems.R` | Rapid eye movements in REM epochs from the EOG (difference of two channels, or one): swings of at least 50 uV within 0.5 s; REM density per minute; phasic REM share by 3 s mini-epochs. |
| `compute_rswa()` | `R/compute_rswa.R` | RSWA from chin EMG in 3 s mini-epochs: phasic bursts (0.1 to 5 s, 4 times background), tonic (2 times background), AASM epoch rules, SINBAR percentages, with `exclude_events`. |
| `compute_hypoxic_burden()` | `R/compute_hypoxic_burden.R` | Azarbarzin 2019 hypoxic burden from `detect_apneas()` events and SpO2: baseline = highest SpO2 in the 100 s before the event end; search window from the ensemble average aligned at the event end (between the two maxima around its minimum); area summed and divided by `tst_hours`. |

Helpers reused (no new package): `.psg_signal()`, `.check_staging()`, `.events_table()`, `.window_apply()`, `.true_runs()`, `.mne_fir_bandpass_design()`/`.mne_fir_apply()`, `bandpass_filter()`, `gsignal::hilbert`, `compute_band_power()`.

**Files changed** (all in `mrpheus`): six new `R/` files above; six new `man/*.Rd` pages; `NAMESPACE` (six exports); `_pkgdown.yml` (new "Research metrics" section); `DESCRIPTION`; `README.md`; `NEWS.md`. `man/mrpheus-package.Rd` was **not** regenerated: roxygen in the sandbox wrote `<U+00E7>` for "ç" (locale), so it stays as it is until Lucas runs `devtools::document()` (it also still lacks the Phase 1 wording).

## Decisions made by Hephaestus (each can be changed)

- Spindle split default 13.5 Hz, the midpoint of `compute_spindles()`'s 12 to 15 Hz band; use about 12 Hz with a wider detection band. It is an argument.
- SWA decay is a log-linear fit over NREM (N2, N3) epochs, not a two-process model fit; the slope is of log power (power falls twice as fast as amplitude).
- Coupling phase convention: 0 degrees is the positive SO peak (up state), plus or minus 180 the negative peak; phase statistics over spindles inside a detected SO by default (`in_so_only`).
- REM detection is an amplitude-and-rise-time rule on the EOG difference, with a window of `max_rise_s`; it needs no new dependency.
- RSWA: background = 5th percentile of NREM 3 s mini-epoch level (the STREAM idea), an automated stand-in for "the minimum amplitude in NREM"; tonic ratio default 2 (SINBAR), 1 is the literal AASM wording; mini-epoch level is the median of 0.1 s RMS windows so brief bursts do not make it tonic.
- Hypoxic burden: the original method (event-end alignment, 100 s baseline, ensemble search window), not the later automatic-desaturation variants; a default window of -10 to 60 s when fewer than 10 usable events.

## Rules checked against public sources

- **RSWA** (AASM manual 2.x as quoted in several papers; SINBAR; STREAM): tonic = at least 50% of a 30 s REM epoch with chin EMG above the minimum NREM amplitude; phasic = at least 5 of 10 mini-epochs of 3 s with bursts of 0.1 to 5 s at least 4 times the background; SINBAR tonic uses 2 times the background; percent phasic = positive mini-epochs over REM mini-epochs; "any" = phasic or tonic, counted once; STREAM background = 4 times the 5th percentile of the NREM variance. The roadmap's Frauscher 2012 reference was not opened.
- **Hypoxic burden** (Azarbarzin 2019 and the 2023 follow-up): baseline = maximum SpO2 in the 100 s before the end of each event; curves aligned at the event end and averaged; search window = between the two maxima around the minimum; HB = sum of areas divided by total sleep time (% min per hour).
- Not checked against originals: the SO-spindle coupling conventions, the REM detection criteria (AASM: sharp, irregular, conjugate deflections with an initial deflection under 500 ms), the citations the roadmap lists (Terzano, Thomas), CAP and CPC are Phase 3 and not done.

## What was checked (sandbox smoke run, synthetic, not saved)

- SWA: EEG at 1.5 Hz with amplitude 60 decaying with a 1.5 h time constant: decay slope -1.33 per hour (power), half-life 0.52 h, R squared 0.999; stage means ordered as built.
- Spindle density: hand-made spindle table: densities and the 13.5 Hz split correct (for example 4 spindles in 7 min of N2 = 0.571 per minute, 2 slow, 2 fast).
- Coupling: 0.8 Hz SO (amplitude 50) with 13.5 Hz Gaussian-envelope spindles (amplitude 40) on every fifth SO: 191 spindles found by `compute_spindles()`, all in an SO; on the positive peaks mean phase 1.3 degrees, mean vector length 0.96, Rayleigh p about 1e-117; on the negative peaks 178.9 degrees, 0.92; 19.9% of SOs carry a spindle.
- REM: two EOG channels with 80 uV conjugate saccades every 7 s in REM epochs: 84 events for 41 saccades (each fixture saccade has a rise and an abrupt return, both counted), density 16.8 per minute.
- RSWA: background 1.7 uV; one epoch at 3 times the background is tonic (10 of 10 mini-epochs); one epoch with a 0.5 s burst of 12 uV sd in every mini-epoch is phasic and not tonic. Limitation seen: the tonic epoch is also phasic, because fluctuations of sustained activity pass 4 times the background for short stretches.
- Hypoxic burden: 12 events each with a 6-point half-sine dip of 30 s after the event end: area per event 1.91 % min (as the integral gives), burden 91.6 % min per hour for 0.25 h of sleep; derived window -20 to 29 s.

## Not verified

- No tests. Sandbox only; Lucas's `devtools::test()` and `devtools::check()` not yet run on this work (the existing 32 files should be unaffected).
- Byte comparison with the tested copy was done for three files only (`R/compute_rswa.R`, `R/compute_hypoxic_burden.R`, `NEWS.md`: identical). The other new R files, the Rd pages, `NAMESPACE`, `_pkgdown.yml`, `DESCRIPTION` and `README.md` were written from the printed text and not compared.
- Not run in WebAssembly. Run time on a full night not measured; `compute_rswa()` makes about 580,000 0.1 s windows for 8 h, `detect_rems()` and `compute_swa()` are lighter.
- Nothing validated against reference data or another implementation; no real recording was used.

## Tests (written 2026-12-09)

Written in a later run, in the style of the Phase 1 tests: synthetic recordings built in the test files (shared builders for the psg, SpO2 and staging in `tests/testthat/helper-resp-fixtures.R`; the EEG, spindle, EOG, EMG and SpO2 builders are in the files that use them), no saved harness. Files: `test-compute_swa.R`, `test-compute_spindle_density.R`, `test-compute_so_spindle_coupling.R`, `test-detect_rems.R`, `test-compute_rswa.R`, `test-compute_hypoxic_burden.R`.

**Results in the sandbox.** The six files: 77 tests, 290 expectations, 0 failures. Whole suite: 38 files, 569 tests, 1664 expectations, 0 failures (it was 32, 492 and 1374). `pkgdown::check_pkgdown()`: no problems. 112 mutations (each rule of the six functions put back out one at a time) were run; 7 survived the first pass: six were gaps in the tests (now covered and re-run) and one was dead code (removed). Written into the laptop clone (`/Users/lucas/...`); five of the changed files (`R/compute_swa.R`, `R/detect_rems.R`, `NEWS.md`, `test-compute_so_spindle_coupling.R`, `test-compute_hypoxic_burden.R`) were compared byte for byte with the tested copy and are identical; the other four test files were not compared. Not yet run on Lucas's machine.

**What the tests found and changed.**
- `compute_swa()` gave every hour the same `nrem_minutes` and `mean_swa`: inside the `tibble()` call, the column `hour` hid the vector `hour` used by the next column. Fixed by renaming the outer variable (`hr_of`).
- `detect_rems()` had a redundant `abs()` on the amplitude (a maximum minus a minimum is never negative); removed.

**Behaviour the tests document.**
- Sustained activity near 3.5 times the background also registers as phasic in `compute_rswa()` (its fluctuations pass 4 times the background); pinned by a test so it stays visible.
- The Butterworth band-pass used by `detect_rems()` becomes ill-conditioned for very narrow or very low bands (a 0.01 Hz high-pass, or 0.3 to 1 Hz, fails with "computationally singular"); the tests keep to 0.3 to 2 Hz or wider. This is a property of `bandpass_filter()` and worth a guard.
- `detect_rems()` measures a swing as 0.8 to 1.0 of its nominal size after filtering and decimation, and counts a saccade and an abrupt return as two events; the fixtures return slowly so each saccade is one event.
- The hypoxic burden window includes both end points (a window of -10 to 40 s is 51 s).

**Not pinned.** `highpass_hz` in `detect_rems()` and the decimation (`target_rate_hz`), which only change speed or an untested edge, and the exact edge shift of half a sample in event timing.

The checklist in the "To pick up: write the tests" section below is now done; Phase 3, validation and the other open items are unchanged.

## To pick up: write the tests (done 2026-12-09, see above)

Same method as for Phase 1: synthetic recordings built in the tests (reuse `tests/testthat/helper-resp-fixtures.R` builders where they fit), each rule put back out one at a time to confirm a test fails. The smoke fixtures above are the starting point. Rules each file should pin:

- **`test-compute_swa.R`**: absolute band power per epoch in the right units for a known sine; by-stage means and minutes; sleep onset at the first non-wake epoch and `NA` before it; hours and `relative_to_first`; decay slope of a known exponential (power slope = 2 / amplitude time constant), half-life, R squared; no decay with fewer than `min_epochs` or a single time; NREM stages argument; wrong staging length; no EEG channel.
- **`test-compute_spindle_density.R`**: densities per minute of a hand-made table; stage assigned from `peak_s` (and from `epoch` without it); the split is strict below `split_hz`; the NREM row (N1 to N3); stages with no minutes give `NA`; spindles outside the recording ignored; bad inputs refused.
- **`test-compute_so_spindle_coupling.R`**: phase 0 at positive peaks and plus or minus 180 at negative peaks; `in_so` boundaries; circular mean across the 180 degree wrap; mean vector length 0 for evenly spread phases and near 1 for equal ones; Rayleigh p small for clustered and large for uniform, `NA` below two spindles; `in_so_only` on and off; per-stage split and `ALL` without staging; `pct_so_with_spindle`; channel default from the spindles table.
- **`test-detect_rems.R`**: a conjugate pair detected and a common-mode swing (same sign in both channels) cancelled; one channel alone; amplitude and rise-time limits (a slow swing is not a REM); `min_interval_s` keeps the larger; only REM epochs; density per minute and the phasic mini-epoch share; band-pass limits; mismatched rates refused; no EOG channel.
- **`test-compute_rswa.R`**: background from NREM and `background_uv` override; tonic at the ratio and not just below it; phasic burst duration limits (0.1 and 5 s); burst in a mini-epoch makes it phasic and not tonic; the AASM epoch rules (5 of 10, 50%); `exclude_events` removes mini-epochs from counts and shares; `tonic_ratio = 1` literal wording; no NREM and no `background_uv` refused; REM only.
- **`test-compute_hypoxic_burden.R`**: area of a known dip equals the integral; baseline is the maximum of the previous 100 s; the ensemble window picks the two maxima around the minimum; `search_window` override; fewer than `min_events` uses the default with a note; events with too few valid samples are excluded; dropouts outside `range`; division by `tst_hours`; accepts the `detect_apneas()` list or its table; no SPO2 channel refused.

Also worth a test for the limitation seen in RSWA (sustained activity counted as phasic) so it stays visible.

## Known gaps and judgment calls to revisit when validating

- REM detection does not separate blinks or slow eye movements and counts a saccade and its return as two events when the signal steps back abruptly; it has no conjugacy check beyond using the channel difference; amplitude 50 uV is a guess for filtered EOG.
- RSWA excludes only what is passed in `exclude_events`; it does not detect artefacts or arousal-related EMG itself.
- SWA is absolute power in the units of `compute_band_power(relative = FALSE)`; a per-NREM-episode decay is not implemented.
- Coupling uses the Hilbert phase of an FIR band-passed signal at the spindle peak; it does not do event-locked averaging or a modulation index.
- Hypoxic burden depends on `detect_apneas()` events, which are unvalidated; the roadmap says it should wait for validated events.
- Phase 3 (K-complexes, 1/f slope, CPC, CAP, nonlinear HRV, staging agreement) and the roadmap's unassigned items (EMG and ECG artefact detection, nocturnal heart-rate dip) are not started.

## Commit state

- Not committed. Suggested: one commit for the six functions and their docs: `✨ feat: add Phase 2 research metrics (experimental)`. The 17 files: `R/compute_swa.R`, `R/compute_spindle_density.R`, `R/compute_so_spindle_coupling.R`, `R/detect_rems.R`, `R/compute_rswa.R`, `R/compute_hypoxic_burden.R`, `man/` pages for the same six, `NAMESPACE`, `_pkgdown.yml`, `DESCRIPTION`, `README.md`, `NEWS.md`. Run `devtools::test()` and `devtools::check()` first; if `check()` reports a stale package Rd, run `devtools::document()`.
- hypnos does not call any of these functions, so `pending-wiring.md` is unchanged.
- Version stays 0.2.0 by Lucas's choice.

## Note on the roadmap file

The roadmap log is not in the `/Users/lucasfranca/.../minions` clone; it was read from the Morpheus chat that wrote it. Reconcile the two clones before committing.
