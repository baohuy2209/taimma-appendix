# v1.1.0 - Revised Appendix and Complete Supporting Data

Supplementary material for **Useful or Redundant? A Controlled Study of Item Metadata in Sequential Recommendation**.

## Included material

- Updated 25-page `TAIMMA_Online_Appendix.pdf`.
- **98 supporting data/evidence files**, including full-precision CSV tables, JSON summaries and provenance records.
- Four figure assets: two figures, each in PDF and PNG format.
- Updated README, data catalog, release manifest and SHA-256 checksums.

## Changes from v1.0.0

- Complete the G2 Sports matrices in Tables S18-S19: **7 methods x 5 seeds = 35 method-seed rows**, with both NDCG@10 and Recall@10. The ten previously unreported rows for the ungated and group-subset baselines were recovered by replaying the original frozen checkpoints, without retraining.
- Verify the recovered G2 means, sample SDs and paired CIs against the original release: **46/46 comparisons passed**, maximum absolute difference approximately 9.7e-17.
- Add row-level G2 provenance, complete seed matrices, frozen comparison records and recovery validation summaries.
- Add consolidated global-temporal and joint-missingness tables, target-group summaries for Table S34, full-precision 80% single-source masking ratios for Table S35, and a descriptive K4 table containing seeds 42-44.
- Retain separate historical/post-review origins and code-revision information for K4.
- Align the appendix and documentation with the complete data coverage, including the S35 ratios of **0.581** for Beauty and **0.509** for Toys under Brand masking without source dropout.

## Statistical interpretation

Ranking metrics are on the original 0-1 scale unless stated otherwise. Sample SDs across training seeds and paired-user bootstrap CIs are different quantities. The 36 marginal-effect intervals are exploratory and unadjusted; the six Sports comparisons and ten Beauty comparisons remain separate multiplicity families.

The G2 recovery does not introduce new training runs or change the previously reported aggregate comparisons. The replay environment differs from the original GPU environment and is documented in the data. Empty target groups retain undefined metrics. The K4 historical seed and additional seeds use different code revisions; the three-row table is descriptive and is not an identical-version replication.

## Scope and archival citation

This repository releases the appendix, numerical evidence and figures. Raw Amazon reviews, item-level metadata, embeddings, model checkpoints, full per-query rank archives, LaTeX source and training/inference implementation are excluded.

Research implementation: https://github.com/baohuy2209/uasf-seqrec

For citation, use the exact version DOI assigned to the supplementary archive associated with this release.

## Previous version

**v1.0.0** was the initial supplementary release, containing 47 data/evidence files, four figure assets and 25 individually retained G2 method-seed rows. Its missing-row coverage statements are superseded by v1.1.0.
