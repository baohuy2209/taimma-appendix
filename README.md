# TAIMMA — Online Supplementary Appendix

Supplementary material for **Useful or Redundant? A Controlled Study of Item Metadata in Sequential Recommendation**.

This repository provides the online appendix and supporting numerical evidence for the camera-ready paper. It complements the [research code repository](https://github.com/baohuy2209/uasf-seqrec); it contains no training or inference implementation.

**Release version: v1.1.0.**

## Read the appendix

Download or open **[TAIMMA_Online_Appendix.pdf](TAIMMA_Online_Appendix.pdf)**.

The appendix documents the additional temporal-split experiments, source-contribution analyses, metadata-missingness interventions, gating analyses, and statistical checks. The original locked F2 validation decision and primary experimental results remain unchanged.

## Repository contents

| Location | Contents |
| --- | --- |
| [TAIMMA_Online_Appendix.pdf](TAIMMA_Online_Appendix.pdf) | Online supplementary appendix |
| [data/](data/) | Supporting CSV tables, JSON summaries, and provenance records |
| [figures/](figures/) | Appendix figures in PDF and PNG formats |
| [RELEASE_NOTES.md](RELEASE_NOTES.md) | Description of the supplementary-material release |

The v1.1.0 release contains 98 supporting data/evidence files and four figure assets. LaTeX source is not included in this repository.

## Evidence guide

The package identifiers below are navigation labels used in the experimental archive.

| Analysis | Supporting files |
| --- | --- |
| **G1 — Global temporal split** | [data/g1/](data/g1/): split statistics, per-seed results, summaries, and paired contrasts for Beauty, Sports, and Toys |
| **G2 — Independent post-review Sports comparison** | [data/g2/sports/release/](data/g2/sports/release/): seven-method aggregate results and six paired comparisons; additional retained job records in [data/g2/](data/g2/) |
| **G2 — Available individual seed metrics** | [g2_seed_metrics_available.csv](data/g2_seed_metrics_available.csv) and [g2_seed_metrics_from_saved_ranks.csv](data/g2_seed_metrics_from_saved_ranks.csv) |
| **G3a — Marginal source contributions** | [data/g3a/](data/g3a/): stand-alone and conditional effects, including 36 confidence intervals |
| **G3b — Joint item-level metadata missingness** | [data/g3b/](data/g3b/): per-seed and aggregate results for Beauty, Sports, and Toys |
| **G3b — Realized masks and target groups** | [g3b_realized_masks_by_seed.csv](data/g3b_realized_masks_by_seed.csv) and [g3b_target_groups_by_seed.csv](data/g3b_target_groups_by_seed.csv) |
| **G3c — Sports Brand shuffling** | [data/g3c/](data/g3c/): authentic/shuffled results and paired interval |
| **G3d — Non-harmful utility gate labels** | [data/g3d/](data/g3d/): label proportions, gate weights, per-seed metrics, summaries, and paired comparisons |
| **G3d — Variant versus ungated reference** | [g3d_variant_minus_ungated_ci.json](data/g3d_variant_minus_ungated_ci.json) |
| **K4 — Joint residual-training diagnostic** | [data/k4/](data/k4/): additional-seed summary and retained protocol/freeze records |
| **Original-split temporal audit** | [temporal_audit.csv](data/temporal_audit/temporal_audit.csv) |
| **Corrected Beauty comparison family** | [test_family_comparisons_corrected.csv](data/corrected_p/test_family_comparisons_corrected.csv) |
| **Single-source masking and ID references** | [single_source_masking_original.csv](data/single_source_masking_original.csv) and [id_reference.csv](data/id_reference.csv) |
| **G2 - Seed matrices and validation** | [NDCG@10 matrix](data/g2/sports/release/seed_matrix_ndcg10.csv), [Recall@10 matrix](data/g2/sports/release/seed_matrix_recall10.csv), and [46 validation comparisons](data/g2/sports/release/seed_recovery_validation.csv) |
| **S34 - Target-group summaries** | [table_s34_target_group_summary.csv](data/g3b/table_s34_target_group_summary.csv) |
| **S35 - Single-source masking at 80%** | [table_s35_single_source_masking_80pct.csv](data/table_s35_single_source_masking_80pct.csv) |
| **K4 - All three descriptive seeds** | [k4_all_seed_metrics.csv](data/k4/beauty/release/k4_all_seed_metrics.csv) |
| **Coverage and data checks** | [data_coverage_20261219.csv](data/data_coverage_20261219.csv) and [data_update_validation_20261219.json](data/data_update_validation_20261219.json) |
| **Evidence provenance** | [provenance_manifest.json](data/provenance_manifest.json) |

## Reading the results

- C, B, and T denote Category, Brand, and Title. SD denotes source dropout.
- Ranking metrics use the original **0–1 scale**, unless a table explicitly states otherwise.
- **Mean ± SD** denotes the arithmetic mean and sample standard deviation across the stated seeds.
- **95% CI** denotes a paired-user bootstrap confidence interval conditional on the fitted models. It is distinct from variation across training seeds.
- The **36 exploratory marginal-effect intervals are unadjusted**. The Sports six-comparison family and the original Beauty ten-comparison family are corrected separately.
- G1 uses a global temporal split. Its absolute scores should not be treated as directly comparable with scores from the original per-user chronological split.
- Joint metadata missingness removes C, B, and T together on selected catalog items during inference. It does not constitute an unseen-item cold-start evaluation.

Empty target groups at 0% metadata masking have undefined conditional metrics and remain blank; they are not zero-valued observations.

Consult the PDF for each experiment's datasets, seeds, reference models, and interpretation.

## Evidence coverage

The Sports comparison provides all **35 method-seed rows** for seven methods over seeds 42-46, with both NDCG@10 and Recall@10, together with the seven-method aggregates and all six paired contrasts. Twenty-five rows come from the original test-rank files. The ten rows for `all_fixed` and `group_subset` were recovered by evaluating the original frozen checkpoints, without retraining or changing the selected models. All 46 comparisons of the resulting means, sample SDs and paired confidence intervals agree with the original G2 release within a tolerance of 1e-12. The replay environment and validation results are recorded in [seed_recovery_status.json](data/g2/sports/release/seed_recovery_status.json); row-level origins and checksums are recorded in [g2_seed_metrics_provenance.csv](data/g2_seed_metrics_provenance.csv).

Historical K4 seed 42 and additional seeds 43–44 record different code commits, as disclosed in the appendix. This evidence is not presented as an identical-code rerun of all three seeds.

## Using this material

No Python environment or GPU is needed to read the PDF, figures, CSV files, or JSON records. Model execution and figure-generation utilities are maintained in the separate [research code repository](https://github.com/baohuy2209/uasf-seqrec).

Raw Amazon reviews, item-level metadata, embedding arrays, model checkpoints, and full per-query rank archives are excluded. This package supports inspection of reported numerical evidence; it does not by itself replay model inference. Paths and hashes in provenance records refer to the source experiment archive and need not resolve within this lightweight repository.

## Citation and archival record

Please cite the paper and the exact version DOI assigned to the supplementary archive associated with this release. The research code and supplementary material are separate archival objects; use their respective version DOIs when citing them.

## Rights

A reuse license has not yet been declared for this supplementary package. The MIT license of the separate research code repository does not automatically apply to this PDF and its supporting material.

## Release integrity

The downloadable release ZIP includes `DATA_CATALOG.csv`, `release_manifest.json`, and per-file checksums in `SHA256SUMS.txt`. These identify its included files; historical provenance records may also reference artifacts outside this lightweight package.
