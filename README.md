# Next-window high-intensity engagement prediction

This repository contains the notebook and supplementary results for a study of
high-intensity engagement (HIE) in short-video interactions on KuaiRand-27K.
The task uses eight preceding interaction windows to predict whether at least
one interaction in the next window will exceed the user's historical intensity
threshold.

## Repository contents

The notebook and the six supplementary CSV files are located in the root of
this repository.

| File | Contents |
|---|---|
| [`3_TIAT_HIE_Prediction.ipynb`](3_TIAT_HIE_Prediction.ipynb) | Data preprocessing, window construction, model training, evaluation, and supplementary analyses. |
| [`screening_flow.csv`](screening_flow.csv) | Overall record counts from raw input through screening and duplicate removal. |
| [`screening_by_source.csv`](screening_by_source.csv) | Exclusions by source file and by the first screening criterion each record failed. |
| [`window_profiles.csv`](window_profiles.csv) | Viewing duration, interaction timing, feedback, and prior activity across the three window eligibility groups. |
| [`utc_boundaries.csv`](utc_boundaries.csv) | Counts of consecutive interaction pairs crossing a UTC hour boundary, including pairs separated by five minutes or less. |
| [`intensity_by_user.csv`](intensity_by_user.csv) | Within-user intensity quantiles summarized across users. |
| [`hie_label_sensitivity.csv`](hie_label_sensitivity.csv) | HIE prevalence and label changes under the primary and historical 95th-percentile thresholds, by partition and overall. |

## Source data

The study uses four standard recommendation logs from
[KuaiRand-27K](https://kuairand.com/):

- `log_standard_4_08_to_4_21_27k_part1.csv`
- `log_standard_4_08_to_4_21_27k_part2.csv`
- `log_standard_4_22_to_5_08_27k_part1.csv`
- `log_standard_4_22_to_5_08_27k_part2.csv`

## Prediction task

Each complete window contains ten consecutive interactions from one user
within the same UTC clock hour and chronological partition. A prediction
example consists of eight input windows followed by one target window.

The primary HIE threshold is the user's historical mean interaction intensity
plus 1.5 sample standard deviations. It is calculated using at least 100
interactions with timestamps strictly earlier than the start of the target
window. The target receives a positive label if at least one of its ten
interactions exceeds that threshold.

## Running the main experiment

The notebook uses Google Colab and Google Drive. Update the source and output
paths to match your storage before running the experiment.

1. Run Cells 1–7 to configure the experiment, process the logs, construct
   windows and prediction sequences, and standardize the features using the
   training data. Record the experiment directory printed by Cell 1.
2. Run Cells 8–12 to define and train TIAT and the tabular baselines.
   The first Cell 13, immediately before P1, trains the TIAT ablation models.
3. In P1, set `TARGET_RUN` to the experiment directory printed by Cell 1.
   Run P1–P5 to prepare the data and models for the remaining steps.
   This block also supports recovery after a Colab restart.
4. Run the second Cell 13, immediately after P5. It loads completed ablation
   models and resumes or starts training where needed. Run Cell 14 for the
   BST-style Transformer baseline.
5. Run Cells 15–17 to obtain test metrics, paired user-level bootstrap
   comparisons, and ROC and precision–recall curves.

The experiment configuration is recorded in `protocol.json`. Cell 17 records
the main experiment's software versions in `environment.json`. Both files
are written to the experiment directory.

## Running the supplementary analyses

The supplementary analyses use the four source logs and the following
preprocessing outputs from the same experiment: `protocol.json`,
`windows.parquet`, `sample_index_all.parquet`, and the interaction files
in `interactions_parts/`.

| Cell | Procedure |
|---|---|
| 18 | Set `R2_RUN` to the experiment directory and check the input files. |
| 19 | Count exclusions by screening criterion and source file. |
| 20 | Compare eligible targets, labeled ineligible windows, and windows with insufficient history for labeling. |
| 21 | Examine UTC hour boundaries, summarize intensity distributions, and compare HIE labels under the primary and historical 95th-percentile thresholds. |
| 22 | Verify that the six CSV files exist and generate this README. |

If the preprocessing outputs are available, run Cells 18–22 directly.
The threshold comparison uses the same eligible targets under both
definitions and evaluates changes in label assignment without retraining
the models.

The notebook writes the supplementary files to `round2_audit_v1/` inside
the experiment directory. The published copies of the six CSV files are
available directly on the main page of this GitHub repository.

## Software versions for the supplementary analyses

- Python: 3.13.18
- numpy: 2.4.6
- pandas: 2.2.3
- pyarrow: 23.0.1
