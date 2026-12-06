[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001222-blue)](https://doi.org/10.82901/nemar.nm001222)

# Blocked vs. Interleaved: How range contexts modulate time perception and its EEG signatures

Raw BIDS BrainVision EEG dataset of 27 participants (`sub-001`..`sub-027`) performing Blocked Reproduction (`BR`) and Interleaved Reproduction (`IR`) temporal reproduction tasks, curated from https://doi.gin.g-node.org/10.12751/g-node.89s154 (doi:10.12751/g-node.89s154) and described in Baykan, Zhu, Zinchenko, & Shi (2024, doi:10.1111/psyp.14585).

## Study and Cohort Summary
- **Authors**: Cemre Baykan, Xiuna Zhu, Artyom Zinchenko, Zhuanghua Shi.
- **Participants (`participants.tsv`)**: 27 adults (13 female, 14 male; ages 21-37 years, mean 26.04 years). Note that upstream GIN `participants.tsv` records `sub-010` as age `37` (yielding range 21-37, mean 26.04), whereas the published article reports "21 to 36 years old (mean age 26.2 years)".
- **Total duration**: 50.329039 hours (181,184.540 s across 27 continuous recordings; min 102.58 min, max 133.32 min).

## Acquisition, Montage, and Hardware Filters
- **Channels**: 64 recorded Brain Products channels (`63` scalp EEG channels + `1` `VEOG` channel at ch 32, typed `EOG`), sampled at 1000.0 Hz with online reference at `FCz` (per `doi:10.1111/psyp.14585` Section 2.3; `FCz` is absent from the 64 recorded channels).
- **Hardware filtering discrepancy note**: Upstream BrainVision `.vhdr` headers record `Low Cutoff [s]: 10` (~0.015915 Hz), `High Cutoff: 1000 Hz`, and `Software Filters: Disabled` (exported into `*_channels.tsv` `low_cutoff`/`high_cutoff`), whereas the published methods describe online bandpass filtering of DC-250 Hz.
- **De-identification and hygiene**: BrainVision `.eeg` signal payloads are preserved losslessly (`DatasetType: raw`). `New Segment` timestamps in `.vmrk` were stripped, `acq_time` in `*_scans.tsv` was set to `n/a`, UTF-8 BOMs were removed from all TSV tables, and root `task-TemporalReproduction_events.json` defines all 56 event keys with `duration` units in seconds (`s`).
- **Upstream exclusions**: Non-BIDS R/Rmd analysis scripts, summary CSV tables, and PNG figures under upstream `derivatives/` were omitted.

## Ethics and Licence
- **License**: `CC0-1.0` (matching the Creative Commons CC0 1.0 Public Domain Dedication on GIN/DataCite).
- **Ethics approvals** (from `doi:10.1111/psyp.14585`, Section 2.1): All participants signed informed consent forms before the experiment and received 9 Euros per hour or course credit for their participation. The study was approved by the Ethics Board of the Department of Psychology at LMU Munich.

## Derivatives
- `derivatives/neuralreport/`: Sanitized NeuralReport QC suite (`report.html`, `summary.json`, `dataset_description.json`, `README.md`), confirming `qc_passed=true`, `recording_hours=50.329039`, and `bad_channel_fraction=0.0`.
