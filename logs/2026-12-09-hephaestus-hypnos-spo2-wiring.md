# Work log: hypnos wired to mrpheus 0.3.0 for SpO2 (entry 1 of pending-wiring.md)

**Minion:** Hephaestus
**Date:** 2026-12-09
**Chat:** HEPHAESTUS - hypnos on mrpheus 0.3.0 (title proposed; Lucas applies it from the chat menu)
**Continues:** `2026-12-09-hephaestus-hypnos-handoff.md`, `pending-wiring.md` (entry 1), `2026-11-30-hephaestus-hypnos-queued-items.md`
**Repo touched:** `hypnos` (working tree, not committed when this was written), `minions` (this log and `pending-wiring.md`). Read only: `mrpheus`.
**Requested by Lucas:** orient and change nothing (step 1); once 0.3.0 is live, wire hypnos to `mrpheus::compute_spo2()` and `mrpheus::summarise_spo2()` exactly as entry 1 says (step 2); then stop and propose (step 3, in the chat, not in this log). Exact, literal edits; Lucas commits.

## Orientation (step 1)

- File tool in this chat reached the `lucas` machine only: `/Users/lucas/Developer/GitHub` and the Obsidian documents folder. The `lucasfranca` clones were not reachable.
- mrpheus clone: `R/compute_swa.R` and `R/detect_arousals.R` present, `DESCRIPTION` 0.3.0, `main` and `origin/main` both `5e096f7` ("bump version to 0.3.0"), local tag `v0.3.0` present.
- hypnos clone: HEAD and `origin/main` both `1a97409` (the fast-forward after `1f1b577`). Code as in the handoff; `version.js` 0.1.0 beta.
- Liveness: the r-universe page I could fetch was a stored copy listing 0.1.4, so it showed nothing. Lucas then said "It's live". Separately, the GitHub tag `v0.3.0` downloads (HTTP 200), its `DESCRIPTION` says 0.3.0, and the build installed from it exports `compute_spo2`, `summarise_spo2`, `compute_swa` and `detect_arousals`. I did not see the r-universe build or its WebAssembly binary.

## Changes (step 2)

Followed entry 1, steps 1 to 3, as written. Step 4 (does hypnos require the new mrpheus) is left to Lucas, see below.

- `analysis.R`:
  - `hypnos_spo2()`: `.hypnos_spo2_epochs(...)` and the list it was wrapped in are replaced by `sp <- mrpheus::compute_spo2(psg, label, range = c(lo, hi))` and `.hypnos$spo2 <- sp`. The guards before it (no channel, no samples, fewer than one sample per epoch, label not among the signals) and the message are unchanged; `compute_spo2()` stops with an error in those cases, so the guards must stay.
  - `hypnos_metrics()`: `.hypnos_spo2_summary(...)` is replaced by `mrpheus::summarise_spo2(.hypnos$spo2, in_win, epochs = idx, epoch_s = epoch_s)`, mapped to the same list as before (`channel` from `attr(, "spo2_channel")`, `mean`, `min`, `max`, `t90_min`, `invalid_min`), and `NULL` when no channel was stored. The JSON keys are unchanged, so `app.js` is unchanged.
  - Deleted: `.hypnos_spo2_epochs()`, `.hypnos_spo2_summary()` and the SpO2 comment block above them. `.hypnos_exact()` and its own comment stay.
- `tests/r/test-spo2.R`: the eight per-epoch tests and the five window-summary tests are removed (each has a twin in mrpheus's `test-compute_spo2.R`; the "no channel has no summary" case is covered by the existing JSON test of a file without an oximetry channel). The pipeline-stage and JSON tests stay. Changed so they still run: a skip unless the installed mrpheus has the two functions; `stored()` now builds an `mrpheus_psg` and calls `compute_spo2()`; `spo2_psg()` now returns an object of class `mrpheus_psg` with `epochs`, `type` and `bad`; one expectation reads `attr(st$spo2, "spo2_channel")` and `st$spo2$n_samples[1]` instead of the old `$channel` and `$spe`. Header comment updated.
- `tests/r/test-spo2-mrpheus.R`: to be deleted by `git rm` in the commit block. My file tool cannot delete files, so it is still in the working tree when this was written, and it fails against the new `analysis.R` (it calls the deleted internals) until Lucas removes it.
- `minions/logs/pending-wiring.md`: entry 1 moved to Done, "Last updated" set to 2026-12-09.

Differences listed in entry 1, checked:

- `psg$epochs` against `psg$edf$signals`: `hypnos_spo2()` runs before `hypnos_trim()`; a run through the stage, then `hypnos_trim()`, then `hypnos_metrics()` gave the summary and left `psg$epochs` empty afterwards.
- Samples per epoch: the entry said mrpheus does not round. mrpheus 0.3.0 does (`round(epoch_s * rate)` in `prepare_psg()`, per its NEWS), so the two agree. Tested at 1, 25 and 0.1 Hz (3 samples an epoch); a rate such as 1/7 Hz was not tested.
- JSON key names: mapped back as above.
- Stored sum against stored mean and count: equal to rounding error (compared at tolerance 1e-9).

## Verified, and where it ran

All in my sandbox (Ubuntu, R 4.3.3 from apt, node 22). Nothing ran on Lucas's machine or in a browser.

- mrpheus 0.3.0 installed from the GitHub tag `v0.3.0` tarball (`R CMD INSTALL`), with lightgbm 4 from CRAN. hypnos cloned from GitHub at `1a97409`; the local `analysis.R` and `test-spo2.R` were byte-identical to that clone before I edited them, and the edited local files were copied into the clone and compared.
- Baseline, clean clone, real mrpheus 0.3.0: R suite FAIL 0, SKIP 3 (the hypnoR tests; hypnoR is not installed), PASS 5052. This includes `test-spo2-mrpheus.R` (828 expectations), so the parity of hypnos's old code with the real mrpheus build passed before the wiring, for the first time against the real build and not the stub.
- After the wiring (parity test removed): R suite FAIL 0, ERR 0, WARN 0, SKIP 3, PASS 4176 = 5052 - 828 - 48. `test-spo2.R` has 35 expectations (was 83).
- Mutation checks on the wiring, each making `test-spo2.R` fail, the good file restored and compared: min and max swapped (2 failures), `epochs = idx` dropped (3), header range ignored (1), channel name from the wrong source (2), `invalid_min` set to 0 (3).
- End to end through real mrpheus `read_edf()`, `prepare_psg()`, `hypnos_segment()`, `hypnos_validity()` and `hypnos_spo2()`, old code (`git show HEAD:analysis.R`) against new, on synthetic EDFs of 1 h with random dropouts of every kind and random stages: 1 Hz, 25 Hz, 1 Hz with a header range of 60 to 97, and 0.1 Hz; three windows each (automatic, epochs 5 to 60, 20 to 119). The `spo2` JSON entry and the stage message were equal in all 12 comparisons. The JSON carried `mrpheus_version` 0.3.0.
- JS suite: `node --test tests/js/channels.test.mjs tests/js/edf.test.mjs`: 46 pass, 0 fail, 0 skipped (edfReader installed, so the two tests that read the reduced EDF in R ran). The JS code is unchanged by this work.

## Not verified

- The r-universe build and its WebAssembly binary: Lucas says it is live; I did not see it. The wired code has not run in webR.
- Any run in a browser, including the SpO2 cards, the window note, the CSV columns and the list of items under "Not seen in a browser" in `2026-11-30-hephaestus-hypnos-queued-items.md`. Unchanged and still open.
- Memory in the 32-bit WASM heap: `prepare_psg()` still copies every channel per epoch, and `compute_spo2()` rebuilds a matrix from `psg$epochs`. Not measured.
- A real oximetry recording. Only synthetic signals were used.
- The hypnoR comparison tests (3 skipped in my sandbox).
- The `lucasfranca` machine.
- What happens in the page when `hypnos_spo2()` throws (for example with an older mrpheus): I did not read how `app.js` handles an error in a pipeline step.

## Mistakes caught

- In step 1 I wrote that the sandbox could not build mrpheus (the handoff's earlier note about lightgbm and Rcpp). It could: R from apt, lightgbm and mrpheus 0.3.0 installed in a few minutes.
- A first version of `spo2_psg()` for the pipeline tests would have called `seq_len(Inf)` for the 0.01 Hz case (zero samples an epoch). Caught on reading before the first run; epochs are only built when there is at least one sample an epoch.

## Issues noticed, left untouched

- **CI does not install mrpheus** (`.github/workflows/test.yml`, R job; its comment says the R side "needs no mrpheus"). `test-spo2.R` now skips itself there, so on GitHub Actions the pipeline-stage and JSON tests of SpO2 do not run. A step installing mrpheus from r-universe would fix it; mrpheus is about 27 MB, and the job already installs hypnoR from r-universe the same way.
- `tests/r/helper-load.R` says "Nothing here needs mrpheus"; true of the helper, but no longer of every test file.
- **Step 4 of entry 1, left for Lucas:** hypnos now needs mrpheus 0.3.0 or later for SpO2. With an older build, `mrpheus::compute_spo2` fails with R's "not an exported object" error in the "Reading SpO2" step. The README's dependency table (`mrpheus | r-universe`) and "How it works" do not say so. I made no README change and added no version check.
- `pending-wiring.md`, "Related, not wiring": the `read_edf()` item still says "not yet committed or released"; it is in 0.3.0. The `autoPick()` drift item still stands (candidate 2 of the handoff).
- `hypnos_spo2()` still computes the samples per epoch itself for its guard, as `compute_spo2()` does inside.
- `psg$channel_map$bad` is not consulted by `compute_spo2()`: a flat oximetry channel is still summarised (every epoch valid, one value).

## Commit commands (Lucas runs these)

```bash
cd ~/Developer/GitHub/hypnos
git rm tests/r/test-spo2-mrpheus.R
git add analysis.R tests/r/test-spo2.R
git commit -m "♻️ refactor: call mrpheus compute_spo2() and summarise_spo2() for SpO2" \
  -m "- hypnos_spo2() and hypnos_metrics() use mrpheus 0.3.0; JSON keys unchanged
- delete the built-in copy and its parity test
- test-spo2.R keeps the pipeline stage and JSON tests, skipped without mrpheus 0.3.0"
git push

cd ~/Developer/GitHub/minions
git add logs/pending-wiring.md logs/2026-12-09-hephaestus-hypnos-spo2-wiring.md
git commit -m "📚 docs(logs): record the SpO2 wiring to mrpheus 0.3.0"
git push
```

## Next

- **Lucas:** run the R and JS suites on his machine (with mrpheus 0.3.0 installed, so `test-spo2.R` runs) and look at the browser items; decide step 4 (require mrpheus 0.3.0 or later, and where to say so); decide whether CI should install mrpheus.
- Step 3, proposals for the next task, are in the chat.
