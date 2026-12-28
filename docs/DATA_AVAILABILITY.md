# Data availability

The associated [published article](https://doi.org/10.1016/j.ecoinf.2026.104225) is the authoritative publication record. This document describes the contents and limitations of the GitHub archive; it does not replace the publisher's data availability statement.

## Included

The repository includes archived observational predictor tables, derived observational predictions, figures, tables, diagnostics, environment specifications, the approved derived DCPP predictor CSVs required for Table S3, and member-level recruitment predictions and evaluation outputs for Table 2. Archived Table 1 prediction rows include observed recruitment values used for evaluation; the separate approved raw recruitment input file is not included.

## External or restricted

Original SST NetCDF data, observed recruitment extracted from the ISC assessment source, saved GAM/RF model artifacts, exact xMCA dependencies, and upstream DCPP source data may require separate acquisition or permission. The final CV-based realization input and derived outputs are included as approved archived artifacts; the earlier seed-123 Monte Carlo input and outputs are excluded.

Table S3 uses archived derived DCPP predictor CSVs. It does not reproduce or redistribute raw DCPP SST through the Table S3 workflow.

## CMIP6/DCPP attribution and licensing status

The derived predictor CSVs are attributed to the CMIP6 Decadal Climate Prediction Project (DCPP); see the [official CMIP6 DCPP webpage](https://www.wcrp-esmo.org/projects-and-panels/dcpp/dcpp-cmip6) and the [CMIP6 Terms of Use, version 6.2](https://pcmdi.llnl.gov/CMIP6/TermsOfUse/TermsOfUse6-2.html). The CSVs contain observational-SVD-projected predictors, not raw CMIP6/DCPP SST. The original model-specific source identifiers, dataset DOI/version/variant metadata, and current per-model license records were not recovered in this archive, so dataset-specific license verification is not independently established here. Inclusion records the current release decision and attribution; it is not a substitute for confirming the applicable upstream terms before redistribution or reuse.

## Recruitment source

Observed recruitment is sourced from ISC (2022), Stock assessment of Pacific bluefin tuna in the Pacific Ocean in 2022, Figure 5-14, page 135. Source page: https://meetings.wcpfc.int/node/16246. Public accessibility does not establish redistribution permission.

## Licensing

See [LICENSE](../LICENSE) and [CITATION.cff](../CITATION.cff). The existing declaration covers original materials under CC BY 4.0 ([license text](https://creativecommons.org/licenses/by/4.0/legalcode)); the article license and third-party data terms are separate. Third-party climate, SST, recruitment, and DCPP data retain their original terms. No repository license overrides upstream restrictions. Confirm redistribution rights before packaging external data or model artifacts.

## Reproducibility implications

Archived figures and derived tables do not imply that all upstream data are publicly available. Figure 4 distinguishes GAM conditional-mean uncertainty, RF IJ estimation uncertainty, and cross-validated residual/data variability. The final recruitment-assessment uncertainty experiment is a separate CV-based lognormal workflow with its own archived realizations and summaries. See docs/REPRODUCE.md.
