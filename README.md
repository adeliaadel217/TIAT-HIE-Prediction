# Next-window high-intensity engagement prediction

This repository contains the notebook and supplementary results for a study of
high-intensity engagement (HIE) in short-video interactions on KuaiRand-27K.
The prediction task uses eight preceding windows to estimate whether the next
window will contain at least one interaction that exceeds the user's historical
intensity threshold.

## Repository contents

The notebook and all six supplementary CSV files are located in the root of
this repository.

| File | Contents |
|---|---|
| `3_TIAT_HIE_Prediction.ipynb` | Data preprocessing, window construction, model training, evaluation, and supplementary analyses. |
| `screening_flow.csv` | Overall record counts from raw input through screening and duplicate removal. |
| `screening_by_source.csv` | Counts of excluded records for each source file, classified by the first screening criterion that each record failed. |
| `window_profiles.csv` | Viewing duration, interaction timing, feedback, and prior activity across the three window eligibility groups. |
| `utc_boundaries.csv` | Counts of consecutive interaction pairs crossing a UTC clock-hour boundary, including pairs separated by five minutes or less. |
| `intensity_by_user.csv` | Within-user intensity quantiles summarized across users. |
| `hie_label_sensitivity.csv` | HIE prevalence and label changes under the primary and historical 95th-percentile thresholds, by partition and overall. |

## Source data

The study uses the standard recommendation logs from
[KuaiRand-27K](https://kuairand.com/). Download the following four files from
the dataset provider before running the notebook:

- `log_standard_4_08_to_4_21_27k_part1.csv`
- `log_standard_4_08_to_4_21_27k_part2.csv`
- `log_standard_4_22_to_5_08_27k_part1.csv`
- `log_standard_4_22_to_5_08_27k_part2.csv`

## Prediction task

Each complete window contains ten consecutive interactions from one user
within the same UTC clock hour and chronological partition. A prediction
example consists of eight input windows followed by one target window.

The primary HIE threshold is the user's historical mean interaction intensity
plus 1.5 sample standard deviations. It is calculated from at least 100
interactions with timestamps strictly earlier than the start of the target
window. A target receives a positive label when at least one of its ten
interactions exceeds this threshold.

## Running the main experiment

The notebook was organized for use in Google Colab with Google Drive.
Before running it, update the data and output paths to match your own storage.

1. Run Cells 1–7 to configure the experiment, read the source logs, construct
   chronological partitions and windows, build prediction sequences, and
   standardize the features using the training data. Record the experiment
   directory printed by Cell 1.
2. Run Cells 8–12 to define and train TIAT and the tabular baselines.
   The first Cell 13, immediately before P1, trains the TIAT ablation models.
3. In P1, set `TARGET_RUN` to the experiment directory printed by Cell 1.
   Run P1–P5 to prepare the saved data and models for the remaining steps.
   This block also supports resuming the experiment after a Colab restart.
4. Run the second Cell 13, immediately after P5. It loads completed ablation
   models and resumes or starts training for any models that are still needed.
   Run Cell 14 for the BST-style Transformer baseline.
5. Run Cells 15–17 to compute test metrics, paired user-level bootstrap
   comparisons, and ROC and precision–recall curves.

The main experiment records its configuration in `protocol.json` and software
versions in `environment.json` in the experiment directory. Model performance
is evaluated using the primary HIE threshold.

## Running the supplementary analyses

To reproduce the supplementary analyses, use the four source CSV files and
the saved preprocessing outputs from the same experiment. The required
outputs are `protocol.json`, `windows.parquet`, `sample_index_all.parquet`,
and the interaction files in `interactions_parts/`.

| Cell | Procedure |
|---|---|
| 18 | Set `R2_RUN` to the experiment directory and check the source files and preprocessing outputs. |
| 19 | Count exclusions by screening criterion and source file. |
| 20 | Compare eligible target windows, labeled ineligible windows, and windows with insufficient history for labeling. |
| 21 | Examine UTC hour boundaries, summarize intensity distributions, and compare the primary HIE labels with labels based on each user's historical 95th percentile. |
| 22 | Check that all six supplementary CSV files exist and generate the accompanying documentation. |

If the preprocessing outputs are already available, run Cells 18–22 directly.
These analyses do not require model retraining. The threshold comparison
measures changes in label assignment on the same eligible targets.

When the notebook runs, it writes the supplementary files to
`round2_audit_v1/` inside the experiment directory. The published copies of
the six CSV files are available directly on the main page of this repository.
