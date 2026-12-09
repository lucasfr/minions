# R package survey: map, dependency check and findings

**Written:** 2026-11-20 (updated the same day). **Chat:** Minions project, Ariadne.
**Status:** the `R/` code scan (Imports and Suggests against `::` calls) covers all 17 packages. `tests/`, `vignettes/`, `R CMD check`, CI and live git state are not covered. Items marked UNCHECKED have not been verified.
**Describes:** the repos in `/Users/lucas/Developer/GitHub` at the commits in section 2, read 2026-11-20.
**Input:** `2026-11-20-mnemosyne-r-packages-handover.md`, treated as unverified. Corrections to it are in sections 5 and 6.

## 1. Method and limits

Tools: Filesystem read, list and copy only. No git, no R, no network to the repos. No package repo was edited.

Source tags used below:

- [DESC] DESCRIPTION, read for all 17.
- [NS] NAMESPACE, read for all 17.
- [SRC] `R/` files copied to a sandbox and searched for `pkg::` and `pkg:::` in non-comment lines, for all 17 packages. Generated `RcppExports.R` files were skipped. `tests/` and `vignettes/` were not scanned. A hit inside a string (for example a cli message) is not a call and is labelled as such.
- [ROOT] repo root directory listings, names only.
- [GIT] `.git/HEAD`, `.git/config` and `.git/refs/...` read as plain files. Shows branch, remotes and commit ids. Does not show uncommitted changes, tags, or anything beyond the last fetch.
- [SLIDES] `rsm_talk/index.qmd`.

Not opened: contents of zeitR `input1.txt` and `python_nights.csv`. For zeitR I read DESCRIPTION, NAMESPACE, `.gitignore`, `.Rbuildignore`, the git index (as a list of path names), file metadata (size), a root directory listing and the `R/` source files.

## 2. Commits described [GIT]

All 17 are on `main` except Rtractor, which is on `feat/sda-hurst-exponent`. Every local head equals its cached `origin` ref, as of the last fetch only.

| Repo | Commit |
| --- | --- |
| axR | 0307fe0 |
| zeitR | 06c5b58 |
| slumbR | 60f585e |
| tallieR | e45bda4 |
| hypnoR | 6c0a554 |
| mrpheus | 241b992 |
| syncR | 1d9b0c7 |
| Rtractor | 3669098 (branch `feat/sda-hurst-exponent`; `main` is fff5a27) |
| dynR | 253bc4b |
| R-itable | dcc164d |
| luxR | 5857b1a |
| sugaR | b38fae2 |
| clerkR | c3e002c |
| boldR | e55fc85 |
| circadia | 56dfb68 |
| ptestR | 044723b |
| stateR | e150f80 |

Remotes: `https://github.com/circadia-bio/<repo>.git` for 15 repos; `https://github.com/CoDe-Neuro/<repo>.git` for ptestR and stateR.
Other tracked branches: zeitR (`feat/vallim_tweaks`, `feat/axR-interface`, `feat/LIDS`, `fix/vallim-parity`), mrpheus (`physlogs`, `feat/tidbits`, `feat/export-hypnogram`), dynR (`feat/pipeline-plots-multisubject`), clerkR (`feat/misho`). Whether they are merged: UNCHECKED.
Uncommitted changes, tags, unpushed commits after the last fetch: UNCHECKED.

## 3. Scope

[DESC] Exactly 17 top-level directories contain a `DESCRIPTION`: R-itable, Rtractor, axR, boldR, circadia, clerkR, dynR, hypnoR, luxR, mrpheus, ptestR, slumbR, stateR, sugaR, syncR, tallieR, zeitR. The handover's claim that no nested `DESCRIPTION` exists was not re-run: UNCHECKED.

Open questions for Lucas: whether `libomapi` (vendored by axR in `src/omapi`) or other folders without a `DESCRIPTION` count as packages; whether ptestR and stateR (CoDe-Neuro) belong in this survey.

## 4. Map

### 4.1 Packages [DESC] [ROOT] [GIT]

Versions, licences and organisations in the handover table all match. All are MIT except Rtractor (GPL >= 2, deliberate per `inst/COPYRIGHTS` in the handover; not re-read).

| Package | Version | What it is | State |
| --- | --- | --- | --- |
| axR | 0.1.3 | Axivity AX3/AX6 device and `.cwa` access, ActTrust import. Vendors OMAPI in `src/`. | `Lifecycle: experimental`. NEWS has an unreleased section (logo fixes). `attic/` folder at root. |
| zeitR | 0.1.8 | Actigraphy pipeline, sleep and rhythm metrics. | NEWS current (2026-08). Four other tracked branches. See finding 1. |
| slumbR | 0.1.0 | Sleep Diaries app companion. | No NEWS.md. |
| tallieR | 0.2.0 | ScoreMe app companion, questionnaire scoring. | No NEWS.md. `netlify.toml` present. |
| hypnoR | 0.1.1 | Hypnogram handling and sleep architecture metrics. | NEWS has an unreleased section (logo fixes). |
| mrpheus | 0.2.0 | Raw PSG, EEG and physiological signals, YASA-based staging. | NEWS current (2026-11). Three other tracked branches. No Lucas ORCID in DESCRIPTION (present in CITATION.cff). |
| syncR | 0.1.0 | Integrator: `sync()` joins three data frames on an id column. | No NEWS.md. DESCRIPTION URL is GitHub only. |
| Rtractor | 0.1.1 | Complexity and nonlinear time series measures, wraps C/C++/Fortran. | On a feature branch. NEWS has an unreleased section (logo fixes). |
| dynR | 0.1.5 | Dynamic connectivity (port of Python dynfc). | `Lifecycle: experimental`. `ROADMAP.md`. NEWS current. |
| R-itable (package `Ritable`) | 0.2.1 | Pedigree heritability estimation. | Only repo with DOIs in CITATION.cff. `Ritable.Rcheck/` and `Ritable_0.2.1.tar.gz` at root. `netlify.toml`. |
| luxR | 0.0.0.9000 | Light exposure metrics. | Scaffold: "Not yet implemented" appears 10 times across 5 source files [SRC]. No CITATION.cff or `.zenodo.json`. |
| sugaR | 0.0.0.9000 | Continuous glucose monitoring metrics. | Scaffold: "Not yet implemented" appears 12 times across 7 source files [SRC]. No CITATION.cff or `.zenodo.json`. |
| clerkR | 0.1.3 | Publication tables. | NEWS current. Branch `feat/misho` tracked. |
| boldR | 0.1.0 | fMRI BOLD analysis from fMRIPrep derivatives. | NEWS: "Initial scaffold". No CITATION.cff or `.zenodo.json`. |
| circadia | 0.1.0 | Palettes, ggplot2 theme and scales. | No NEWS.md, CITATION.cff or `.zenodo.json`. |
| ptestR | 0.1.1 | Permutation tests for regression models (CoDe-Neuro). | NEWS has an unreleased section. Stray `grouped_perm_glm.R` and `grouped_perm_glm.Rproj` at root; the root `.R` file is an earlier, shorter version of the function in `R/` (1,082 bytes against 2,715; uses `require()`, no `family` argument, no roxygen). R >= 4.0.0, the others 4.1.0. |
| stateR | 0.1.0 | Brain state metrics (CoDe-Neuro). | NEWS has an unreleased section. No `tests/` folder. `renv` present. Redundant `Maintainer:` and `Type:` fields. No CITATION.cff or `.zenodo.json`. No R version declared. |

### 4.2 Dependencies declared in DESCRIPTION [DESC]

No Circadia package appears in any `Imports`. Every link between packages is in `Suggests` (and one `Remotes`):

- zeitR Suggests axR and mrpheus.
- hypnoR Suggests mrpheus and zeitR.
- syncR Suggests zeitR, slumbR and tallieR, and lists all three in `Remotes`.
- clerkR Suggests Ritable.

Stated in DESCRIPTION text only, with no declared dependency:

- hypnoR "feeds `syncR::sync()`"; mrpheus "exports ... to syncR" and "to hypnor"; boldR "exports ... to syncR".
- Rtractor "designed to sit underneath" mrpheus, hypnoR, zeitR and dynR. None of the four lists Rtractor.
- circadia "designed to be used alongside" zeitR, slumbR, tallieR and syncR. None of them lists circadia.

### 4.3 Dependencies in code [SRC], all 17 scanned

**Executable cross-package calls: two, both from zeitR, both guarded.**

- `zeitR/R/read_axivity.R` line 104 calls `axR::axivity_read_cwa(path)`. `.check_axR_pkg()` is called at line 97, before it. The signature matches (`path`). zeitR reads `raw$sample_rate` from the result, and axR returns a `sample_rate` column. The other columns zeitR reads (`timestamp`, `z`, `light`, `temperature_c`) were not compared against axR's output: UNCHECKED.
- `zeitR/R/raw_accelerometry.R` lines 213 to 215 call `mrpheus::remove_dc()` and `mrpheus::bandpass_filter()`. `.check_mrpheus_pkg()` is called at line 179. Signatures match (`signal`; `signal, sr, low_hz, high_hz`).

These match zeitR's Suggests on axR and mrpheus. They are the only executable cross-package calls in the 17 packages. The other declared Suggests edges are not used in code: hypnoR to mrpheus and zeitR, syncR to zeitR, slumbR and tallieR, clerkR to Ritable.

**Links that exist only in docs, strings or class names:**

- syncR: roxygen example calls `tallieR::export()`, `slumbR::export()`, `zeitR::export()`. None of the three exports a function named `export` [NS]. `sync()` takes `tallie`, `slumb`, `zeit` data frames and joins on `id_col` only. It has no argument for hypnoR, mrpheus or boldR output.
- boldR: example `syncR::sync(..., bold = exp)`. `sync()` has no `bold` argument, and `export_bold()` returns a list of class `boldR_export`, not a data frame. "syncR-ready" appears in message text only.
- hypnoR: the two `mrpheus::` hits in code lines are inside message strings. The only code-level link is an S3 method for class `mrpheus_hypnogram`. `zeitR::` and `circadia::` appear in docs only; circadia is not in Suggests.
- mrpheus: the one `hypnor::new_hypnogram()` in code is inside a message string, spelled in lowercase, which is not the package name (`hypnoR`). DESCRIPTION uses the same spelling. `dynR::` appears once in docs.
- zeitR: `syncR::sync()` appears in docs three times (`lids.R` line 747, `study_sleep_metrics.R` lines 54 and 96). Whether the output fits `sync()` was not checked: UNCHECKED.
- axR docs mention `zeitR::`; luxR docs mention `zeitR::` three times.
- clerkR: docs say `R-itable::herit_batch()` in three places (`clerkR-package.R` line 13, `clerk_extra_examples.R` line 26, `tbl_heritability.R` line 6). That is not a valid namespace; the package is `Ritable`. The link is a statement about compatible output, not a call. Docs also use `broom::` and `scales::`, which clerkR does not declare.

**Declared Imports against code:**

| Package | Result |
| --- | --- |
| syncR | `dplyr`, `rlang`, `cli` used. |
| axR | Imports used. `utils::` used, not declared. `tibble` guarded, in Suggests. |
| slumbR | `tidyr` declared, never used. `tools::` and `stats` used, not declared. |
| tallieR | All 6 used. `stats::` used (10 calls), not declared. `tibble` guarded. |
| hypnoR | All 4 used. Suggests with no call in `R/`: mrpheus, zeitR, dplyr, forcats, lubridate, rlang, tidyr. |
| Rtractor | `stats` used. `grDevices::` used, not declared. `ggplot2` guarded. |
| dynR | All 5 used. `stats` and `utils` used, not declared. Suggests `reticulate` has no call. |
| circadia | `ggplot2` imported through NAMESPACE. `grDevices::` used, not declared. Suggests `htmltools` and `patchwork` have no call. |
| ptestR | All 7 used. `utils::` used, not declared. Suggests `lmerTest` has no mention in `R/`. |
| stateR | All 5 used. `utils::` used, not declared. Suggests `broom` and `tibble` have no call. |
| luxR, sugaR | No `::` calls and no Imports. Suggests `ggplot2` has no call. |
| boldR | All 3 used. `stats::` and `utils::` used, not declared. `corpcor` and `ggplot2` guarded. |
| clerkR | All 10 used (`stats`, `utils`, `grDevices` are declared). Suggests `Ritable` has no call. |
| R-itable | All 5 used. `ggplot2` (18 calls) guarded. Suggests `scales` has no call. |
| mrpheus | All declared Imports used (`rlang` through NAMESPACE). Suggests `scales`, `withr`, `ggplot2` have no call in `R/`. |
| zeitR | Imports used: `cli`, `lubridate`, `tibble`, `tidyr`, `tools`, `Rcpp`. `mclust` is in Imports but its single call is behind `requireNamespace` (`offwrist.R` line 253). `stats` (69 `::` calls plus NAMESPACE imports), `utils` (8) and `graphics` (1) are used, not declared. `dplyr` is in Suggests but `dplyr::case_when` is called without a guard in `export.R` line 120, so `export_hypnogram()` needs it installed. `future`, `future.apply` and `ggplot2` are guarded. Suggests `forcats`, `rlang`, `vdiffr`, `withr` have no call in `R/`. |

Summary across the 17 [SRC]:

- Unused Imports: `tidyr` in slumbR only.
- Used but not declared: `utils` (axR, dynR, ptestR, stateR, boldR, zeitR), `stats` (slumbR, tallieR, dynR, boldR, zeitR), `tools` (slumbR), `grDevices` (Rtractor, circadia), `graphics` (zeitR). `R CMD check` normally flags these. Not run.
- Suggests with no call in `R/` may be used in `tests/` or `vignettes/`: UNCHECKED.

NAMESPACE-only observations [NS]: ptestR imports `tidy` from both broom and broom.mixed, so the second replaces the first at load. boldR registers print methods for both `boldR_tsnr` and `boldr_tsnr`.

### 4.4 Exported name overlaps [NS]

These clash if the packages are attached together.

| Name | Exported by |
| --- | --- |
| `read_acttrust` | axR, zeitR |
| `study_summary` | slumbR, zeitR |
| `score_questionnaire`, `available_instruments` | slumbR, tallieR |
| `compute_lri` | zeitR, luxR |
| `bandpass_filter` | mrpheus, dynR |
| `export_hypnogram` | zeitR, mrpheus |

## 5. Handover claims checked

Confirmed: the package table (versions, licences, organisations, lifecycle, ORCID gap in mrpheus, syncR Suggests and Remotes, clerkR Suggests Ritable, stateR `Maintainer:`, stateR missing `tests/`, R-itable and ptestR clutter), the CITATION.cff version match in all 11 repos that have one.

Corrected or extended:

- Suggests edges omitted: zeitR to axR and mrpheus; hypnoR to mrpheus and zeitR.
- Dependency picture: the handover describes syncR drawing on tallieR, slumbR and zeitR, hypnoR and mrpheus feeding syncR, and Rtractor sitting under four packages. In code, none of these exists. The only executable edges are zeitR to axR and zeitR to mrpheus (section 4.3).
- Finding 2 reading: see section 6.
- Finding 7 details: see section 6.
- R-itable also has a `netlify.toml`. `.Rhistory` is in every repo root.

## 6. Numbered findings

**1. Participant data in zeitR (route: Cassandra).** Confirmed, stronger than stated. [ROOT] [GIT] [file metadata]

- `.gitignore` participant rules are scoped to `dev/`. The only root-level data pattern is `ID0003.txt`. `input1.txt` and `python_nights.csv` are not covered. `.Rbuildignore` lists both, which keeps them out of the built package only.
- The git index lists `input1.txt` and `python_nights.csv` at the root as tracked. It also lists `inst/extdata/input1.txt`, `inst/extdata/python_nights.csv`, `dev/vallim_estimates.csv` and `dev/vallim_nights.csv`. The ignore file says some `dev/` files were tracked before the `dev/*` rule existed.
- Sizes (metadata only): `input1.txt` 8,211,915 bytes at both locations; `python_nights.csv` 5,856 bytes at both. Probably copies. Contents not compared.
- `origin` is `https://github.com/circadia-bio/zeitR.git`. Local `main` (06c5b58) equals the cached `origin/main`.
- History (Lucas ran `git log --oneline --all` on the four paths, 2026-11-20; output pasted into chat): five commits touch them: a52acb1 "scrub subject name/DOB from input1.txt test fixture", 105d02d and 6804b91 (same message: "add read_acttrust unit tests validated against Python reference output"), b67606c and 0c03148 (same message: "align pipeline with Python reference implementation"). The output does not say which path each commit touched.
- Dates from zeitR's local reflog [GIT]: b67606c 2026-06-20 12:36Z; 105d02d 2026-06-21 00:03Z; a52acb1 2026-08-06 18:01Z. 6804b91 and 0c03148 are not in the local reflog. The reflog shows cherry-picks and a rebase-style history elsewhere, so they are probably copies of the other two made on another branch or clone. That is an inference.
- What the history implies, from the commit message only: input1.txt contained a subject name and date of birth at some point, and a52acb1 (2026-08-06) removed them from the file as it stands. A later commit does not remove earlier versions from history. Commits b67606c, 105d02d, 6804b91 and 0c03148 predate the scrub and may still hold the original, unless history was rewritten. I have not seen any file contents and cannot confirm what was scrubbed, in which copy (root or `inst/extdata`), or whether anything else identifying remains.
- File metadata: root `python_nights.csv` was created 2026-06-20 13:11 BST, about 25 minutes before b67606c. That fits b67606c adding it, but it is an inference.
- Lucas's statement (chat, 2026-11-20), not verified by Ariadne: the data in `input1.txt` was already public on the vendor's site, and he does not believe the values are true datapoints, so he sees no risk. Two parts: "already public" can be checked against the vendor source (URL, and whether the file matches the vendor's sample); "not true datapoints" is his belief. Scope not yet stated: whether it covers `python_nights.csv` and the tracked `dev/vallim_nights.csv` and `dev/vallim_estimates.csv`. zeitR's own `.gitignore` comments describe `dev/*python_nights.csv` and similar files as per-participant fixtures with real timestamps, and the scrub commit message names a subject name and date of birth. Passed to Cassandra as stated, for her assessment. Lucas added (chat, 2026-11-20): he built the Vallim pipeline on top of the vendor one. That describes code lineage. Lucas then stated (chat, 2026-11-20) that `dev/vallim_nights.csv` and `dev/vallim_estimates.csv` were produced from the same `input1.txt`, so his statement above covers them. Not verified by Ariadne. `python_nights.csv` is not named in that answer; its source is presumably the same file but is not confirmed. Lucas then stated (chat, 2026-11-20) that he has already checked the vendor provenance and the outstanding questions himself. No output or details were provided, so the vendor-source, checksum and remote-branch items are recorded as his word, not as evidence seen by Ariadne.
- UNCHECKED: whether the pre-scrub commits are on any remote branch (pushed); whether the repo is public; whether the files are in HEAD (the `ls-tree` output has not come back); which path each commit touched; whether the `inst/extdata` copies are deliberate fixtures; what the files contain; whether any other participant data is in history.
- Commands for Lucas, run in zeitR:
  - `git ls-tree -r HEAD --name-only | grep -E 'input1|python_nights'`
  - `git log --oneline --all -- input1.txt python_nights.csv inst/extdata/input1.txt inst/extdata/python_nights.csv` (run; output above)
  - Next, names and line counts only, no contents (do not use `-p` or `git show` without `--stat`): `git show --stat --format='%h %cs %s' a52acb1 105d02d 6804b91 b67606c 0c03148 -- input1.txt python_nights.csv inst/extdata/`
  - Which remote branches hold the pre-scrub commits: `git branch -r --contains b67606c; git branch -r --contains 0c03148; git branch -r --contains 105d02d; git branch -r --contains 6804b91`
  - `gh repo view circadia-bio/zeitR --json visibility -q .visibility`
- Closed by Lucas (chat, 2026-11-20): the vendor data was fake, public and scrubbed, and is not a matter. No other data was committed or pushed into the repo. No data was ever leaked. These are Lucas's statements, not verified by Ariadne. The checks listed above (blob hash against the vendor file, repo visibility, remote branches, tags/releases/Zenodo, `ID*` and `dev/` history) were not run and no output was seen.

**2. Talk claim versus repos (route: Momus).** The handover's reading is wrong. [SLIDES]

- The caption "14 openly licensed, versioned, citable tools. Dashed outline: in development." counts the 14 non-dashed chips on the toolkit slide: axR, zeitR, slumbR, tallieR, hypnoR, mrpheus, syncR, Rtractor, dynR, R-itable, clerkR (11 R packages), Sleep Diaries and ScoreMe (2 apps), and Circadia Docker.
- Dashed (in development): Circadia Environmental Module, PineTime, luxR, sugaR.
- Not on the toolkit slide: boldR, circadia, ptestR, stateR.
- The closing mosaic shows 14 R packages plus the 2 apps. It includes boldR and excludes circadia, ptestR and stateR. The handover's "14 of the 17" matches the mosaic, not the toolkit slide.
- The claim does not depend on boldR. luxR, sugaR and boldR lack CITATION.cff and `.zenodo.json`, but none is among the 14. All 11 counted R packages have both files [ROOT].
- UNCHECKED: CITATION and Zenodo status of the Sleep Diaries, ScoreMe and Circadia Docker repos.

**3. Zenodo claim (route: Momus).** [SLIDES] [ROOT] [CITATION.cff]

- Slides: every release archived with a DOI (near lines 253 and 398), and a CITATION.cff in each repository (near line 399).
- Only R-itable has DOIs in CITATION.cff (a concept DOI and one for 0.2.1). The 11 CITATION.cff versions match DESCRIPTION. All 11 repos have `.zenodo.json`.
- Whether other R package releases are archived cannot be seen from the repos: UNCHECKED.
- "CITATION.cff in each repository" does not hold for luxR, sugaR, boldR, circadia, ptestR and stateR.

**4. Missing NEWS.md.** Confirmed: slumbR, tallieR, syncR, circadia. [ROOT]

**5. Unreleased changes.** Confirmed: axR, hypnoR, Rtractor, ptestR, stateR open with a "development version" heading; the lines read are logo and favicon fixes. The other eight open with a release or scaffold heading. Rtractor's NEWS is the feature branch's, and its top lines do not mention SDA. [NEWS.md head]

**6. stateR has no `tests/`.** Confirmed [ROOT]. The other 16 repos have one.

**7. Metadata drift (route: Momus, low priority).** [DESC]

- Mario's email is missing in slumbR, tallieR, luxR, sugaR, and also mrpheus (not in the handover).
- Roxygen: `RoxygenNote` only: 7.3.2 in syncR, ptestR, stateR; 7.3.3 in slumbR, tallieR. Both `RoxygenNote` and `Config/roxygen2/version: 8.0.0`: axR and dynR (7.3.3), boldR (7.3.2). `Config/roxygen2/version: 8.0.0` only: zeitR, hypnoR, mrpheus, Rtractor, R-itable, luxR, sugaR, clerkR, circadia.
- ptestR and stateR use the KCL email. ptestR's author name is "Lucas G. S. França".
- mrpheus: Lucas has an ORCID in CITATION.cff but not in DESCRIPTION.
- luxR's URL is `lux.circadia-lab.uk`. circadia and syncR list GitHub only.

**8. Local clutter.** Confirmed: `Ritable.Rcheck/` and `Ritable_0.2.1.tar.gz` in R-itable; `grouped_perm_glm.R` and `grouped_perm_glm.Rproj` in ptestR. Whether either is tracked or gitignored: UNCHECKED.

## 7. Routing check against the minion files

- **Cassandra, finding 1:** within her scope. Her file asks for a data description, jurisdiction and institution, which the handover does not give. She does not check git, so the tracking facts above should go to her first.
- **Momus, findings 2, 3, 4, 7:** 2 and 3 are text accuracy and fit. 4 and 7 are repo facts that need a standard to compare against. His file requires a definition of done, which the handover does not state. He cannot see Zenodo archives, which is finding 3's real question. The broken doc references in section 4.3 are code and text accuracy items and would fit his scope.
- **Hephaestus, git and `R CMD check`, finding 6:** fits tooling and builds. The handover does not say whether finding 6 is "report" or "add tests", and his file says he makes exactly the edit requested. `R CMD check` should run from a scratch folder to avoid more `.Rcheck` clutter.
- **Mnemosyne:** recording the outcome with source and date fits. Her retention rule keeps durable, hard-to-re-derive items. Versions and metadata go stale, so the decisions (which folders count, what the slide claim means, that only zeitR calls other Circadia packages) are the part worth keeping.
- **Ariadne:** her file rejects exhaustive maps. This survey treats the question as dependencies and state.

## 8. UNCHECKED

- `tests/` and `vignettes/` for all 17 (Suggests usage there).
- `R CMD check` and test results for any package.
- Uncommitted changes, tags, unpushed commits after the last fetch, merge state of side branches.
- CI workflows (`.github/` exists in all 17).
- NEWS.md beyond the first lines.
- `.gitignore` and `.Rbuildignore` of every repo other than zeitR.
- Whether axR's output columns match every column zeitR reads, and whether zeitR output fits `syncR::sync()`.
- Contents of zeitR's root and `inst/extdata` data files (deliberately not opened).
- Nested `DESCRIPTION` search.

## 9. Questions for Lucas

- Does `libomapi`, or any other folder without a `DESCRIPTION`, count as a package?
- Do boldR and circadia belong on the toolkit slide? The "14" caption does not depend on the answer.
- Do ptestR and stateR (CoDe-Neuro) belong in this survey?
