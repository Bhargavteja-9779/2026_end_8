# PROGRESS

Resume point for this project. If the session ends, say "continue" and work restarts from **Next steps**.

_Last updated: 2026-12-24 (UTC)_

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

## Next steps

- Confirm the Physics of Fluids JCR quartile and author guidelines; write the three `journal_selection` files.
- Stage 2: compare at least 15 topics.
