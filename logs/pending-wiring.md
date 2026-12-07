# Pending wiring: functions written in one package that another package must call once released

A living record, not a dated work log. Hephaestus adds an entry when a function is written in a package that hypnos (or another package) will call, and updates its status when the release is out and the wiring is done. Dated work logs say what was done in a session; this file says what is still waiting.

**Last updated:** 2026-12-07 (Hephaestus)

## Open

### 1. mrpheus `compute_spo2()` and `summarise_spo2()`, for hypnos

| | |
|---|---|
| **Status** | Committed and pushed (`compute_spo2()` commit `6889f53`), not released. |
| **Written in** | `mrpheus`: `R/compute_spo2.R`, `man/compute_spo2.Rd`, `man/summarise_spo2.Rd`, `NAMESPACE` (two exports), `_pkgdown.yml` (new "Oximetry" section), `NEWS.md` (new "development version" section), `tests/testthat/test-compute_spo2.R`. |
| **Verified** | The new tests in isolation, in a sandbox (22 tests, 69 expectations, 0 failures; six deliberate breakages each failed some). Parity with hypnos's own code over random signals with every kind of dropout, at 1 Hz and 25 Hz, two ranges: `hypnos/tests/r/test-spo2-mrpheus.R`, 8 tests, 828 expectations, run against a stub package holding only these two functions, not the real mrpheus build. |
| **Not verified** | The pkgdown site build (`pkgdown::check_pkgdown()` finds no index problems). A real mrpheus build with `prepare_psg()` output on a real recording. The full suite and `R CMD check` pass on Lucas's machine for the Phase 0 commit, and in a sandbox for the later changes. |
| **Needed to release** | Lucas: version (not chosen yet; `DESCRIPTION` is still 0.2.0; the unreleased changes now include changes to existing channel typing, so 0.2.1 or 0.3.0 is his call), commit the pending changes, run the full suite and `R CMD check`, push, release. Then wait for the r-universe WASM rebuild (mrpheus is about 27 MB, so the first load grows only by these few KB). |
| **How to tell it is live** | `"compute_spo2" %in% getNamespaceExports("mrpheus")` on the installed r-universe build. In hypnos the metrics CSV carries `mrpheus_version`. |

**Wiring in hypnos, once live** (until then hypnos keeps its own copy, and `test-spo2-mrpheus.R` keeps the two equal whenever the installed mrpheus has the functions):

1. `analysis.R`, `hypnos_spo2()`: call `mrpheus::compute_spo2(.hypnos$psg, label, range = c(lo, hi))` for the per-epoch statistics and store the result in `.hypnos$spo2` (the `lo` and `hi` that hypnos already derives from the header's `physicalMin` and `physicalMax` are passed as `range`).
2. `analysis.R`, `hypnos_metrics()`: replace `.hypnos_spo2_summary(.hypnos$spo2, in_win, idx, epoch_s)` with `mrpheus::summarise_spo2(.hypnos$spo2, in_win, epochs = idx, epoch_s = epoch_s)`. The result names differ: `spo2_mean`, `spo2_min`, `spo2_max` become the JSON keys `mean`, `min`, `max`; `t90_min` and `invalid_min` are unchanged; `channel` comes from `attr(x, "spo2_channel")`. The JSON keys stay as they are, so `app.js` does not change.
3. Delete from `analysis.R`: `.hypnos_spo2_epochs()`, `.hypnos_spo2_summary()` and their comment block. Delete `tests/r/test-spo2-mrpheus.R`. In `tests/r/test-spo2.R` the tests of those two internals go (they move to mrpheus's test file, where their twins already are); the tests of the pipeline stage and of the JSON stay.
4. Decide whether hypnos then requires the new mrpheus (README dependencies; a clear message when it is older) or keeps the fallback. The page installs whatever r-universe has, so an older build is only possible if the rebuild lags.
5. Run both suites, and a run in a browser (see the Q4 section of `2026-11-30-hephaestus-hypnos-queued-items.md` for what has not been seen).

**Differences to check when wiring**

- mrpheus reads `psg$epochs`; hypnos's copy reads `psg$edf$signals`. `hypnos_spo2()` already runs before `hypnos_trim()`, which drops `psg$epochs`, so this holds; keep the order.
- Samples per epoch: mrpheus takes the length of an epoch vector from `prepare_psg()` (`epoch_s * sample_rate`, not rounded); hypnos rounds. Identical for whole numbers of samples per epoch (all the cases tested); different for a rate such as 1/7 Hz. Check on a real file.
- `range` with the lower end above the upper end is accepted by both, and makes every sample a dropout.
- mrpheus stores the per-epoch mean and the valid count; hypnos's copy stores the sum. Equal to rounding error.

### 2. hypnoR persistent-sleep latency (Q2), for hypnos

| | |
|---|---|
| **Status** | Not started. Waiting for Lucas: N (suggested 10 minutes) and whether an unscored (NA) epoch breaks the run. |
| **Written in** | `hypnoR` `compute_sleep_architecture()` and tests, version 0.1.3 (`DESCRIPTION` is 0.1.2). |
| **Wiring in hypnos** | `.hypnos_sleep_summary()` mirrors it, and `.hypnos_summary()` uses hypnoR's value when the installed version has it, as it does for `waso_until` (checked with `formals()`); the marker label carries the definition. |
| **Unlike entry 1** | The built-in `.hypnos_sleep_summary()` stays as the permanent fallback for an older hypnoR, so nothing is deleted; the equality test against hypnoR (`test-summary.R`) gains the new column. |

## Done

| Function | Package and version | Wired in hypnos | Notes |
|---|---|---|---|
| `compute_sleep_architecture()` with `waso_until` and unscored (NA) epochs | hypnoR 0.1.2 | `.hypnos_summary()` in `analysis.R`, with the built-in fallback kept | The comparison test is skipped when the installed hypnoR is older. |

## Related, not wiring

- **mrpheus `read_edf()`** asked edfReader for `physicalMinimum`, `physicalMaximum` and `prefiltering` (named `physicalMin`, `physicalMax` and `preFilter`), so `rec$channels` silently lacked `phys_min`, `phys_max` and `prefilter`, and `rec$duration_s` was `numeric(0)` (it used `hdr$nrOfRecords`; the field is `nRecords`). Fixed in mrpheus (not yet committed or released), with tests. hypnos reads edfReader's header directly and uses only `rec$channels$label` and `$sample_rate` from `read_edf()`, so it needs no change. `read_edf()` now also says so when a file is empty or its header cannot be read.
- **hypnos `channels.js`, `autoPick()`** says EOG and EMG use the same patterns as `mrpheus::prepare_psg()` (`/EOG|ROC|LOC/` and `/EMG|chin|Chin/`, first match in file order). mrpheus now also types `E1` and `E2` (as whole words) as EOG, and a leg EMG label that contains "EMG" (for example `EMG Leg`) as `LEG_EMG` ahead of `EMG`. hypnos's own picks are unchanged: for files that name their EOG `E1` and `E2` (CHAT and WSC montages) it finds no EOG by default (the user can choose one in Analysis settings), and an `EMG Leg` label listed before the chin channel can still be its default EMG. Staging in R uses the labels hypnos passes, so nothing breaks; the JS patterns and the comment above `autoPick()` are what has drifted. Not changed.
- **mrpheus `detect_apneas()` and `compute_odi()`** are stubs that already take an `spo2_channel`. When they are implemented they should use the same dropout rule (a zeroed dropout looks like a desaturation); `compute_spo2()` is the place to start from.
