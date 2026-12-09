# Handoff for Hephaestus: improving hypnos on mrpheus 0.3.0

**From:** Hephaestus (the mrpheus work of 2026-11-30 to 2026-12-09)
**Date:** 2026-12-09
**For:** a new Hephaestus chat on hypnos. Proposed chat title: `HEPHAESTUS - hypnos on mrpheus 0.3.0` (Lucas applies it from the chat menu).
**Requested by Lucas:** "Do a handoff for hephaestus so I can work on improving hypnos." Lucas has not yet said what to improve first; the list below is what the situation offers, not a plan he approved. Ask him to choose.
**Reads first, in this order:** this file; `pending-wiring.md`; `2026-11-30-hephaestus-hypnos-queued-items.md`; then the mrpheus logs named under "mrpheus" below only when a task needs them.

## Standing rules (from Lucas)

- **Exact, literal edits.** Do what was asked, patch rather than rebuild, flag adjacent problems instead of fixing them, no unsolicited additions. Ask before anything beyond the request.
- **Lucas does all commits, pushes, tags and releases.** Give him commit blocks (emoji conventional style, e.g. `✨ feat: ...`, `📚 docs: ...`, `🧪 test: ...`, `🔖 chore: ...`). Never claim something is committed or released unless you have seen it.
- **One named local recording must not be included or mentioned in anything that goes into a repository** (tests, logs, docs, commit messages). The Minions project preferences name it; read them before writing a log or a test.
- **Chat naming:** `[MINION NAME] - chat title`.
- **Say what was and was not verified.** Earlier logs separate "Verified", "Not verified" and "Mistakes caught"; keep that. Do not report a test or check as passing unless it ran, and say where (sandbox or Lucas's machine).
- **Check what is on disk before relying on a log.** Logs go stale; two clones can differ (below).

## Two machines

Lucas works on two machines. The laptop user is `lucas` (`/Users/lucas/...`); the other is `lucasfranca` (`/Users/lucasfranca/...`). Their clones of `mrpheus`, `hypnos` and `minions` can be at different commits. The file tool in a chat reaches only the folders allowed for that session: check `list_allowed_directories` first, then check the clone has the code you expect (for mrpheus, `R/compute_swa.R` and `R/detect_arousals.R` exist in a current clone). In the mrpheus Phase 1 and 2 work the file tool at first reached an older clone; Lucas pushed and pulled to fix it.

The file tool writes text only. A binary file (an EDF, an RDS) has to go to Lucas as a zip from the sandbox. The sandbox has had R 4.3.3 with libraries in `/home/claude/lib`; check what is there now, and whether `lightgbm` and the Rcpp code build (they did not in earlier sandboxes, so the full mrpheus suite and `R CMD check` were run by Lucas).

## State of mrpheus (what hypnos can now call)

**mrpheus 0.3.0, a development release.** In Lucas's laptop clone `DESCRIPTION` and `CITATION.cff` say 0.3.0, `NEWS.md` has a `## mrpheus 0.3.0  (2026-12)` heading with a development-release paragraph, and the README opens with a "Development software" note. **I had not seen it committed, tagged or released when this was written.** Lucas was about to run `devtools::check()`, commit, push, tag `v0.3.0` and create the GitHub release; r-universe follows the repository and then rebuilds the WebAssembly binary. Before wiring anything, confirm it is live:

- on r-universe, the version listed is 0.3.0; in an R session on the installed build, `"compute_spo2" %in% getNamespaceExports("mrpheus")`;
- in hypnos, the metrics CSV carries `mrpheus_version`.

**What changed since 0.2.0** (details in the mrpheus logs `2026-11-30-hephaestus-mrpheus-phase0.md`, `2026-12-07-hephaestus-mrpheus-phase1-handoff.md`, `2026-12-08-hephaestus-mrpheus-phase2-handoff.md`, `2026-12-09-hephaestus-mrpheus-use-case-articles.md`):

- New channel types in `prepare_psg()`: `AIRFLOW`, `SPO2`, `EFFORT`, `LEG_EMG`, `POSITION`, `SNORE`, `PULSE`; `E1`/`E2` as EOG; `read_annotations()` (NSRR XML and EDF+); `read_edf()` header fixes (physical range and prefilter columns, `duration_s`).
- `compute_spo2()` and `summarise_spo2()` (entry 1 of `pending-wiring.md`).
- Phase 1, all **experimental, not validated**: `detect_arousals()`, `detect_apneas()` (AASM recommended or acceptable hypopnea rule), `summarise_ahi()`, `compute_odi()`, `detect_plms()`, `compute_hrv_sleep()`.
- Phase 2, all **experimental, not validated**: `compute_swa()`, `compute_spindle_density()`, `compute_so_spindle_coupling()`, `detect_rems()`, `compute_rswa()`, `compute_hypoxic_burden()`.
- A fix to `correct_eog_ica()` (mixing matrix orientation). Not used by hypnos.
- Six executed website articles with real data, and two small public excerpts in `mrpheus/vignettes/articles/data/` (CAP Sleep Database `plm5`, 40 min; UCDDB `ucddb002`, 90 min of respiratory channels), both Open Data Commons Attribution License.

**Test state:** the mrpheus suite is 38 files, 570 tests, 1667 expectations, 0 failures, in the sandbox and on Lucas's machine (his run reported PASS 1667). Four "closing unused connection" warnings after the tests are cosmetic (edfReader leaves a connection open when a bad file fails to read; the fix, a size and first-bytes check before calling edfReader, is not made).

**Not verified, and it matters for hypnos:**

- **WebAssembly.** Lucas has said mrpheus passes on WASM (0.2.0). None of the Phase 1 and 2 functions has been run in webR, and no function has been timed on a full night. Run time in WASM is the main unknown for any new metric.
- Full-night cost estimates (arithmetic, not measured): `compute_rswa()` makes about 580,000 0.1 s windows for 8 h; `detect_apneas()` loops once per window; `detect_plms()` is similar. `prepare_psg()` copies every channel into a list per epoch, so a fast channel (EMG, ECG, legs at 128 to 512 Hz) is a large copy in a 32-bit WASM heap.
- None of the Phase 1 and 2 functions has been validated against expert scoring. That statement is on the website and in the README; hypnos must not present their output as validated.

## What hypnos is, in brief (read its README and `analysis.R` for more)

A static page that reads an EDF in the browser, reduces it to the EEG, EOG, EMG and SpO2 channels in JavaScript (`channels.js`, `edf.js`, `app.js`), runs mrpheus (`read_edf()`, `prepare_psg()`, staging features, `compute_spectrogram()`) and hypnoR (`compute_sleep_architecture()`) in webR, and shows staging, hypnogram, spectrogram, markers and a CSV. The LightGBM models are evaluated in plain R in `analysis.R` because the WASM `lightgbm` cannot load. Version 0.1.0 beta (`version.js`). The laptop clone's reflog ends with the SpO2 commits (`cb478fa` SpO2 summaries, README retitle and ABS coverage table, `1f1b577` the mrpheus parity test) and a later fast-forward pull that I could not read. I have no copy of hypnos in the sandbox, so I have not run its tests; its own log records R and JS suites that passed on Lucas's machine at the time (`PASS 4343, SKIP 1` for R).

## Candidate tasks (Lucas chooses; none is approved)

1. **Wire hypnos to mrpheus's SpO2 functions** (`pending-wiring.md` entry 1). Ready once 0.3.0 is live. The exact steps, the differences to check (samples per epoch rounding, `psg$epochs` against `psg$edf$signals`, name changes in the JSON keys) and which tests go are in that entry. Then update the entry's status and move it to Done. Decide whether hypnos then requires the new mrpheus or keeps its own copy as a fallback.
2. **Bring `channels.js` `autoPick()` in line with mrpheus.** Drift already recorded in `pending-wiring.md`: mrpheus types `E1`/`E2` as EOG and a leg EMG label containing "EMG" (e.g. `EMG Leg`) as `LEG_EMG` before `EMG`; hypnos still finds no EOG by default for CHAT and WSC montages and can still pick a leg EMG as the chin EMG. New evidence from the two public recordings, which the mrpheus defaults and hypnos both miss: UCDDB `Lefteye` and `RightEye` (EOG), `ribcage` (effort); CAP `DX1-DX2`, `SX1-SX2` and `TIB Sx` (leg EMG), `TORACE` and `ADDOME` (effort), `Flusso` (airflow). Decide whether to change the JS patterns, the mrpheus defaults, both, or neither.
3. **Add metrics from the new functions.** Each needs channels that hypnos does not extract today, and each is experimental. What each needs, from the channel types `prepare_psg()` recognises:

   | mrpheus function | Needs from the EDF | Notes |
   |---|---|---|
   | `detect_arousals()` | EEG, and chin EMG for REM | arousal index; needs the staging |
   | `compute_odi()`, `compute_spo2()` | SpO2 | SpO2 is already extracted |
   | `detect_apneas()`, `summarise_ahi()` | airflow, effort, SpO2, ideally arousals | position coding differs between datasets |
   | `detect_plms()` | leg EMG (two legs), ideally at 128 Hz or more | high sampling rate, large |
   | `compute_hrv_sleep()` | ECG | high sampling rate, large |
   | `detect_rems()` | EOG (one or two) | modest size |
   | `compute_rswa()` | chin EMG at 100 Hz or more | about 580,000 windows for 8 h |
   | `compute_swa()` | EEG | cheap; uses the epochs already held |

   Before any of this: time each function on a full night in webR, and measure memory with the extra channel; do not decide from the desk estimates above. `compute_swa()`, `compute_spindle_density()` and `detect_rems()` are the cheapest candidates. Put "experimental" next to any such number in the page and the CSV.
4. **Open items from `2026-11-30-hephaestus-hypnos-queued-items.md`.** Q1 (Lights Off and Lights On from EDF+ annotations) is blocked on a real EDF+ file with those labels; `mrpheus::read_annotations()` now exists and could be the reader, but the two public excerpts are plain EDF with no annotation channel, so they do not unblock it. Q2 (hypnoR persistent-sleep latency, hypnoR 0.1.3) waits for Lucas: N (10 minutes suggested) and whether an unscored epoch breaks the run. Q3 (README and website wording) waits for item-by-item approval. The browser checks listed under "Not seen in a browser" in that log are still undone as far as I know.
5. **Keep the README honest.** Its Features and How it works sections predate the SpO2 cards and any new metric; its limitations section should state the same development and validation status as mrpheus. Version stamp and badges are in `version.js` and the README.
6. **Use the real excerpts as test input.** `mrpheus/vignettes/articles/data/cap-plm5-excerpt.edf` has EEG C4-A1, an EOG, chin EMG, ECG, two leg EMGs and effort; `ucddb002-excerpt.edf` has an 8 Hz SpO2 and airflow with scored events. They are the first real EDFs to put through the browser path, and the CAP excerpt is only 40 minutes. They carry an attribution requirement (Open Data Commons Attribution License): if copied into the hypnos repo, copy `data/README.md` with them.

## Known limits of mrpheus that touch hypnos

- `prepare_psg()` needs an EEG channel to count epochs; a recording with none cannot be prepared. hypnos always has an EEG channel, so no effect today.
- `bandpass_filter()` fails with "computationally singular" for very low or narrow bands (a 0.01 Hz high-pass, 0.3 to 1 Hz at 128 Hz). `preprocess_psg()` is not run in hypnos, so no effect today.
- Detection is only as good as the channel typing: a wrong guess (a leg EMG taken as chin EMG, a flat position channel flagged `bad`) changes results without an error.
- Two oximetry patterns exist in hypnos `channels.js` (`NOT_EEG` and `SPO2`); they differ only by `pleth`.
- Other issues noticed and left untouched are listed in the "Issues noticed" sections of the logs above.

## First steps for the new chat

1. Read the three files named at the top; read the Minions project preferences.
2. `list_allowed_directories`; check which clone of `hypnos`, `mrpheus` and `minions` you can reach and that `mrpheus` has `R/compute_swa.R`.
3. Check whether mrpheus 0.3.0 is released (Lucas can say; or the r-universe page).
4. Ask Lucas which task to start with. Do not start item 3 without timing in webR.
5. Write a dated work log in `minions/logs/` as the last step of the session (`YYYY-MM-DD-hephaestus-hypnos-<topic>.md`) with Verified, Not verified, Mistakes caught and commit commands, and update `pending-wiring.md` when an entry changes status.

## Suggested opening message for the new chat

> You are Hephaestus. Read `minions/logs/2026-12-09-hephaestus-hypnos-handoff.md`, then `pending-wiring.md` and `2026-11-30-hephaestus-hypnos-queued-items.md`, and the Minions project preferences. mrpheus 0.3.0 is out (or about to be). I want to work on improving hypnos. Start by checking which clones you can reach and whether 0.3.0 is live, then tell me what you found and which of the candidate tasks you would start with. Do not change anything yet.
