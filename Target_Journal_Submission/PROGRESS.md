# PROGRESS

Resume point for this project. If the session ends, say "continue" and work restarts from **Next steps**.

_Last updated: 2026-12-29 (UTC)_

## Status by stage

| Stage | Status |
|---|---|
| 1. Journal selection | **Done**: Physics of Fluids (AIP) |
| 2. Topic selection | In progress |
| 3. Literature review and novelty check | Not started |
| 4. Study plan | Not started |
| 5. Build and run | Not started |
| 6. Manuscript | Not started |
| 7. Ten internal reviews | Not started |
| 8. Final checks and package | Not started |

## Environment (checked first, as the brief asks)

- 4 CPU cores (Xeon 2.3 GHz), 15 GB RAM, no GPU, about 61 GB free disk; unrestricted network.
- LibreOffice and pandoc available for DOCX/PDF work. Python 3.13.
- Consequence: the project must be CPU-feasible (tabular / short time series, small neural networks).

## Decisions so far

1. **The 72-day acceptance limit is the binding constraint.** Measured submission-to-acceptance for 65 journals from
   received/accepted dates (Crossref assertions, or dates printed in open-access copies). Almost all have medians above 72 days.
   Evidence: `journal_selection/evidence/`.
2. **Finalists:** Physics of Fluids (AIP), Smart Agricultural Technology (Elsevier), IEEE Open Journal of the Computer Society.
3. **Physics of Fluids is the leading choice.** It is the only one that passes on both the publisher's own figure
   (54 days average to acceptance) and the sample (n = 44, median 70.5 days, 95% bootstrap CI 64-79).
4. **IEEE Open Journal of Vehicular Technology ruled out on AI policy.** Its author page says AI tools "may not be used in
   place of an author to generate content". This manuscript is AI-drafted, so submitting it there would breach the policy.
5. **IEEE T-IM ruled out:** 21.3 weeks submission to e-publication (2025), and papers based only on existing datasets are
   typically rejected without review.

## Things that could not be verified automatically

- ScienceDirect, OUP, Taylor & Francis and pubs.aip.org pages refuse automated access. Facts that live only there are marked
  "unverified" and need a manual look in a browser.

## Stage 2 notes so far (nothing decided yet)

- **Leading idea:** calibrated uncertainty for machine-learning predictions of airfoil lift and drag on shapes the model has not
  seen. Data access checked: the NREL "2k shapes" file is 835 GB, but its coefficient arrays (1,830 shapes x 25 angles, three
  Reynolds numbers) can be read remotely without downloading it. The "9k shapes" file (8,996 shapes, two angles) is 57 GB.
  Licence is listed as CC BY 4.0 in catalogue search results; still to be confirmed on the dataset page.
- **UIUC wind-tunnel data:** volumes 2, 4 and 6 download; the links for volumes 1, 3 and 5 did not return archives.
- **Closest prior work to check in full:** arXiv 2607.17297 (conformal prediction for car aerodynamics), arXiv 2512.13069
  (multi-fidelity aerodynamics), 10.1016/j.taml.2026.100776 (3D aerodynamics), arXiv 2608.15500 (hierarchical conformal theory).
- **Ruled out as already covered:** leakage from decomposing a whole series before forecasting (for example
  10.1016/j.apm.2025.116376 for wind speed, 10.3389/fmars.2024.1382248 for wave height, arXiv 2405.06986 in general).

## Open question for the author: SAGAR2027 conference (raised 30 December 2026, India time)

- Submission closes 30 December 2026 (extended from 20 November). Source: https://www.sagar2027.com/
- Not a match for the current plan: no manuscript exists yet, the leading idea is fluid dynamics rather than smart grid, and the
  output is a possible Bentham Science book chapter, not a JCR Q1 journal article.
- The same manuscript cannot be with both venues: AIP requires that it is not under consideration elsewhere, and its editors judge
  overlap with proceedings papers. Source: https://publishing.aip.org/resources/researchers/policies-and-ethics/authors/
- Not verified: which Bentham series is meant, whether that series is in Scopus, page limit, fee, template, closing hour, and
  any AI-use rule specific to Bentham books (its general author rules, seen only in search results, ask for disclosure).
- Recommendation: stay with the journal plan. A conference paper would have to be a separate study.

## Next steps

- Finish Stage 2: compare at least 15 topics, stress-test the leading idea, then choose.
- Author to confirm by hand: Physics of Fluids JCR quartile, author guidelines and cover-letter rule
  (see `journal_selection/journal_verification.md`).
