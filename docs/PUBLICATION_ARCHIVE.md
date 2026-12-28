# Publication archive record

## Associated publication

Wang, H.-Y., Tseng, W.-L., Sheu, J.-W., & Wang, Y.-C. (2027). Trans-basin teleconnections regulate variability in Pacific bluefin tuna recruitment. *Ecological Informatics, 101*, 104225. https://doi.org/10.1016/j.ecoinf.2026.104225

- Publisher: [ScienceDirect](https://www.sciencedirect.com/science/article/pii/S1574954126006369), February 2027 issue.
- Existing repository name is retained for link continuity.
- Proposed software release: `v1.0.0`. No release, software DOI, Zenodo deposit or repository archival is claimed by this record.

## Frozen analysis

- Baseline: [`2db8de9fce66db3154ec743cf86b75adeda210a6`](https://github.com/YC-Wang/Wang-2026-PBF-Recruitment-Teleconnections/tree/2db8de9fce66db3154ec743cf86b75adeda210a6).
- Scientific merge: [`d1ed55217bb60999be48607173382a973a1d2ffb`](https://github.com/YC-Wang/Wang-2026-PBF-Recruitment-Teleconnections/commit/d1ed55217bb60999be48607173382a973a1d2ffb); only README changed between this merge and the baseline.
- Final closure PR is restricted to documentation and citation metadata. All scientific code, notebooks, configuration, dependency specifications, data and results must remain byte-identical to the baseline.
- Preserve historical branches and the existing scientific validation records.

## Retained results and evidence

| Component | Evidence and scope |
| --- | --- |
| Observational SVD | Fold-specific 1981–2020 predictors; fixed-domain selection from full-period maps; raw SST and exact xMCA/bases remain external or unavailable. |
| Table 1 | Archived six model rows and 40 held-out predictions per model; closure audit independently recomputed r, MSE and CV from these saved predictions and matched all six archived rows within 1e-10 absolute tolerance. No model was refit. |
| Figure 4 / Figure R1 | Archived uncertainty and corrected EDF outputs; original forests and some historical audit records remain external. |
| Table S2.1 / recruitment uncertainty | 500 CV-lognormal realizations, 500 prediction checkpoints and retained summaries; full new refitting requires external inputs. |
| Table 2 | Six archived DCPP skill rows, member-level predictions and annual/aggregate ensemble metrics. Fresh metric evaluation requires approved observed recruitment input. |
| Table S3 | Archived predictor inputs and correlation results; the two sets of five lead predictor CSVs have matching Git blob hashes. Raw DCPP SST preprocessing is not reproduced. |

## Publication comparison and outstanding limitations

The publisher's title, four article authors, journal, volume, article number and DOI were verified. The accessible article methodology confirms the fixed domains, fold-specific SVD and 1981–2020 evaluation. Exact comparison with the final publisher tables, figures, supplementary materials and data availability statement is pending because the full publication sections were not retrievable during this audit. In particular, the primary archived Table 1 CSV has no confidence interval columns; no missing published values have been inferred or added. The archive is not a self-contained end-to-end rerun package.

The existing license is retained; third-party redistribution rights and dataset-specific CMIP6/DCPP source identifiers require separate review before any new deposit. The software citation credits the publication team as proposed archive attribution; confirm this credit before release if code contributors differ from paper authors.

## Release and closure sequence

1. Review the documentation-only PR, including citation attribution, final article comparison and outstanding limitations.
2. Verify that only authorized documentation/citation paths differ from the frozen baseline; run available checks in isolated checkouts if needed.
3. After explicit approval, merge the PR and tag the documentation-complete commit as `v1.0.0`, retaining the exact analysis baseline link above.
4. Consider a separate software DOI/deposit only after redistribution review. Preserve private external inputs, models and publication materials in the authorized institutional/local archive.
5. Archive GitHub as read-only only after separate owner approval.

This record does not attest that any of these future actions has already occurred.
