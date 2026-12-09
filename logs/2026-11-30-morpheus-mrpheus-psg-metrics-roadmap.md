# mrpheus: missing PSG metrics and implementation plan

Date: 2026-11-30
Minion: Morpheus
Scope: mrpheus 0.2.0 plus the development version (SpO2 functions). hypnoR was read only to avoid duplicating its metrics.

## Basis and limits of this review

- Read: `R/` sources for `detect_apneas.R`, `compute_hrv_sleep.R`, `detect_artifacts.R`, `prepare_psg.R`, `compute_spo2.R`; `NAMESPACE`, `NEWS.md`, `README.md`, `_pkgdown.yml`, `DESCRIPTION`; hypnoR `architecture.R`, `cycles.R`, `transitions.R`.
- Not done: no tests were run. The spindle, slow oscillation and staging internals were not read beyond what `NEWS.md` states.
- Citations below are from memory and must be checked against the originals before they go into help pages.

## Current state

Implemented: YASA-parity staging, band power, spindles and slow oscillations; temporal band power and spectrogram; EOG correction; EEG artefact flagging; per-epoch SpO2 and its window summary (mean, min, max, time below 90); QRS detection, HR signal, respiration-locked HRV for physlog data.

Covered by hypnoR (do not duplicate): TST, TIB, SE, SOL, WASO, REM and N3 latency, stage percentages, cycles, transitions and fragmentation.

### Stubs listed as features

| Function | Behaviour now |
| --- | --- |
| `detect_apneas()` | Warns, returns an empty events table |
| `compute_odi()` | Warns, returns `NA` |
| `compute_hrv_sleep()` | Warns, returns a row of `NA` |
| `compute_ahi()` | Works, but divides all events by TST. No event types, no stage or position split |

The README, DESCRIPTION and pkgdown reference page present these as working. Until they are implemented they should be marked experimental.

### Channel typing problem

`prepare_psg()` types a channel as RESP if it matches `Thor|Abdo|Flow|SpO2|airflow`. `detect_apneas()` defaults to the first non-bad RESP channel, which can be SpO2 or an effort belt instead of airflow. There are no channel types for leg EMG, body position, snore or pulse.

## Missing metrics

| Domain | Missing | Notes |
| --- | --- | --- |
| Arousals | Detection, arousal index, respiratory, spontaneous and LM-associated arousals | Absent. Needed by hypopnea rule 1A. |
| Respiratory | Apnea and hypopnea scoring, AHI, ODI | Hypopnea rule versions (3% or arousal; 4%). Central, obstructive, mixed. REM, NREM and supine AHI. RDI, RERA. |
| Oximetry | Hypoxic burden, desaturation depth and duration | Depends on scored respiratory events. |
| Limb movements | LM and PLMS detection, PLMI, PLM-arousal index | Needs a tibialis channel type. |
| REM | RSWA metrics, REM density, phasic and tonic REM | Needs EOG-based rapid eye movement detection. |
| Spindles and SO | SO-spindle coupling, spindle density, fast and slow spindle split, K-complexes | Coupling stated as not implemented in `NEWS.md`. |
| Spectral | Per-stage SWA summaries, SWA decay across the night, aperiodic 1/f slope | Delta band power exists; this is mostly packaging. |
| Cardiac | HRV by stage (time and frequency domain), nocturnal HR dip, nonlinear HRV | `detect_qrs()` exists; wiring needed. |
| Cardiopulmonary | Cardiopulmonary coupling | Research grade. |
| Microstructure | CAP (A-phases, CAP rate) | Research grade. |
| QC | Artefact detection for EMG and ECG, stage-aware rejection | Current detector is EEG only with fixed thresholds. |
| Validation | Epoch-level agreement for staging (kappa, confusion matrix) | For hypnos QA. |
| Ingestion | EDF+ and NSRR XML scored-event import | Required to validate the items above. |

## Plan

### Phase 0: foundations

1. Extend channel typing in `prepare_psg()`: separate AIRFLOW, SPO2, EFFORT, LEG_EMG, POSITION, SNORE, PULSE; keep RESP as a fallback. Keep backwards compatibility for existing patterns.
2. Event annotation reader: NSRR XML and EDF+ annotations to a tibble of `onset_s`, `duration_s`, `type`, plus a hypnogram reader if hypnoR's does not take them.
3. Internal helper to rebuild a continuous signal from `psg$epochs` for one channel. If the spindle and SO code already does this, factor it out and reuse it.
4. Mark `detect_apneas()`, `compute_odi()`, `compute_hrv_sleep()` experimental in README, DESCRIPTION and pkgdown until Phase 1 lands.
5. Choose and stage validation data: NSRR datasets with scored arousals, respiratory events and PLMs. Check data-use terms before any fixture is committed. Fixtures in the repo stay synthetic.

Done when: channel map separates airflow from SpO2, annotations load into a tibble, stubs are labelled.

### Phase 1: clinical report set

1. **`detect_arousals()`** and arousal index. AASM: abrupt EEG frequency shift of 3 s or more after at least 10 s of stable sleep; in REM also an EMG increase. Output: events tibble and per-hour index by stage.
2. **`detect_apneas()`** (real). Airflow-based event detection with the hypopnea rule version as an argument (3% or arousal; 4%). Uses arousal events and SpO2. Event types where effort channels exist. Then **`compute_ahi()`** by stage and position, and **`compute_odi()`** from `compute_spo2()` output.
3. **`detect_plms()`** and PLMI, PLM-arousal index. Leg EMG, AASM criteria as arguments.
4. **`compute_hrv_sleep()`** (real): RR from `detect_qrs()`, time-domain and frequency-domain HRV by stage, using Task Force 1996 definitions, with RR plausibility limits already in the stub.

Done when: each function has an events table, a summary table, help page with the rule version cited, tests (below) and an entry in `NEWS.md`.

### Phase 2: research layer

1. SO-spindle coupling and spindle density with fast and slow split. Extend the existing detectors; do not change their parity-tested outputs.
2. SWA per stage and decay across the night (packaging of band power).
3. Rapid eye movement detection, REM density, then RSWA metrics.
4. Hypoxic burden, once respiratory events are validated.

### Phase 3: optional

K-complexes, aperiodic 1/f slope, cardiopulmonary coupling, CAP, nonlinear HRV, staging agreement metrics.

## Cross-cutting rules

- **Validation.** YASA has no arousal, apnea or PLM detectors, so the parity approach used so far does not apply to Phase 1. Validate against expert annotation, at event level (overlap F1) and at index level (ICC, Bland-Altman). State in each help page that the result is a validated approximation of the AASM rules, not a port, and report the measured agreement.
- **Rules as arguments.** Every scoring threshold (hypopnea rule, PLM interval limits, arousal minimum duration) is an argument with the AASM version stated.
- **Tests.** Hand-worked synthetic fixtures with known event counts; each rule put back one at a time to confirm a test fails, as for the SpO2 and parity work.
- **Dependencies.** hypnos runs mrpheus in the browser. Keep Phase 1 code dependency-light, no new compiled dependencies beyond Rcpp, and run the WASM check on each addition.
- **Epoch layout.** Events that span epoch boundaries (respiratory events, PLMs, arousals) must be detected on the continuous signal, not per epoch.
- **Scope with hypnoR.** Hypnogram-only metrics stay in hypnoR. mrpheus returns events and signal-derived indices; hypnos combines them.

## Open decisions

- Default hypopnea rule: AASM recommended (3% or arousal) or acceptable (4%).
- Which AASM scoring manual version the defaults follow; check the current one.
- Whether PLM scoring targets AASM or WASM criteria by default.
- Whether to depend on an NSRR subset for CI-skipped validation tests or keep validation in `data-raw/` scripts only.

## References to verify

AASM Manual for the Scoring of Sleep and Associated Events (current version); Azarbarzin et al. 2019 (hypoxic burden); Task Force of the ESC and NASPE 1996 (HRV standards); Frauscher et al. 2012 (SINBAR, RSWA); Terzano et al. 2001 (CAP); Thomas et al. 2005 (cardiopulmonary coupling); Vallat and Walker 2021 (YASA).
