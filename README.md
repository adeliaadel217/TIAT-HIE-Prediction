# Next-window high-intensity engagement prediction

This notebook predicts high-intensity engagement (HIE) in the next short-video
interaction window using eight preceding windows from the same user.

## Source data

The study uses four standard interaction logs from [KuaiRand-27K](https://kuairand.com/).

- `log_standard_4_08_to_4_21_27k_part1.csv`
- `log_standard_4_08_to_4_21_27k_part2.csv`
- `log_standard_4_22_to_5_08_27k_part1.csv`
- `log_standard_4_22_to_5_08_27k_part2.csv`

## Main experiment

Run Cells 1–12 to prepare the data and train TIAT, logistic regression, and
XGBoost. The first Cell 13 trains the TIAT ablation models.

Before continuing, set `TARGET_RUN` in P1 to the experiment directory printed
by Cell 1. Run P1–P5 to load the data and models associated with that run.
The second Cell 13 loads completed ablation models and continues or starts
training where needed. Cell 14 applies the same procedure to the BST-style
baseline.

Cells 15–17 produce the test metrics, paired user-level bootstrap comparisons,
and ROC and precision–recall curves. The experiment configuration is recorded
in `protocol.json` and the software versions in `environment.json`.

## Supplementary analyses

Set `R2_RUN` in Cell 18 to the experiment directory. The audit uses the four
source CSV files, `protocol.json`, `windows.parquet`, `sample_index_all.parquet`,
and the interaction files in `interactions_parts/`.

Run Cells 18–22 in order. Cell 19 counts exclusions by screening criterion.
Cell 20 compares eligible and ineligible windows. Cell 21 examines UTC hour
boundaries, within-user intensity distributions, and changes in HIE labels.
Cell 22 checks the output files and writes this README.

The threshold comparison uses the same target windows under both definitions.
It measures changes in label assignment without retraining the models.

## Audit outputs

The following files are saved in `round2_audit_v1/`:

- `screening_flow.csv` — Record counts at each screening and deduplication stage.
- `screening_by_source.csv` — First reason for exclusion, reported by source file.
- `window_profiles.csv` — Viewing duration, interaction timing, feedback, and prior activity by window eligibility.
- `utc_boundaries.csv` — Counts of consecutive interaction pairs crossing a UTC hour boundary.
- `intensity_by_user.csv` — Within-user intensity quantiles summarized across users.
- `hie_label_sensitivity.csv` — Changes in HIE labels under the historical 95th-percentile threshold.

## Audit software

- Python 3.13.18
- numpy 2.4.6
- pandas 2.2.3
- pyarrow 23.0.1
