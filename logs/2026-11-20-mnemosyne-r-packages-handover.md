# Handover to Ariadne: R package survey

**Written:** 2026-11-20. **Chat:** Minions project, run under Mnemosyne's name (should have been Ariadne's job).
**Source:** file-level reads of `/Users/lucas/Developer/GitHub` (Filesystem tool). No git, no R, no network to the repos.
**Status of this note:** first-pass survey. Everything under "Not verified" is unverified and must not be treated as fact.

## Task for Ariadne

Lucas asked for all of his R package repos to be checked. Produce an orientation map of the 17 packages (what each is, how they depend on each other, what state each is in), then confirm or correct the findings below. Route findings as in "Handoffs" at the end.

## Scope

Rule used: a top-level directory in `GitHub/` with a `DESCRIPTION` file. A search for nested `DESCRIPTION` files found none. The list on the RSM talk slides (`rsm_talk/index.qmd`, 3 November 2026) covers 14 of the 17; `circadia`, `ptestR` and `stateR` are not on the slides.

Not counted (no `DESCRIPTION`): `Per3`, `libomapi`, `myAnalysis`, `testAnalysis`, `test`, `teach_rocker`, `peopleCluster`, `intro_to_R_stats`, `zeitr_vallim_debug`, the two `*.r-universe.dev` folders. `libomapi` is the OMAPI library that axR vendors, so Lucas may want it counted. Ask him.

## Packages

| Package | Version | Licence | Organisation (from URL) | Notes |
| --- | --- | --- | --- | --- |
| axR | 0.1.3 | MIT | circadia-bio | Experimental. Axivity AX3/AX6 and ActTrust import. Vendors OMAPI in `src/`. Linux needs libudev. NEWS has unreleased logo fixes. |
| zeitR | 0.1.8 | MIT | circadia-bio | Actigraphy pipeline. NEWS current (2026-08). |
| slumbR | 0.1.0 | MIT | circadia-bio | Sleep Diaries companion. No NEWS.md. |
| tallieR | 0.2.0 | MIT | circadia-bio | ScoreMe companion. No NEWS.md. Has netlify.toml. |
| hypnoR | 0.1.1 | MIT | circadia-bio | Hypnogram layer. NEWS has unreleased logo fixes. |
| mrpheus | 0.2.0 | MIT | circadia-bio | Raw PSG/EEG. NEWS current (2026-11). Active YASA-parity work, see `2026-11-20-hephaestus-handoff.md`. No ORCID for Lucas in Authors@R. |
| syncR | 0.1.0 | MIT | circadia-bio | Integrator. No NEWS.md. DESCRIPTION URL is GitHub only. zeitR, slumbR, tallieR are in Suggests and Remotes, not Imports. |
| Rtractor | 0.1.1 | GPL (>= 2) | circadia-bio | GPL is deliberate (wrapped GPL reference code, `inst/COPYRIGHTS`). NEWS has unreleased logo fixes. |
| dynR | 0.1.5 | MIT | circadia-bio | Experimental. Has ROADMAP.md. NEWS current. |
| R-itable | 0.2.1 | MIT | circadia-bio | Repo `R-itable`, package name `Ritable`. Only repo with DOIs in CITATION.cff. |
| luxR | 0.0.0.9000 | MIT | circadia-bio | Scaffold: pipeline functions raise "Not yet implemented". No CITATION.cff or .zenodo.json. |
| sugaR | 0.0.0.9000 | MIT | circadia-bio | Same scaffold state as luxR. |
| clerkR | 0.1.3 | MIT | circadia-bio | Tables. NEWS current. Suggests Ritable. |
| boldR | 0.1.0 | MIT | circadia-bio | "Initial scaffold" in NEWS. No CITATION.cff or .zenodo.json. Not on the slides' toolkit layers, but in the thank-you mosaic. |
| circadia | 0.1.0 | MIT | circadia-bio | Palettes and ggplot2 theme. No NEWS.md, CITATION.cff or .zenodo.json. Not on the slides. |
| ptestR | 0.1.1 | MIT | CoDe-Neuro | Permutation tests. NEWS has unreleased logo fixes. 0.1.0 used in França et al. (2024), Nature Communications. Stray `grouped_perm_glm.R` at repo root. No CITATION.cff or .zenodo.json. |
| stateR | 0.1.0 | MIT | CoDe-Neuro | Brain-state metrics. NEWS has unreleased logo fixes. No `tests/` folder although testthat is in Suggests. Has renv. Redundant `Maintainer:` field. No CITATION.cff or .zenodo.json. |

`CITATION.cff` version matches `DESCRIPTION` in all 11 repos that have one (axR, zeitR, slumbR, tallieR, hypnoR, mrpheus, syncR, Rtractor, dynR, R-itable, clerkR).

## Dependency picture (from DESCRIPTION text, not from running code)

- Collect: axR (accelerometers), with SleepDiaries and ScoreMe as apps, not R packages.
- Process: zeitR, slumbR, tallieR, hypnoR, mrpheus.
- Integrate: syncR, drawing on tallieR, slumbR and zeitR. hypnoR is described as feeding `syncR::sync()`, and mrpheus exports metrics to syncR. syncR's DESCRIPTION names only the first three.
- Analyse: Rtractor (shared complexity layer, meant to sit under mrpheus, hypnoR, zeitR, dynR), dynR, Ritable, luxR, sugaR, stateR, ptestR (CoDe-Neuro).
- Report: clerkR (Suggests Ritable).
- Visual identity: circadia (palettes, theme).
- Integrate, later: boldR exports to syncR (per DESCRIPTION).

Ariadne to confirm against the code (`Imports`/`Suggests` against actual `::` calls).

## Findings to confirm (route in brackets)

1. **Possible participant data in zeitR.** The repo root holds `input1.txt` and `python_nights.csv`. Both are in `.Rbuildignore`. The `.gitignore` participant-data rules are scoped to `dev/`, so these root files are not covered by them. Contents were deliberately not opened. Whether they are tracked is unknown. [Cassandra]
2. **Talk claim versus repos.** Slide text: "14 openly licensed, versioned, citable tools". 14 packages match the 14 on the slides only if boldR is counted, but boldR is absent from the toolkit slide. luxR, sugaR and boldR have no CITATION.cff or .zenodo.json. [Momus]
3. **Zenodo claim.** The slides say every release is archived with a DOI. Only R-itable shows DOIs in CITATION.cff. Other release repos have `.zenodo.json`, but archiving cannot be seen from the files. [Momus]
4. **Missing NEWS.md:** slumbR, tallieR, syncR, circadia. [Momus]
5. **Unreleased changes under "development version":** axR, hypnoR, Rtractor, ptestR, stateR. [Ariadne to note]
6. **stateR has no tests directory.** [Hephaestus]
7. **Metadata drift:** Mario's email missing in slumbR, tallieR, luxR, sugaR; roxygen versions mixed (7.3.2: syncR, boldR, ptestR, stateR; 7.3.3: slumbR, tallieR; 8.0.0: the rest); ptestR and stateR use the KCL email, the others Northumbria. [Momus, low priority]
8. **Local clutter:** `Ritable.Rcheck/` and `Ritable_0.2.1.tar.gz` in the R-itable directory (gitignored); stray `grouped_perm_glm.R` in ptestR. [Ariadne to note]

## Not verified

- Git state of every repo: branch, uncommitted changes, unpushed commits, remotes, tags. Needs `git status -sb`, `git remote -v`, `git tag` from Lucas or Hephaestus.
- Whether the zeitR root files are tracked: `git ls-files | grep -E "input1|python_nights"`.
- Whether any tests pass, and any `R CMD check` result.
- CI status (`.github/` exists in all 17; workflows not read).
- NEWS.md contents beyond the top few lines.
- The `.Rbuildignore` and `.gitignore` of any repo other than zeitR and R-itable.
- Ariadne's own file, other minion files and `_template.md` were not read for this note; only `PROJECT.md`, `README.md` and `mnemosyne.md`.

## Questions for Lucas

- Should `libomapi` or any other directory in the not-counted list be treated as a package?
- Should boldR and circadia be added to the slides' toolkit, or are they meant to stay off it?
- Are ptestR and stateR meant to be in this survey alongside the circadia-bio packages, given the different organisation and email?

## Handoffs

- **Ariadne:** map the 17 repos and confirm the dependency picture and the table above.
- **Cassandra:** finding 1.
- **Momus:** findings 2, 3, 4 and 7, after Ariadne's confirmation.
- **Hephaestus:** the git and `R CMD check` runs, and finding 6.
- **Mnemosyne:** record the outcome once the above return, with source and date.
