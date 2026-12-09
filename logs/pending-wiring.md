# Pending wiring: functions written in one package that another package must call once released

A living record, not a dated work log. Hephaestus adds an entry when a function is written in a package that hypnos (or another package) will call, and updates its status when the release is out and the wiring is done. Dated work logs say what was done in a session; this file says what is still waiting.

**Last updated:** 2026-12-09 (Hephaestus)

## Open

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
| `compute_spo2()` and `summarise_spo2()` | mrpheus 0.3.0 | `hypnos_spo2()` and `hypnos_metrics()` in `analysis.R` (2026-12-09, not yet committed when written); no fallback: hypnos's own copy and `tests/r/test-spo2-mrpheus.R` are deleted | JSON keys unchanged, so `app.js` is unchanged. Old and new code gave equal results on synthetic EDFs through the real mrpheus 0.3.0 (sandbox). The WebAssembly build and a browser run are not seen. `test-spo2.R` now skips unless the installed mrpheus has the functions. Work log: `2026-12-09-hephaestus-hypnos-spo2-wiring.md`. |

## Related, not wiring

- **mrpheus `read_edf()`** asked edfReader for `physicalMinimum`, `physicalMaximum` and `prefiltering` (named `physicalMin`, `physicalMax` and `preFilter`), so `rec$channels` silently lacked `phys_min`, `phys_max` and `prefilter`, and `rec$duration_s` was `numeric(0)` (it used `hdr$nrOfRecords`; the field is `nRecords`). Fixed in mrpheus (not yet committed or released), with tests. hypnos reads edfReader's header directly and uses only `rec$channels$label` and `$sample_rate` from `read_edf()`, so it needs no change. `read_edf()` now also says so when a file is empty or its header cannot be read.
- **hypnos `channels.js`, `autoPick()`** says EOG and EMG use the same patterns as `mrpheus::prepare_psg()` (`/EOG|ROC|LOC/` and `/EMG|chin|Chin/`, first match in file order). mrpheus now also types `E1` and `E2` (as whole words) as EOG, and a leg EMG label that contains "EMG" (for example `EMG Leg`) as `LEG_EMG` ahead of `EMG`. hypnos's own picks are unchanged: for files that name their EOG `E1` and `E2` (CHAT and WSC montages) it finds no EOG by default (the user can choose one in Analysis settings), and an `EMG Leg` label listed before the chin channel can still be its default EMG. Staging in R uses the labels hypnos passes, so nothing breaks; the JS patterns and the comment above `autoPick()` are what has drifted. Not changed.
- **mrpheus `detect_apneas()` and `compute_odi()`** are stubs that already take an `spo2_channel`. When they are implemented they should use the same dropout rule (a zeroed dropout looks like a desaturation); `compute_spo2()` is the place to start from.
