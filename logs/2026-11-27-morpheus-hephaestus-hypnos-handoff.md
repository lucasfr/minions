# Handoff for Hephaestus: hypnos changes from the Morpheus review

**Written:** 2026-11-27. **From:** Morpheus (chat: MORPHEUS - hypnos review against ABS 2024 PSG reporting consensus).
**Reasoning and evidence:** `2026-11-27-morpheus-hypnos-abs-review.md`. This file is the work order.
**Repo:** `hypnos`. Work items 1 to 5 touch only `hypnos`. Of the queued items below, only Q2 (persistent-sleep latency) also touches `hypnoR`. Nothing here touches `mrpheus`.

## Ground rules

- Smallest acceptable result for each item is stated. Do not add to it.
- Patch the existing files; do not rebuild.
- Before editing, copy each file back from Lucas's machine and compare. Read `index.html`, `edf.js` and `tests/r/test-window.R` first; Morpheus did not read them.
- If an existing test expects the old behaviour, report it and ask. Do not change an expectation silently.
- Anything that changes summary values must agree between `hypnoR` and the built-in fallback `.hypnos_sleep_summary()`.
- Report each result with the test output, failures included. You have no browser: say which changes are unseen.
- Deletions and git commands are commands for Lucas.

## Work items

### 1. Window, recording time and clock times (finding 1)

Smallest acceptable result:

- Show total recording time (`recording.duration_h`, already in the result JSON) next to the window in the window note.
- Read the EDF header start time in `readHeaderInfo()` (`channels.js`; startdate and starttime sit in the fixed header after the recording id) and give the window start and end as clock times in the window note and the metrics CSV.
- No change to how the window is chosen.

Needs Lucas first (see Decisions): renaming "Time in bed" (decision 1). Do not start it until he answers. Reading Lights Off and Lights On from EDF+ annotations is queued separately as Q1.

### 2. Trim trailing no-signal epochs (finding 2)

In `.hypnos_auto_window()`, after `win_end` is set, move it back to the last epoch with a signal, so a trailing flat stretch of any length is outside the window. Internal flat runs shorter than `gap_epochs` stay inside as unscored, as now.

- Add a test in `tests/r/test-window.R`: 90 trailing flat epochs, window ends at the last epoch with a signal. Keep the existing tests passing.
- Update the wording that describes the rule: README ("How it works", step 3), the `settings.js` info text ("to the first hour without one"), and the comment above `.hypnos_epoch_state()`.

### 3. Show absence (finding 4)

In `render()` (`app.js`), show "Not observed" for `rem_lat_min` and `sws_lat_min` when the value is null, instead of dropping the card. First check whether any other metric depends on the skip (the code comment says "coarse-only metrics"); leave those as they are. The CSV keeps its blank cells unless Lucas decides otherwise.

### 4. State automatic staging; widen the export (finding 5)

- Check `index.html` for what the page already says. If it does not say that stages are assigned automatically, add one line near the markers, for example: "Stages were assigned automatically by the YASA classifier (via mrpheus), not by manual scoring." Wording is Lucas's to confirm.
- Add to the metrics CSV, after the existing columns: `staging`, `model_key`, `eog_channel`, `emg_channel`, `epoch_s`, `recording_h`, `mrpheus_version`, `hypnor_version`, `summary_engine`, `webr_version`, minutes in W, N1, N2, N3 and REM, and `no_signal_min`.
- Model key and package versions are not in the result JSON yet: return them from `hypnos_metrics()` (`.hypnos_model_key()` and `utils::packageVersion()`). The EOG and EMG channels are in `usedChannels` in `app.js`. The webR version is pinned in `WEBR_URL`; read it from there instead of querying it.

### 5. NA handling in the epoch state (finding 6)

In `.hypnos_epoch_state()`: use `na.rm = TRUE` in `median` and `colMeans`; classify an epoch whose samples are all NA as "flat"; treat an NA rail share as "ok". First check whether `edfReader` can return NA physical values or the signal can be shorter than `spe * n`, and say which you found. If neither is reachable, still make the change but report that it is defensive. Add a test with NA samples.

## Queued for Hephaestus (not started)

Added 2026-11-27 at Lucas's request. None of these is part of work items 1 to 5 or of the definition of done below. Each needs its own go-ahead from Lucas, and the gating decision is named under each. Suggested order: Q3 any time (docs only), Q1 after item 1, Q4 as a design note first, Q2 after the hypnoR release it depends on.

### Q1. Lights Off and Lights On from EDF+ annotations

The larger change. `edf.js` builds a reduced plain EDF from the chosen signals and drops the annotations channel, so Lights Off and Lights On are unavailable now.

- Read the EDF+ annotations channel, find the Lights Off and Lights On events, and use them as the default window start and end when both are present and lie inside the recording. The signal-based automatic window stays the fallback. The note above the markers says which source set the window.
- Event label strings vary by vendor. Do not guess them: ask Lucas for a file with annotations, list the labels it contains, and match on those before designing the pattern.
- Discontinuous EDF+D files stay unsupported, as now.
- Build it after item 1, so the clock-time columns already exist.
- Gate: decision 2.

### Q2. Persistent-sleep latency (hypnoR first)

Add it beside sleep onset latency, not instead of it.

- The definition is Lucas's to fix, for example the first epoch of N consecutive minutes of sleep. Whatever he chooses goes into the marker label.
- The change starts in `hypnoR` (`compute_sleep_architecture()`, with its tests), then hypnos reads it when the installed hypnoR has it. `.hypnos_sleep_summary()` mirrors it, as was done for `waso_until` in hypnoR 0.1.2, so the page works before and after the update.
- hypnoR 0.1.2 is in release. This belongs in a later version unless Lucas says otherwise.
- Gate: decision 5.

### Q3. README title and coverage table

Docs only. "Standard polysomnography metrics" overstates what hypnos returns, which is the sleep-architecture subset.

- Lucas states the new title. A suggestion is "Sleep architecture metrics".
- Add the coverage table from the review log (`2026-11-27-morpheus-hypnos-abs-review.md`), updated for whichever work items have landed by then.
- List, but do not change, other places that use the old phrase: `index.html`, and in the `website` repo `projects/projects.yml` and `projects/hypnos/index.qmd`. Change only what Lucas approves.
- Gate: decision 6.

### Q4. SpO2 summaries (ABS items 7.64 to 7.67)

Mean, minimum and maximum SpO2, and time below 90%. Feasible without event scoring, but dropout handling comes first.

- First deliverable is a short design note, not code. It lists the dropout rules and the edge cases, and Lucas approves it before anything is written.
- Open definitions for the note: what counts as a dropout (zeros, values below a physiological floor, flat runs, out-of-range digital values); whether dropout epochs are excluded or reported as unscored time; whether time below 90% is taken over staged sleep time or over the whole window. The paper lists the item without a definition.
- Channel choice: `channels.js` already has the `NOT_EEG` pattern that recognises SpO2 labels. Reuse it to pick the channel. Whether the settings pop-up gets an SpO2 selector is a separate call for Lucas.
- `extractChannels()` currently loads only EEG, EOG and EMG. SpO2 would be an additional slice. Report the added size, which should be small at SpO2 sampling rates.
- Test with synthetic dropouts before any real file.
- Gate: decision 7.

## Not in this handoff

- Heart rate (needs R-peak detection; a larger job).
- Validation against manual scoring (Prometheus plans it).

## Decisions for Lucas before Hephaestus continues

1. Rename "Time in bed" to something like "Analysis window", or keep the label and add the recording time beside it?
2. Parse Lights Off and Lights On from EDF+ annotations when present, so the window can start at lights off by default? (Go-ahead for Q1.)
3. Should the CSV write "NA" or leave blank for metrics that were not observed?
4. Confirm the wording of the automatic-staging line.
5. Persistent-sleep latency: which definition (for example, first epoch of N consecutive minutes of sleep, and what N)? Which hypnoR version should carry it? (Go-ahead for Q2.)
6. New README title, if "Standard polysomnography metrics" goes. (Go-ahead for Q3.)
7. SpO2: go-ahead for the design note only, or for the full change after the note is approved? (Q4.)

## Definition of done

Items 1 (as limited above), 2, 3, 4 and 5 are patched, the R tests pass with the new ones included, the JS tests still pass, and the changed files are listed with the commands run and their output. Anything not seen in a browser is named as such. The queued items Q1 to Q4 are not part of this definition of done.
