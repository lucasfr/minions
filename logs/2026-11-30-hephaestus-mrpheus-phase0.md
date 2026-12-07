# Work log: mrpheus Phase 0 of the PSG metrics roadmap (channel types, event annotation reader, signal helper, experimental labels)

**Minion:** Hephaestus
**Date:** 2026-11-30 (one chat, continued once after running out of tool calls)
**Chat:** HEPHAESTUS - mrpheus Phase 0 (title proposed; Lucas applies it from the chat menu)
**Continues:** `2026-11-30-morpheus-mrpheus-psg-metrics-roadmap.md` (Phase 0 and "Cross-cutting rules"), `pending-wiring.md` (entry 1 and "Related, not wiring")
**Repo touched:** `mrpheus` (working tree, not committed). Read only: `hypnos` (`analysis.R`, `channels.js`, `app.js`), `minions`.
**Requested by Lucas:** items 1 to 4 of Phase 0 only, smallest acceptable result, patch not rebuild, no new dependencies, parity code paths and fixtures not touched beyond item 3, flag and do not fix anything else. Not to commit, bump the version or release.

## Status

**Latest (2026-12-07).** Lucas ran the full test suite on his machine after the last change (the `E1`/`E2` EOG rule) and reported that all tests passed; he did not say whether `devtools::check()` was run after the later changes. His `git status` then showed `main` ahead of `origin/main` by 3 commits and four files modified and not staged (`NEWS.md`, `R/prepare_psg.R`, `man/prepare_psg.Rd`, `tests/testthat/test-prepare_psg-types.R`): the `E1`/`E2` change. A commit and push block was given. The version is still 0.2.0 and Lucas does not want it bumped yet. Phase 1 has not been started. The sections below are in date order and the figures in them are as of their date.

All four items are done and checked in a sandbox, not on Lucas's machine. In the sandbox (R 4.3.3, Ubuntu 24.04; gsignal, edfReader 1.2.1 and lightgbm from CRAN) the full testthat suite gives:

| Tree | Files | Tests | Expectations | Failed | Errors | Skipped | Warnings |
|---|---|---|---|---|---|---|---|
| Baseline (GitHub HEAD `6889f53`, untouched) | 22 | 318 | 807 | 0 | 0 | 0 | 0 |
| With Phase 0 (final) | 24 | 348 | 900 | 0 | 0 | 0 | 0 |

`R CMD check --no-manual --ignore-vignettes` on the built tarball: tests OK, Status 1 WARNING, 1 NOTE, both environmental: the WARNING is the sandbox having no `en_US.UTF-8` locale ("checking R files for syntax errors"), the NOTE is installed size 27.3 Mb (the bundled models, 25 Mb). The code against documentation, imports and namespace checks pass. Vignettes were not built or checked (skipped).

The sandbox copy is GitHub HEAD plus my edits. All 15 changed files on Lucas's disk were compared byte for byte with the copy that was tested: identical. The sandbox suite was run on that copy, not on Lucas's disk. Lucas should run the suite and `R CMD check` on his machine.

Nothing is committed. Version still 0.2.0.

## Lucas's decisions (asked during the task, all "yes")

1. `SPO2` is tested before `EEG`, which changes the type of any oximetry label from EEG to SPO2.
2. The four older types keep their place ahead of the other new ones, so `"EMG Leg"` stays EMG.
3. With the default patterns `RESP` is never assigned (see below).

## Read before editing: what differed from the brief

- **`SpO2` was typed EEG, not RESP.** `eeg_pattern` contains `O2`, which "SpO2", "SaO2" and "SPO2" contain, and EEG is tested first. The roadmap and the brief say RESP. hypnos already works around it (`.hypnos_exact()` in `analysis.R`, `NOT_EEG` in `channels.js`).
- **`RESP` is unreachable with default patterns.** Every label in the default `resp_pattern` ("Thor|Abdo|Flow|SpO2|airflow") is claimed first by a new type. Widening the default would change old outputs, so it was left alone.
- **Item 3 is a move.** `compute_spindles()` and `compute_slow_oscillations()` had identical lines rebuilding the signal. `correct_eog.R` has `.rebuild_epochs()`, which goes the other way (signals to epochs) and is not the helper.
- `stage_epochs()` takes the first non-bad `EMG`-typed channel as chin EMG, so a leg EMG labelled with "EMG" can already be picked as chin EMG (not changed; see below).
- `compute_spo2()` reads only `channel_map$label`, never `type`, so it needs no change.
- NSRR XML has two layouts: `EventType`/`EventConcept`/`Start`/`Duration` inside `<ScoredEvents>`, and Profusion-style `Name`/`Start`/`Duration`; some events ("Recording Start Time") have `ClockTime` and no `Start`. Confirmed from public third-party reader code (sleepecg, an NSRR tooling gist) and an NSRR forum post (Start is seconds from recording start), **not** from NSRR's schema and not against real files. No participant data was fetched.
- edfReader returns EDF+ annotations as `$annotations` (`record`, `onset`, `duration`, `annotation`, `end`) with `duration` NA when absent; the time-keeping annotation of each record is not included; it keeps leading and trailing spaces in the text; the header flag is `isPlus`.

## Changes

### Item 1: channel typing (`R/prepare_psg.R`, `R/detect_apneas.R`)

- `prepare_psg()`: seven new pattern arguments (`airflow_pattern`, `spo2_pattern`, `effort_pattern`, `leg_emg_pattern`, `position_pattern`, `snore_pattern`, `pulse_pattern`), placed after `flat_threshold` so positional calls keep their meaning. Order of rules: SPO2, EEG, EOG, EMG, ECG, AIRFLOW, EFFORT, LEG_EMG, POSITION, SNORE, PULSE, RESP, OTHER. Matching is case sensitive, as before. `@details` documents the order and the two consequences above.
- Defaults: airflow `Flow|flow|FLOW|Nasal|Therm|Cannula`; spo2 `SpO2|SPO2|SaO2|SAO2`; effort `Thor|THOR|Abdo|ABDO|Chest|Effort|Belt`; leg EMG `Leg|LEG|Tib|PLM`; position `Pos|POS`; snore `Snor|SNOR`; pulse `Pulse|PULSE|Pleth|PLETH`. These label lists are my choices from common PSG naming, not checked against a dataset; Lucas should look at them.
- `detect_apneas()`: default airflow channel is the first non-bad AIRFLOW, else the first non-bad RESP, never SPO2 or EFFORT (internal `.default_airflow_channel()`); error text now "No AIRFLOW or RESP channel available". Still a stub.
- `compute_spo2()`: unchanged (confirmed by a test).

**How "existing outputs unchanged" was checked.** The rule is: for labels that match none of the new patterns the type is what the old function gave, and a recording whose channels all fall under the old types gives the same `channel_map` and result structure. Tests compare against a copy of the old `case_when` (with default and with changed `eeg_pattern`/`resp_pattern`), check the whole result for an EEG/EOG/EMG/ECG recording, and check a positional call with `flat_threshold` as the 8th argument. The one intended exception is a label matching `spo2_pattern`.

### Item 2: `read_annotations()` (`R/read_annotations.R`, `man/read_annotations.Rd`, `NAMESPACE`, `_pkgdown.yml`)

- `read_annotations(path, format = c("auto", "nsrr_xml", "edf_plus"))` returns a tibble `onset_s`, `duration_s`, `type`, in file order, text as the file gives it. `auto` follows the extension (`.xml`, `.edf`, case-insensitive); anything else needs `format`.
- NSRR XML is read with base R (no XML package; `DESCRIPTION` Imports are unchanged): `type` is `EventConcept`, else `Name`; events without a numeric `Start` are skipped with a note; a missing `Duration` is NA; predefined entities, numeric references, CDATA and comments are handled; `SleepStages` (Profusion) is not read. Sleep stage events are rows like any other; no hypnogram is built.
- EDF+ goes through `edfReader::readEdfSignals(signals = "Annotations")`; a file that is not EDF+ is refused.
- Added to the "Ingestion" section of `_pkgdown.yml` (needed for the reference index). Not added to the README feature list.

### Item 3: signal helper (`R/prepare_psg.R`, `R/compute_spindles.R`, `R/compute_slow_oscillations.R`)

- `.psg_signal(psg, channel)` joins a channel's epochs in order and stops with the same message as before ("Channel ... is not present, with N samples, in every epoch"). It sits at the end of `prepare_psg.R`.
- In the two detectors only the three lines that rebuilt the signal and checked its length were replaced by one call. Nothing else in the parity paths and no fixture was touched.
- Output equal before and after: `identical()` for spindles (3 events), slow oscillations (6 events) and spindles with `stages = 2L`, on a synthetic recording. Parity tests unchanged and passing.

### Item 4: experimental labels (wording only)

- `README.md`: the respiratory and cardiac feature lines say `detect_apneas()`, `compute_odi()` and `compute_hrv_sleep()` are experimental and what they do now.
- `DESCRIPTION`: the Description field says HRV by sleep stage, apnoea detection and the oxygen desaturation index are experimental.
- `_pkgdown.yml`: the "Respiratory" and "Cardiac" section descriptions say the same.
- No behaviour change; a test keeps the three stubs as stubs.

### Docs and NEWS

- `NEWS.md`: new section at the top of the development version, in the existing style.
- Rd: `prepare_psg.Rd`, `detect_apneas.Rd`, `read_annotations.Rd` were generated with roxygen2 8.1.1 in a scratch copy (the repo records 8.0.0 and I did not have it) and only those three were taken. The same run also reformatted `NAMESPACE` and `DESCRIPTION` and rewrote `mrpheus-package.Rd`; none of that was taken. `NAMESPACE` has the one new `export(read_annotations)` line by hand.

## Tests

New: `tests/testthat/test-prepare_psg-types.R` (16 tests) and `tests/testthat/test-read_annotations.R` (14 tests, with a synthetic EDF+ writer and synthetic NSRR XML in both layouts). All fixtures are synthetic; no participant data.

**Each rule put back out one at a time** (harness in `/tmp`, not saved). Every mutation below fails at least one test (number of failed expectations in brackets, errors counted where the mutant broke the call):

- Typing: remove AIRFLOW (3), SPO2 (4), EFFORT (2), LEG_EMG (3), POSITION (2), SNORE (2), PULSE (2), RESP (4); SPO2 tested after EEG (2); LEG_EMG tested before EMG (1); each of the seven pattern arguments ignored (2 to 4); new arguments placed before `flat_threshold` (2); EEG rule dropped (13 errors, uninformative).
- Airflow default: RESP before AIRFLOW (1); no RESP fallback (2 + 1 error); SPO2 and EFFORT allowed (2); bad flag ignored (2); old error message (1 error).
- Helper: length check removed (2 + 1 error); epochs joined in reverse (3).
- Reader: type from Name only (4); no Name fallback (1); Name beats EventConcept (1); events without a start kept (7); no skipped note (1); each entity group, numeric and hex references, CDATA, comments (1 to 2 each); `&amp;` decoded first (1); missing duration becomes 0 (1); values not trimmed (1); sorted by onset (1); auto not recognising `.xml`, `.edf`, or upper-case `.XML` (errors, 1 to 6); unknown extension guessed (1); EDF+ check removed (1); EDF+ text not trimmed (1); EDF+ durations dropped (1); missing file or bad path not checked (1 error each).
- Survivors, and what was done: values not trimmed, EDF+ text not trimmed and the positional-call mutation first survived; tests were added or strengthened and they now fail. Two mutants are equivalent and were not chased: an empty-file guard (the code returns the same without it, so the guard was removed) and edfReader's `recordStarts` option (record starts go to a separate element).

## hypnos wiring

Not affected, so `pending-wiring.md` was not changed.

- hypnos picks channels in JS from header labels and passes exact-match `eeg_pattern`, `eog_pattern`, `emg_pattern` to `prepare_psg()`, so the SpO2 label is not typed EEG there. With the new rules its type in `psg$channel_map` becomes `SPO2` instead of `RESP`. That map goes into the metrics JSON as `recording.channels`; `app.js` does not read it, and the metrics CSV carries no channel types.
- `compute_spo2()`, `summarise_spo2()` and `read_edf()` are not touched. hypnos's own header reading (`physicalMin`, `physicalMax`) is unchanged, so the `read_edf()` mismatch below still needs no change there.
- No new dependency; `read_annotations()` uses base R and edfReader, which mrpheus already imports, so the WASM build needs nothing new. Not run in WASM.
- Once released, `.hypnos_exact()` is no longer needed to keep SpO2 out of EEG, but removing it is optional and not part of this work.
- Entry 1 of `pending-wiring.md` still lists "the full mrpheus test suite and `R CMD check` with the new files" as not verified. This sandbox run included the `compute_spo2` tests and passed, but it is not Lucas's machine, so the entry was left as it is.

## Noticed, not fixed

- `read_edf()` asks for `physicalMinimum`, `physicalMaximum`, `prefiltering`; edfReader names them `physicalMin`, `physicalMax`, `preFilter` (already in `pending-wiring.md`).
- A channel missing from `channel_map` gives "argument is of length zero" in `compute_spindles()` and `compute_slow_oscillations()` (it did before; the move keeps it).
- `prepare_psg()` cuts epochs of `epoch_s * sr` samples without rounding, while the detectors round; they differ for a rate such as 1/7 Hz.
- A leg EMG label containing "EMG" (for example "EMG Leg") stays `EMG` with default arguments, so `stage_epochs()` can take it as chin EMG when it is listed first.
- The roxygen help pages of `detect_apneas()`, `compute_odi()` and `compute_hrv_sleep()`, the README introduction ("apnoea detection, respiratory metrics") and the pkgdown home text do not say experimental; item 4 named three files only.
- `compute_ahi()` still divides all events by TST (noted in the roadmap).
- The README project tree does not list `compute_spo2.R` or `read_annotations.R`.
- Installed size 27.3 Mb (models), as before.

## Not done or not verified

- Suite and `R CMD check` confirmed passing on Lucas's machine for the committed state (before the follow-up below); not run in WASM; vignettes not built; pkgdown not built.
- NSRR XML layouts are from third-party code and a forum post, not NSRR's schema or a real file; the EDF+ reader was only tried on files from the test writer. A real NSRR XML and a real EDF+ annotation file should be tried once, outside the repo.
- Default label patterns for the seven new types were not checked against any dataset when first written; see the follow-up below.
- I installed `r-cran-xml2` in the sandbox by mistake in the first install line; the package does not use it (`DESCRIPTION` Imports are unchanged and `R CMD check` finds no undeclared imports).

## Follow-up (2026-12-07): real-file check, pattern review, documentation

**Confirmed by Lucas.** The suite and `R CMD check` pass on his machine for the Phase 0 commit (`✨ feat: add PSG channel types and read_annotations() (roadmap phase 0)`, pushed).

**`read_annotations()` on a real EDF+ file.** Public Sleep-EDF Expanded hypnogram `ST7022JM-Hypnogram.edf` (PhysioNet, open access), kept outside the repo. 148 rows; first onset 0; onsets chain with the previous duration; durations are multiples of 30 s; types `Sleep stage W`, `1`, `2`, `3`, `4`, `R` (counts 22, 30, 52, 29, 5, 10, summing to 148); 7.87 h scored. No code change. The first attempt failed because the download was a 0-byte file; `read_annotations()` then gave the cryptic error "missing value where TRUE/FALSE needed" (from edfReader's header read), see below. The NSRR XML half is still tested on synthetic files only; no open sample was found (NSRR needs approved access).

**Pattern review.** Checked the defaults against the channel labels of a local full-night recording (not in any repo) and against NSRR's public SHHS documentation (montage and equipment pages) and the PhysioNet SHHS pages. Typing was as intended for flow, belts, leg, position and snore channels. Misses found and fixed (Lucas approved all three):

- `airflow_pattern` adds `New ?Air|NEW ?AIR|New A/F`: in SHHS-1 channel 17 is the ProTech thermistor and sites spelled it "NEW AIR", "NEWAIR", "New Air" or "new A/F"; these were typed `OTHER`.
- `pulse_pattern` adds `H\\.R`: the SHHS heart rate channel `H.R.` was typed `OTHER`.
- `effort_pattern` adds `RIP`: signals derived from the respiratory belts (for example a belt sum) were typed `OTHER`; a label with both `RIP` and `Flow` is still `AIRFLOW`.

These only change labels that were `OTHER` before. Not changed: the SHHS `SOUND` channel (the documentation does not say it is a snore signal); `Fp1`, `Fp2`, `P3`, `P4`, `Cz` and the reference channels `A1`, `A2` are not matched by `eeg_pattern` and stay `OTHER` (old behaviour; widening it would change old outputs and the default channel lists of the EEG functions); `Resp oro-nasal` (Sleep-EDF) stays `OTHER`, since no default pattern matches it. SpO2 and pulse labels from a real recording were not available locally, so those two patterns are checked against SHHS documentation only.

**Documentation.** `?prepare_psg` (`man/prepare_psg.Rd` regenerated with roxygen2 8.1.1 in a scratch copy, only this page taken) gains a guidance paragraph: check `psg$channel_map`, override patterns, the SHHS spellings covered, `OX STAT` stays `OTHER`, patterns match anywhere in the label so anchor them when needed. `vignettes/getting-started.Rmd` lists the types and shows the airflow and SpO2 patterns; `vignettes/sleep-staging.Rmd` printed `Resp oro-nasal` as `RESP`, which neither the old nor the new defaults produce, so the printed table now says `OTHER` (only that cell was changed; the rest of the printed table was not rerun); `README.md` mentions the typing and `read_annotations()` and lists `read_annotations.R`; `NEWS.md` updated.

**Tests and checks.** Three tests added to `test-prepare_psg-types.R` (SHHS spellings, the literal dot in the heart rate pattern, belt-derived signals). Each new alternative removed from its default makes a test fail, and so does an unescaped dot. The first mutation run mutated the roxygen comment instead of the default argument (the same string appears twice) and wrongly showed survivors; the harness was fixed and rerun. Sandbox suite on the final tree: 24 files, 351 tests, 900 + 4 = 904 expectations, 0 failures; `R CMD check --no-manual --ignore-vignettes`: tests OK, Rd usage, cross-references and contents OK, Status 1 WARNING (sandbox locale) and 1 NOTE (installed size), as before. The seven changed files on Lucas's disk were compared byte for byte with the tested copy: identical. Not committed.

**Files changed after the Phase 0 commit:** `R/prepare_psg.R`, `man/prepare_psg.Rd`, `tests/testthat/test-prepare_psg-types.R`, `vignettes/getting-started.Rmd`, `vignettes/sleep-staging.Rmd`, `README.md`, `NEWS.md`.

**Noticed, not fixed.** `read_annotations()` gives an unhelpful error on an empty or non-EDF file instead of saying so.

## Second follow-up (2026-12-07): fixes to the noticed-not-fixed list

Lucas asked for the items noted above and in the first follow-up to be fixed before any version bump. All are in his working tree, **not committed**.

**First batch.**

- `read_edf()` header names and duration: asked for `physicalMinimum`, `physicalMaximum`, `prefiltering`, which edfReader names `physicalMin`, `physicalMax`, `preFilter`, so `$channels` lacked `phys_min`, `phys_max`, `prefilter` (the tibble drops NULL columns without an error). Also `duration_s` was `numeric(0)` (it used `hdr$nrOfRecords`; the field is `nRecords`); now `nRecords * recordDuration`. The `$channels` documentation also named digital min and max, which were never there; corrected. hypnos uses only `label` and `sample_rate` from `read_edf()`.
- `read_annotations()` errors: empty file (both formats), a `.xml` with no markup, an EDF header edfReader cannot read. A text or HTML file named `.edf` already got edfReader's "not an EDF or BDF file".
- `eeg_pattern` now also matches `Fp1`, `Fp2`, `Fz`, `Cz`, `P3`, `P4`, `F7`, `F8`, `T3` to `T8`, `P7`, `P8` (were `OTHER`); `A1`, `A2`, `M1`, `M2` stay `OTHER`. This changes old outputs for recordings with those labels (default EEG channel lists, `preprocess_psg()` band-pass, the first EEG channel `stage_epochs()` uses). hypnos passes exact patterns and is unaffected.
- `airflow_pattern` also matches `nasal` and `NASAL`: Sleep-EDF's `Resp oro-nasal` is `AIRFLOW` (was `OTHER`).
- `LEG_EMG` is tested before `EMG`: `EMG Leg` is `LEG_EMG`, so `stage_epochs()` no longer picks a leg channel as chin EMG. This reverses the earlier decision to keep `EMG` first; Lucas was told and the change is in the working tree. hypnos stages by label, so only the type of such a channel changes.
- Help pages of `detect_apneas()`, `compute_odi()` and `compute_hrv_sleep()`, the README introduction and the pkgdown home text say experimental.

**Second batch.**

- Pattern review against public documentation of more datasets (montage tables on sleepdata.org for SHHS, MESA, CHAT and WSC; not real files). It found real misses, not only unchecked patterns: WSC's harmonised lower-case labels (`spo2`, `thorax`, `position`, `snore`, `flow`, `nas_pres`, `lleg_r`, `sum`), MESA's `HR` and `DHR`, CHAT's `SUM`. Added: lower-case `spo2|sao2`, `thor`, `leg`, `pos`, `snor`; `nas_pres`; `SUM|sum`; `HR` and `DHR` as whole words (`THR` and `CHRONO` stay `OTHER`). A lower-case `abdo` was added and removed again, because no public label uses it. `OxStatus`, `OX STAT`, `Light` stay `OTHER`.
- `SOUND`: NSRR says the SHHS sound channel was optional and mostly not used (it picked up the bed partner); CFS lists a `Sound` channel at 256 Hz. `Sound|SOUND` is now in `snore_pattern` (typed `SNORE`, documented as a microphone channel). This is a judgement: it is the closest existing type.
- `prepare_psg()` epoch length: epochs were cut with `epoch_s * rate` samples unrounded, which keeps `floor(...)` of them, so a rate with a rounding error (for example 9.999999999999998 Hz) lost a sample per epoch (299 for 300) and a rate giving 4.6 samples per epoch gave 4 where the detectors expect 5. Now `round(epoch_s * rate)` for the epoch count and every channel. Unchanged when epochs hold a whole number of samples.
- A channel that is not in the channel map: `.psg_signal()`, `compute_spindles()` and `compute_slow_oscillations()` say so (it was "argument is of length zero" or "missing value where TRUE/FALSE needed"). In `compute_slow_oscillations()` this is a two-line input check before the filter band check; the detection code is untouched.
- `compute_ahi()` counts only `apnea` and `hypopnea` events (every row if there is no `type` column). The stub returns no events, so no result changes today.
- `read_edf()` has the same clear errors as `read_annotations()` (empty file, unreadable header), through one internal `.read_edf_header()`.

**Tests and checks (sandbox).** New: `test-read_edf.R`, `test-compute_ahi.R`, `helper-edfplus.R` (the EDF+ writer, moved out of `test-read_annotations.R`), plus additions to `test-prepare_psg-types.R` and `test-read_annotations.R`. Each new rule put back out one at a time fails a test (one harness mistake, mutating the roxygen comment instead of the default argument, was found and fixed on the way; the unevidenced `abdo` mutation survived and was removed). Suite: 26 files, 374 tests, 952 expectations, 0 failures, 0 skipped. `R CMD check --no-manual --ignore-vignettes`: tests OK, Rd usage, cross-references and contents OK, Status 1 WARNING (sandbox locale) and 1 NOTE (installed size). `R CMD build` with vignettes: "creating vignettes ... OK". `pkgdown::check_pkgdown()`: no problems. The 11 files changed in the last batch were compared byte for byte with the tested copy on Lucas's disk: identical.

**Not verified.** Nothing run in WebAssembly; the pkgdown site itself was not built; the README, `_pkgdown.yml`, `sleep-staging.Rmd`, `test-read_annotations.R`, `helper-edfplus.R`, `compute_hrv_sleep.R` and the three small Rd pages changed in the first batch were not compared byte for byte (Lucas's own suite run covers them: all tests passed on his machine); SpO2 and pulse patterns are checked against montage tables, not real files.

**Decisions delegated to Hephaestus** (Lucas: "I am happy to go with your judgment").

- `E1` and `E2` are now matched by `eog_pattern` as whole words (`E1`, `E1:M2`, `E2-M1` yes; `AE1`, `E10`, `E12`, `SE2` no; `EEG E1` stays `EEG` because EEG is tested first). They are the AASM EOG names and the CHAT and WSC montages use them. Only labels that were `OTHER` change; for such recordings `stage_epochs()` now uses the EEG and EOG model by default and `preprocess_psg()` band-passes the channels as EOG, which changes their staging. hypnos passes exact patterns and is unaffected. Tests and NEWS added; each part of the rule (the alternative, the start anchor, the end anchor, E2) put back out fails a test. Suite then: 26 files, 375 tests, 955 expectations, 0 failures (sandbox).
- `Sound` and `SOUND` stay typed `SNORE`.

**Noticed, not fixed.** hypnos `channels.js` `autoPick()` says its EOG and EMG patterns are the same as mrpheus's; they are now behind (no `E1`/`E2`, and an `EMG Leg` label can still be its default EMG). Recorded in `pending-wiring.md`; hypnos was not changed. The version suggestion in `pending-wiring.md` was 0.2.1 and is now open.

## Phase 1, step 1 (2026-12-07): `detect_arousals()`

Lucas asked for Phase 1 to be implemented. Phase 1 is four functions (`detect_arousals()`, a real `detect_apneas()` with AHI and ODI, `detect_plms()`, a real `compute_hrv_sleep()`), each needing its own design, tests and documentation, so they are being done one at a time in the roadmap's order, each finished and checked before the next. **This step is arousals only; the other three are not started.** Not committed.

**Decisions made by Hephaestus** (Lucas had not answered the roadmap's open decisions; he has said before that he is happy to go with this minion's judgment, and each can be changed):

- Default hypopnea rule, for the apnea step: AASM recommended (30% drop with at least 3% desaturation or an arousal), with 4% as an option.
- Manual version: Version 3 (AASM, February 2023). The rules implemented were checked against secondary sources quoting version 2.1 (the manual itself is paywalled); the AASM site confirms version 3 is current. The v3 summary of updates adds a recommended rule on arousals just before a transition to wake, which is not implemented.
- PLM criteria, for a later step: AASM, not WASM.
- Validation data stays out of the repo, in `data-raw/` scripts only (no NSRR subset in CI).

**Rule checked against public sources** (AASM and papers quoting it): an abrupt shift of EEG frequency including alpha, theta and/or frequencies above 16 Hz but not spindles, lasting at least 3 s, with at least 10 s of stable sleep before it; in REM, a concurrent increase of submental EMG lasting at least 1 s; arousal index is arousals per hour of sleep. The 15 s upper limit is the 1992 ASDA definition, kept as an argument.

**Design.** `R/detect_arousals.R`, base R plus the existing dependencies (`stats::mvfft`, `runmed`; no new package). Overlapping 1 s windows (hop 0.5 s) on the continuous EEG from `.psg_signal()`; power in 8-11 Hz and 16-30 Hz (spindle range 11-16 Hz left out) against its running median over 60 s; flagged windows become runs, joined over gaps up to 1 s, runs under 3 s dropped before any joining, events under 10 s apart joined, then dropped if they start in wake or unscored epochs, lack 10 s of sleep before them, or exceed 15 s; REM events need the submental EMG to rise (RMS at least twice its running median for at least 1 s, measured with half-second windows). Output: an events table, a summary with the arousal index, and the index by stage. Every threshold is an argument. The help page, the README and NEWS say it is **experimental and not validated**, and the function says so once per session.

**A design mistake found by the tests.** Event ends were first taken as window starts plus one window, which stretched a 5 s burst to 4 s of measured duration on one side and inflated a short burst on the other; flagged windows switch on at about half overlap, so the neutral choice is the centres of the first and last flagged window. The EMG increase was first measured with 1 s windows, which stretched a 0.5 s burst past the 1 s minimum; it now uses windows half as long as `emg_min_s`.

**Tests and checks (sandbox).** `test-detect_arousals.R`: 15 tests, 52 expectations, synthetic recordings (1.5 Hz delta background, 10 Hz bursts that are arousals, 13 Hz bursts that are spindles and must not count, EMG bursts for the REM rule, a missing sample). Each of 20 rules put back out one at a time fails a test; two survived at first (a timing tolerance that hid a half-second shift, and the wake-onset check, which is only observable when an event starts exactly at a wake epoch) and are now covered. Full suite: 27 files, 390 tests, 1007 expectations, 0 failures. `R CMD check --no-manual --ignore-vignettes`: tests OK, Rd usage and code/documentation checks OK, Status 1 WARNING (sandbox locale) and 1 NOTE (installed size). `pkgdown::check_pkgdown()`: no problems. The seven new or changed files (`R/detect_arousals.R`, `man/detect_arousals.Rd`, `tests/testthat/test-detect_arousals.R`, `NAMESPACE`, `_pkgdown.yml`, `README.md`, `NEWS.md`) were compared byte for byte with the tested copy on Lucas's disk: identical.

**Not verified, and the main limit.** No expert-scored recording was available, so the defaults are untested and agreement with human scoring is unknown; the roadmap's validation plan (event-level overlap F1, index-level ICC and Bland-Altman against NSRR-scored data) has not been started. The detector was only run on synthetic signals, not on a real night. Not run in WebAssembly. Not implemented: the v3 rule on arousals before a transition to wake, and artefact, K-complex and delta-wave exclusions. hypnos does not call it, so `pending-wiring.md` is unchanged.

**Next in the roadmap:** the real `detect_apneas()` (uses these arousals and `compute_spo2()`; then `compute_ahi()` by stage and position and `compute_odi()`), then `detect_plms()`, then `compute_hrv_sleep()`.

## For Lucas

1. Commit and push. The `E1`/`E2` change (the four files above) is uncommitted and `main` is 3 commits ahead of `origin/main`; the hypnos comment (`analysis.R`) and the two minions files (`logs/pending-wiring.md` and this log) are separate commits in their own repos.
2. Optional: try `read_annotations()` on one real NSRR XML when you have access to one; update the EOG and EMG defaults in hypnos `channels.js` (see `pending-wiring.md`).
3. Version and release stay with you.
4. Phase 1 is not started. The four open decisions in the roadmap (default hypopnea rule, AASM manual version, PLM criteria, where validation data lives) come first.

The roadmap log (`2026-11-30-morpheus-mrpheus-psg-metrics-roadmap.md`) is not in the `/Users/lucasfranca/.../minions` clone, where this log and `pending-wiring.md` were edited; it was written in the `/Users/lucas/.../minions` clone. Reconcile the two clones before committing, so the logs do not diverge.
