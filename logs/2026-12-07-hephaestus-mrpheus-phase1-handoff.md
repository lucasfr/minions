# Handoff: mrpheus Phase 1, steps 2 to 4 (respiratory events, limb movements, HRV)

**Minion:** Hephaestus
**Date:** 2026-12-07 (one chat)
**Chat:** HEPHAESTUS - mrpheus Phase 1 steps 2 to 4 (title proposed; Lucas applies it from the chat menu)
**Continues:** `2026-11-30-hephaestus-mrpheus-phase0.md` (Phase 0 and the Phase 1 step 1 section, `detect_arousals()`), `2026-11-30-morpheus-mrpheus-psg-metrics-roadmap.md` (the plan; see the note at the end about where that file is)
**Repo touched:** `mrpheus` (working tree, not committed). Read only: `hypnos`.
**Requested by Lucas:** "Please implement them and leave any testing for later." So the code and docs were written first and **no tests were written then**; the tests were written in a later run (see "Tests").

## Status in one paragraph

`detect_apneas()` (real), `summarise_ahi()` (new), `compute_odi()` (real), `detect_plms()` (new) and `compute_hrv_sleep()` (real) are written, documented and exported, and are in Lucas's working tree, not committed. They were run on synthetic signals with known events and gave sensible results, and since then have synthetic-signal tests (see "Tests"); they are **not validated** against any expert scoring. Lucas's own `devtools::check()` (as CRAN, vignettes rebuilt) and `devtools::test()` passed on his machine on 2026-12-08, with the same 996 expectations as the sandbox (see "Not verified"). Everything is marked experimental in the help pages, README, `DESCRIPTION`, pkgdown and NEWS, and each function says so once per session.

## What exists

| Function | File | What it does |
|---|---|---|
| `detect_apneas()` | `R/detect_apneas.R` | AASM apneas (airflow amplitude down at least 90% for at least 10 s) and hypopneas (down at least 30% for at least 10 s, with a desaturation or an arousal) on the continuous airflow signal. Hypopnea rule as an argument: `"aasm_recommended"` (default; 3% or arousal) or `"aasm_acceptable"` (4%, no arousals). Apneas typed obstructive, central or mixed when an effort channel exists. Takes `arousals`, `staging`, an SpO2 channel (first `SPO2` channel by default) and an effort channel (first `EFFORT` by default). |
| `compute_ahi()` | same | Unchanged since the earlier fix: counts only `apnea` and `hypopnea` rows. |
| `summarise_ahi()` | same | AHI for all sleep, NREM, REM, and with a position channel supine, non-supine, left, right, prone. Position coding is an argument, default SHHS (0 right, 1 left, 2 supine, 3 prone). |
| `compute_odi()` | same | ODI from the raw SpO2 signal (not from `compute_spo2()`, whose per-epoch output is too coarse). Returns a number with the desaturations as attribute `"events"`. |
| `detect_plms()` | `R/detect_plms.R` | Leg movements on tibialis EMG (8 uV above rest to start, under 2 uV for 0.5 s to end, 0.5 to 10 s long; two legs less than 5 s apart count once) and periodic series (at least 4 movements, 5 to 90 s between onsets). Excludes movements within 0.5 s of respiratory events and in wake. PLM index and PLM-arousal index per hour of sleep. |
| `compute_hrv_sleep()` | `R/compute_hrv_sleep.R` | RR intervals from `detect_qrs()`, implausible and ectopic-looking intervals rejected; per stage: mean RR and HR, SDNN, RMSSD, pNN50, and LF and HF power and their ratio (from stretches of one stage of at least 2 minutes, spline-interpolated to 4 Hz). |

Shared internal helpers (all in `R/detect_apneas.R` unless noted): `.amplitude_reduction()`, `.causal_quantile()`, `.join_runs()`, `.event_desaturation()`, `.apnea_subtype()`, `.check_staging()`, `.arousal_starts()`; `.window_apply()`, `.true_runs()` and `.rel_to_median()` are in `R/detect_arousals.R`; `.leg_movements()` and `.running_median()` are in `R/detect_plms.R`; `.hrv_stage_bands()` and `.rr_band_power()` are in `R/compute_hrv_sleep.R`; `.psg_signal()` is in `R/prepare_psg.R`.

**Files changed this step** (all in `mrpheus`): `R/detect_apneas.R` (rewritten), `R/detect_plms.R` (new), `R/compute_hrv_sleep.R` (rewritten), `man/detect_apneas.Rd`, `man/detect_plms.Rd` (new), `man/summarise_ahi.Rd` (new), `man/compute_odi.Rd`, `man/compute_hrv_sleep.Rd`, `NAMESPACE` (exports `detect_plms`, `summarise_ahi`), `_pkgdown.yml`, `DESCRIPTION`, `README.md`, `NEWS.md`, and two test files edited to remove tests that pinned the old stubs: `tests/testthat/test-prepare_psg-types.R` (the "still warns and returns NA" tests and the stub half of the `detect_apneas()` test) and `tests/testthat/test-compute_ahi.R` (the test that fed the stub's output to `compute_ahi()`).

## Behaviour changes to know about

- `detect_apneas()`: `desaturation_threshold` now defaults to `NULL` (3 for the recommended rule, 4 for the acceptable one); `spo2_channel` now defaults to the first `SPO2` channel instead of none; the events table gains `subtype`, `arousal`, `stage`; the summary gains `n_obstructive`, `n_central`, `n_mixed`; many new arguments (`effort_channel`, `arousals`, `staging`, `hypopnea_rule`, `window_s`, `step_s`, `baseline_s`, `baseline_quantile`, `apnea_share`, `merge_gap_s`, `arousal_window_s`, `desaturation_lag_s`, `spo2_range`). The stub's "is a stub" warning is gone, replaced by a once-per-session "experimental" message.
- `compute_odi()`: new arguments `staging`, `range`, `baseline_s`, `min_duration_s`, `max_duration_s`, `merge_gap_s`; returns a number with an `"events"` attribute.
- `compute_hrv_sleep()`: new columns `n_beats`, `mean_hr_bpm`, `pnn50_pct`; new arguments `max_rr_change`, `min_segment_s`; one row per stage present (or one row, `ALL`, with no staging).

## Decisions made by Hephaestus (each can be changed)

Lucas had not answered the roadmap's open decisions and said he is happy to go with this minion's judgment.

- Default hypopnea rule: AASM recommended (rule 1A: 30% drop with at least 3% desaturation or an arousal); 4% (rule 1B) is the alternative.
- Manual version: Version 3 (AASM, February 2023). The rules were checked against secondary sources quoting version 2.1 (the manual is paywalled).
- PLM criteria: AASM, not WASM.
- Validation data stays out of the repo, in `data-raw/` scripts only.
- ODI: common clinical definition (the AASM manual does not define it); computed from the raw SpO2 signal.
- Amplitude measure for airflow and effort: RMS of the demeaned signal in 4 s windows every 1 s (not breath-by-breath detection). Baseline: the 75th percentile of that amplitude over the previous 120 s.
- An event counts as an apnea when at least 60% of its windows reach the 90% drop (`apnea_share`), not the AASM "90% of the event", because the windows smooth the edges of an event.

## What was checked, and the results

A smoke run in the sandbox on synthetic signals (script was in `/tmp`, **not saved**; its set-up is below so it can be rebuilt as tests). Not a test suite.

- Airflow, 10 Hz, 0.25 Hz sine of amplitude 1 with noise sd 0.01, 600 s (20 epochs, all N2): apneas at 100 to 115 s and 300 to 312 s (amplitude 0.05), a hypopnea at 200 to 218 s (amplitude 0.5). Effort: same breathing shifted in phase, absent (0.05) in the first apnea only. SpO2, 1 Hz, 96%, with a half-sine dip of 5 points over 25 s starting at 115, 218 and 312 s.
  - `detect_apneas(psg, staging = st)`: apnea 100 to 114 s (14 s), hypopnea 201 to 217 s (16 s), apnea 300 to 312 s (12 s); desaturation 4.99 points each; subtypes central then obstructive; summary 2 apneas, 1 hypopnea.
  - `hypopnea_rule = "aasm_acceptable"`: same counts (the dip is 5 points).
  - Hypopnea confirmed by an arousal with no SpO2 channel (arousal 218.5 to 222 s): 1 hypopnea. No SpO2 and no arousals: hypopneas are not scored, with a warning.
  - `compute_ahi()` and `summarise_ahi()`: 3 events in 600 s, 18 per hour; with a position channel (supine then left, 300 s each) the supine and left rows had 12 per hour, right and prone `NA`.
  - `compute_odi()`: 3 desaturations (starting 121, 224 and 318 s, 14 s each, nadir 91, drop 4.99), 18 per hour.
- Leg EMG, 100 Hz, noise sd 3 µV, one second of sd 30 at 60, 90, 120, 150, 180 and 210 s: `detect_plms()` found 6 movements (start 59.9 s, 1.2 s long), all in one series; a respiratory event at 88 to 90.2 s removed the movement at 89.9 s (5 left); an arousal at 119.8 to 123 s was linked to one PLM (index 6 per hour in 1/6 hour); a short burst in a second leg at 61 s merged with the first into one movement with leg `"both"`.
- ECG, 250 Hz, Gaussian beats (sd 10 ms) with RR = 1 + 0.05 sin(2π · 0.25 t) s: `compute_hrv_sleep()` found 600 beats, mean RR 999 ms, SDNN 35.7 ms (35.4 expected), RMSSD about 50 ms, all the power in HF (1218 ms² against 1250 expected); stage splits gave the same values per stage.
- Two mistakes found by the smoke run and fixed: the central apnea was typed obstructive (the edge windows of an event only partly overlap it, so I used the same 60% share, and 0.9 never held), and linear interpolation of the RR series understated HF power (about 835), so it now uses a cubic spline.
- Sandbox full suite after the changes: 27 files, 388 tests, 996 expectations, 0 failures (it was 390 before the two stub-pinning tests were removed). `pkgdown::check_pkgdown()`: no problems. Exports compared with roxygen's own output: identical.

## Not verified

- **Resolved 2026-12-08.** Lucas ran `devtools::check()` on his machine (`--as-cran`, vignettes rebuilt, examples and tests run): 0 errors, 0 warnings, 0 notes, Status OK; and `devtools::test()`: FAIL 0, WARN 0, SKIP 0, PASS 996, the same expectation count as the sandbox suite. The files were still not compared byte for byte, but the code and documentation consistency check and the identical count show the disk state matches the tested copy.
- The new test files were written to Lucas's disk from the sandbox copy. Four files (`R/detect_apneas.R`, `R/detect_plms.R`, `NEWS.md`, `test-compute_hrv_sleep.R`) were compared byte for byte afterwards and are identical; the other five test files and the helper were not, so Lucas's `devtools::test()` is the check (expect 32 files, 492 tests, 1374 expectations).
- Not run in WebAssembly. Run time on a full night was not measured; `.causal_quantile()` loops once per window (about 29,000 windows for 8 hours at a 1 s step) and the PLM amplitude has about 290,000 windows per leg, so check the time before using these in hypnos.
- Everything is unvalidated: no expert-scored recording was available. The roadmap's validation plan (event-level overlap F1, index-level ICC and Bland-Altman against scored data) has not been started, and `read_annotations()` has not been run on a real NSRR XML.

## Tests (written 2026-12-08)

Written in a later run, in the style of `test-detect_arousals.R`: synthetic recordings built in the tests (shared builders for breathing, SpO2, staging and the psg in `tests/testthat/helper-resp-fixtures.R`; the leg EMG, ECG and position builders are in the files that use them). Files: `test-detect_apneas.R`, `test-summarise_ahi.R`, `test-compute_odi.R`, `test-detect_plms.R`, `test-compute_hrv_sleep.R`.

**Results in the sandbox.** The five files: 104 tests, 378 expectations. Whole suite: 32 files, 492 tests, 1374 expectations, 0 failures (it was 27, 388 and 996). `R CMD check` in the sandbox: tests OK, code and documentation check OK. `pkgdown::check_pkgdown()`: no problems. About 120 mutations were run, each putting one rule back out and expecting a test to fail; every one is caught except two equivalent ones (below). Not yet run on Lucas's machine.

**What the tests found and changed.**
- `arousals = 5`, `events = 5` and `respiratory_events = 5` failed with R's "$ operator is invalid for atomic vectors". `detect_apneas()`, `summarise_ahi()` and `detect_plms()` now share an internal `.events_table()` that gives a clear message.
- `.running_median()` returned a stray `k` attribute from `stats::runmed()`; it now returns a plain numeric vector.
- Three redundant pieces of code were removed because the mutation run showed they never changed a result: a wake-event filter in `summarise_ahi()` (the group masks already exclude wake epochs) and duplicate "channel not in the map" checks in `compute_odi()` and `detect_plms()` (`.psg_signal()` gives the same message).
- Equivalent mutants left as they are: the `if (nrow(lm) >= min_series)` guard in `detect_plms()` (only an early exit) and the linear detrend in `.rr_band_power()` (the Hann taper already removes a linear ramp from the LF and HF bands, so the powers are identical with and without it).

**Behaviour the tests document but that was not changed.** An unplugged, flat airflow channel reads as an apnea. A total drop of 8 to 10 s is classed a hypopnea candidate, not an apnea, because 4 s windows leave too few windows at 90% (so it needs a desaturation or an arousal to be scored). Two apneas joined across a gap of about 6 s by a larger `merge_gap_s` become one event that is half apnea windows, so a hypopnea candidate. These follow from the amplitude-window design and are worth revisiting when validating.

The checklist below was the specification; it is kept as a record of what the tests pin.

(Original text) Lucas's `devtools::check()` and `devtools::test()` already passed on 2026-12-08, so start by writing tests in the style of `test-detect_arousals.R` (synthetic recordings built in the test file, a builder helper, each rule put back out one at a time with a harness in `/tmp` to confirm a test fails; do not save the harness). The set-ups above are the fixtures. Suggested files and the rules each must pin:

**`test-detect_apneas.R`**
- Apnea vs hypopnea: a 95% drop of 10 s or more is an apnea; a 50% drop is a hypopnea candidate; a drop under 10 s is nothing (also `min_duration_s`); `apnea_share` and `apnea_threshold` change the call.
- Hypopnea needs the rule: desaturation of at least 3 points or an arousal (recommended); at least 4 points and no arousals (acceptable); `desaturation_threshold` overrides; an arousal counts from the event start to `arousal_window_s` after its end, not earlier or later; the nadir window is the event plus `desaturation_lag_s`.
- No SpO2 and no arousals: no hypopnea and a warning. An apnea needs no desaturation.
- Dropout samples (outside `spo2_range`, or `NA`) are ignored for the desaturation.
- Subtype: effort absent throughout is central, present throughout obstructive, absent first and present later mixed, no effort channel `NA`.
- Staging: wake events dropped, `stage` filled, wrong length refused; `arousals` accepted as the list or its events table, anything else refused.
- Baseline: frequent events do not drag the baseline down (the 75th percentile); a flat, unplugged airflow reads as an apnea (document it with a test so it stays visible).
- Channel choice: AIRFLOW then RESP, never SPO2 or EFFORT (already tested for the default-channel helper).
- Input checks and event boundaries to within about `step_s`.

**`test-summarise_ahi.R`**
- All, NREM and REM rows and hours from the staging; wake and `NA` epochs in no group; events in wake dropped; position rows from the most frequent value per epoch; `position_codes` override; groups with no sleep time are `NA`; a position channel without `psg` is refused.

**`test-compute_odi.R`**
- A 4-point dip of 20 s counts at the 3-point threshold and not at 5; a dip under 10 s or over 180 s is not counted; two dips closer than `merge_gap_s` are one; dropouts are ignored; with `staging`, dips starting in wake are not counted; the ODI is the count over `tst_hours`; the `"events"` attribute has the documented columns; a channel not in the map is refused.

**`test-detect_plms.R`**
- A movement needs 8 µV above rest and ends after 0.5 s below 2 µV; shorter than 0.5 s and longer than 10 s are dropped; two legs less than 5 s apart merge into `"both"`, more than 5 s stay two; a series needs 4 movements with 5 to 90 s between onsets, and an interval outside that starts a new run; movements within 0.5 s of a respiratory event are dropped (and at 0.6 s are not); wake movements dropped; the PLM-arousal link (overlap or within 0.5 s); indices per hour of sleep, `NA` without `staging`; no leg channel refused.

**`test-compute_hrv_sleep.R`**
- The fixture above: mean RR, SDNN, RMSSD, pNN50 with known values; an RR outside the plausible range, and one more than `max_rr_change` from its local median, is rejected; stage splits; a stage with no stretch of `min_segment_s` gets `NA` LF and HF; HF versus LF power go to the right band for a 0.25 Hz and a 0.1 Hz modulation; no ECG channel refused; fewer than three beats refused; with no staging one row `ALL`.

Also add tests for the helpers worth pinning on their own (`.join_runs()`, `.causal_quantile()` including the first positions, `.apnea_subtype()`, `.rr_band_power()`).

## Known gaps and judgment calls to revisit when validating

- Apnea detection uses an amplitude envelope, not breath-by-breath amplitude; the AASM baseline (mean of stable breathing or the highest three breaths in the previous 2 minutes) is approximated by the 75th percentile.
- Central hypopneas, flow-limitation and snoring criteria, and RERAs are not implemented.
- An event's start and end are the centres of the first and last flagged windows (accurate to about 1 s); desaturation association uses a fixed 30 s lag.
- PLM amplitude is RMS over 0.2 s, not the AASM raw-EMG measure, and the resting level is a 60 s running median; the channel should be in µV and band-passed beforehand.
- HRV: `detect_qrs()` returns indices relative to its filtered signal (the filter delay is unresolved), which does not matter for intervals but could shift beats between epochs by about 0.1 s; frequency-domain values need stretches of one stage of at least 2 minutes, which a night with frequent stage changes may not have.
- The `compute_odi()` definition (seconds at least 3 points below the 90th percentile of the previous 2 minutes, 10 to 180 s) is the common clinical one, not AASM.
- Dependencies: base R plus the existing ones only (`stats`, `rlang`, `cli`, `tibble`, `gsignal` through `detect_qrs()`). Nothing new for WebAssembly.
- After `devtools::test()`, R prints four "closing unused connection" warnings for temporary `.edf` files. They come from the bad-file tests in `test-read_edf.R` and `test-read_annotations.R` (a text file and a truncated header): edfReader leaves its file connection open when `readEdfHeader()` fails. Cosmetic (the suite reports WARN 0), but a user who calls `read_edf()` or `read_annotations()` on a bad file may see it too. A cheap fix would be to check the file size and first bytes before calling edfReader.

## Commit state and what Lucas needs to do

- Not committed. The commit block for these files was given in the chat: one commit, `✨ feat: implement detect_apneas(), compute_odi(), detect_plms() and compute_hrv_sleep() (experimental)`, covering the 15 files listed above. `NEWS.md` also holds the arousals step and the earlier changes, so commit those first if they are still uncommitted.
- The tests (the five test files and `helper-resp-fixtures.R`) and the small code changes they led to (`R/detect_apneas.R`, `R/detect_plms.R`, and the `NEWS.md` text) are also uncommitted. Add them to the same commit, or commit them separately as `✅ test: add tests for detect_apneas, summarise_ahi, compute_odi, detect_plms and compute_hrv_sleep`.
- hypnos does not call any of these functions, so `pending-wiring.md` is unchanged.
- Version stays 0.2.0 by Lucas's choice; the NEWS heading is still "development version".

## Note on the roadmap file

`2026-11-30-morpheus-mrpheus-psg-metrics-roadmap.md` is not in the `/Users/lucasfranca/.../minions` clone, where this log was written; it exists in the `/Users/lucas/.../minions` clone. Reconcile the clones before committing so the logs stay together.
