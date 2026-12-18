# v1.0.0 — Online Supplementary Appendix

Supplementary material accompanying **Useful or Redundant? A Controlled Study of Item Metadata in Sequential Recommendation**.

This release packages the online supplementary PDF, supporting numerical evidence, and appendix figures for the camera-ready paper. The original locked F2 validation decision and primary results are preserved.

## Included material

- Online supplementary appendix in PDF format.
- **47 supporting data/evidence files** containing full-precision CSV tables, JSON summaries, and retained provenance records.
- Two appendix figures, each provided in PDF and PNG formats: joint metadata missingness and single-source masking, with measured ID-only references.
- README with a file-by-file evidence guide and statistical interpretation notes.

## Experimental coverage

- Global temporal-split comparisons on Beauty, Sports, and Toys.
- Stand-alone and conditional source contributions, including 36 exploratory marginal-effect confidence intervals.
- Independent post-review seven-method Sports comparison over five seeds and its six paired comparisons.
- Joint item-level metadata missingness on Beauty, Sports, and Toys, including realized mask rates and target-group summaries.
- Beauty gate-label sensitivity analysis using non-harmful utility labels, gate-weight summaries, and comparisons against the original gate and ungated reference.
- Sports Brand shuffling during training.
- Additional Beauty joint residual-training seeds and retained comparability records.
- Original-split temporal audit and the separate corrected Beauty comparison table.

## Statistical and evidence notes

Ranking metrics are on the original 0–1 scale unless stated otherwise. Seed standard deviations and paired-user confidence intervals are identified separately. The 36 marginal-effect intervals are exploratory and unadjusted; the Sports and Beauty comparison families are corrected separately.

All seven Sports method aggregates and six paired contrasts are provided. Individual results are retained for 25 method–seed cells; ten cells for `all_fixed` and `group_subset` are marked NR because they were not retained individually in the supplied export. No individual values were reconstructed from aggregate statistics.

Historical K4 seed 42 and the additional seeds record different code commits; this distinction is disclosed in the appendix.

## Scope

This is a supplementary-document and numerical-evidence release. It excludes LaTeX source, raw Amazon data, item-level metadata, embeddings, checkpoints, full per-query rank archives, and training/inference code.

Research implementation: https://github.com/baohuy2209/uasf-seqrec

Please cite the paper and the actual Zenodo version DOI assigned to this supplementary release after archival.
