# Next-window high-intensity engagement prediction in short-video interactions

This repository accompanies the study *Time-Intensity Attention Transformer for Next-Window High-Intensity Engagement Prediction in Short-Video Interactions*. The analysis uses eight consecutive interaction windows to predict whether the next window contains at least one interaction whose intensity exceeds the user's historical threshold. High-intensity engagement (HIE) is a behavioral label derived from viewing duration and recorded feedback.

## Repository contents

The [analysis notebook](./3_TIAT_HIE_Prediction.ipynb) and the six supplementary CSV files are in the repository root. Open the CSV files directly to inspect the published results.

| File | Contents | Manuscript location |
|---|---|---|
| [screening_flow.csv](./screening_flow.csv) | Record counts at each screening stage and after exact-duplicate removal | Section 2.3, Table 2 |
| [screening_by_source.csv](./screening_by_source.csv) | Exclusions by source file and by the first criterion each record failed | Section 2.3 |
| [window_profiles.csv](./window_profiles.csv) | Viewing duration, interaction spacing, feedback, and prior activity for eligible targets, labeled ineligible windows, and unlabeled ineligible windows | Section 3.1.1, Table 5 |
| [utc_boundaries.csv](./utc_boundaries.csv) | Counts of consecutive interactions crossing a UTC clock-hour boundary, including pairs separated by five minutes or less | Section 3.1.1 |
| [intensity_by_user.csv](./intensity_by_user.csv) | Within-user intensity quantiles summarized across users | Section 3.1.1 |
| [hie_label_sensitivity.csv](./hie_label_sensitivity.csv) | HIE prevalence and label changes under the primary and historical 95th-percentile thresholds, by partition and overall | Section 3.1.1, Table 6 |

## Source data and input directory

The study uses the standard-recommendation interaction logs from KuaiRand-27K, collected on the Kuaishou short-video platform. Dataset documentation and attribution are available on the [KuaiRand project website](https://kuairand.com/) and in the [dataset paper by Gao et al.](https://doi.org/10.1145/3511808.3557624).

Obtain the following four input files and place them together in the Google Drive folder used by the notebook. The default location in Colab is `/content/drive/MyDrive/dataset/`.

- `log_standard_4_08_to_4_21_27k_part1.csv`
- `log_standard_4_08_to_4_21_27k_part2.csv`
- `log_standard_4_22_to_5_08_27k_part1.csv`
- `log_standard_4_22_to_5_08_27k_part2.csv`

Cell 1 reads the input directory from `TIAT_DATA_DIR` and the output directory from `TIAT_OUTPUT_DIR`. By default, it creates a separate experiment directory under `/content/drive/MyDrive/dataset/processed_tiat_review_v2/`. Keep the path printed by Cell 1. Later cells use it to load the configuration, preprocessed data, and model checkpoints from the same run.

## Prediction task and experiment settings

| Setting | Value |
|---|---|
| Time partitions | Training before 2022-04-29 07:00 UTC. Validation from that boundary until immediately before 2022-05-03 23:00 UTC. Testing from 2022-05-03 23:00 UTC onward. |
| Base window | 10 consecutive interactions from the same user, fixed UTC clock hour, and partition, with a stride of 10 interactions |
| Prediction example | 8 consecutive input windows followed by 1 target window. Adjacent examples within a partition may share historical windows. |
| Interaction intensity | Viewing time in seconds + 5 × like + 10 × comment + 8 × forward − 3 × negative feedback, with a minimum score of zero. Feedback indicators are binary. |
| Primary threshold | The user's historical mean interaction intensity plus 1.5 sample standard deviations, calculated from at least 100 interactions timestamped strictly before the target window begins |
| Positive target | At least 1 of the 10 target interactions strictly exceeds the threshold |
| Training seeds | 42, 123, and 2026 |
| Evaluation | ROC-AUC and average precision for ranking. Accuracy, precision, recall, and F1 at a classification threshold of 0.5. Paired comparisons use 500 user-level bootstrap replicates for seed 42. |

The UTC clock hour is an operational boundary for constructing windows. The supplementary boundary audit measures how often this rule separates closely spaced interactions. The threshold-sensitivity analysis compares labels on the same eligible targets using each user's historical 95th percentile (P95). All reported model performance estimates use the primary threshold.

## Run the main experiment in Google Colab

The steps below use the cell labels written in the notebook. There are two blocks labeled Cell 13, one before P1 and one after P5.

1. Open `3_TIAT_HIE_Prediction.ipynb` in Colab and mount Google Drive. Confirm the four input files are in the configured data directory. Run Cells 1–7 to configure the experiment, screen and deduplicate records, assign chronological partitions, construct windows and prediction examples, and standardize features using the training data. Copy the experiment directory printed by Cell 1.
2. Run Cells 8–12 to define the models and evaluation functions and train TIAT and the tabular baselines. Run the first Cell 13, immediately before P1, to train the matched ablation models.
3. In P1, set `TARGET_RUN` to the experiment directory from step 1. Run P1–P5 to load the data and saved models needed by the remaining cells. After a Colab restart, use the directory of the run you wish to resume.
4. Run the second Cell 13, immediately after P5. It loads completed ablation fits and resumes or starts any remaining fits. Run Cell 14 to train the BST-style Transformer baseline.
5. Run Cells 15–17 for test metrics, paired bootstrap comparisons, and ROC and precision–recall curves.

The experiment directory contains `protocol.json` with the configuration and chronological cutoffs. The following files are generated in that directory:

| Cell | Output | Use |
|---|---|---|
| 15 | `results_per_seed.csv`, `results_mean_std.csv` | Test metrics for individual fits and summaries across seeds. The deterministic persistence baseline is evaluated once. |
| 15 | `paired_user_bootstrap_ci.csv` | Paired differences for TIAT against the matched Transformer and XGBoost (seed 42). |
| 16 | `TIAT_vs_BST_bootstrap.csv` | Paired differences for TIAT against the BST-style Transformer (seed 42). |
| 17 | `roc_pr_comparison.png`, `environment.json` | Test curves and software environment recorded during evaluation. |

## Run the supplementary analyses

If the main experiment has already produced its preprocessing outputs, start at Cell 18. The required inputs are the four source CSV files and, from the same experiment directory, `protocol.json`, `windows.parquet`, `sample_index_all.parquet`, and all 256 `bucket_*.parquet` files in `interactions_parts/`.

| Cell | Action |
|---|---|
| 18 | Set `R2_RUN` to the experiment directory printed by Cell 1. Check the displayed paths. If using a custom directory layout, set `R2_CSV` to the folder containing the four source CSV files. |
| 19 | Count records excluded by each screening criterion, overall and by source file. |
| 20 | Compare the three window eligibility groups. Viewing duration is averaged within each ten-interaction window and summarized across windows in each group. |
| 21 | Audit UTC-hour boundaries, summarize within-user intensity quantiles, and compare labels under the primary and historical P95 thresholds. |
| 22 | Check that the six supplementary CSV files exist and generate the audit README in the output directory. |

The notebook writes the supplementary files to `round2_audit_v1/` inside the selected experiment directory. Cell 22 writes a run-specific `README.md` in that same folder after checking all six CSV files. Use the links under **Repository contents** for the published copies.

## Software environment

**Main experiment.** Cell 17 wrote the following versions to `environment.json` in the experiment directory at evaluation time.

| Software | Recorded version |
|---|---|
| Python | `3.13.18` |
| NumPy | `2.4.6` |
| pandas | `2.2.3` |
| scikit-learn | `1.6.1` |
| PyTorch | `2.14.1+cpu` |
| XGBoost | `3.4.1` |
| PyArrow | `23.0.1` |

The recorded device was `cpu`, and `cuda_available` was `false`. The full Python build string was `3.13.18 (main, Oct 26 2026, 15:28:15) [GCC 13.3.0]`.

**Supplementary analyses.** The audit used Python 3.13.18, NumPy 2.4.6, pandas 2.2.3, and PyArrow 23.0.1. Cell 22 records these versions in the audit README for each execution.

## Check the outputs against the manuscript

| Check | Reported result |
|---|---|
| Screening and deduplication | 322,278,385 raw records; 259,983,627 passed screening; 257,166,386 remained after removing 2,817,241 exact duplicates |
| Eligible prediction targets | 665,598 training, 189,791 validation, and 173,747 test targets (1,029,136 total) |
| UTC-hour boundary audit | 948,170 of 245,997,887 consecutive pairs separated by five minutes or less crossed a UTC hour boundary (0.385%). |
| Historical P95 sensitivity | 56,128 eligible targets (5.45%) changed label. Overall HIE prevalence rose from 22.87% to 23.97%. |
| Main test results | Across three seeds, full TIAT had mean ROC-AUC 0.6845 and average precision 0.3644. The corresponding BST-style Transformer results were 0.6856 and 0.3661. |
