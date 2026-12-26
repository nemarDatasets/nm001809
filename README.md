[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001809-blue)](https://doi.org/10.82901/nemar.nm001809)

# Test-retest of wireless dry-electrode EEG during a dynamic psychomotor virtual reality task.

This BIDS dataset contains EEG recorded with a wireless dry-electrode system from 10 participants during a dynamic psychomotor virtual reality (VR) task. Each participant was recorded at two visits, 24 hours apart (test and retest), so the data can be used to assess the test-retest reliability of dry-electrode EEG in an ecologically valid setting. It contains 60 recordings in total, 6 per participant, and no new data were collected for this release.

The data were originally released on Mendeley Data (https://data.mendeley.com/datasets/c3sw32zn4m/1, DOI 10.17632/c3sw32zn4m, version 1) and are described in the associated publication (https://doi.org/10.1002/brb3.70448; https://pmc.ncbi.nlm.nih.gov/articles/PMC12034225/). This release reformats the original files to BIDS, version 1.0.4.

## Contents at a glance

- **Participants:** 10 (`sub-01` to `sub-10`), with no demographic values released (`participants.tsv` holds `n/a`).
- **Sessions:** 20 in total (2 per participant: `ses-visit1` (test) and `ses-visit2` (retest, 24 h later)).
- **Tasks per session:** `restpre`, `vrboxing`, `restpost`.
- **Recordings:** 60 (6 per participant), about 4.43 hours in total.
- **Channels:** 8 per recording (`7` EEG + `1` `Trigger`): `36` recordings use `LE` reference (`EEG Pz  -LE`, `EEG F4-LE`, `EEG C4-LE`, `EEG P4-LE`, `EEG P3-LE`, `EEG C3-LE`, `EEG F3-LE`) and `24` recordings use `Pz` reference (`EEG LE-Pz`, `EEG F4-Pz`, `EEG C4-Pz`, `EEG P4-Pz`, `EEG P3-Pz`, `EEG C3-Pz`, `EEG F3-Pz`).
- **Sampling rate:** 300 Hz.
- **Filtering:** the archived signals were already pre-filtered at 1 Hz high-pass and 50 Hz low-pass by the DSI-7 system, before release.
- **Equipment:** Wearable Sensing DSI-7 wireless dry-electrode EEG system.

## Mapping from the source files

The source archive names each recording with a block code and a participant code, for example `p1b1filtered`. The block codes mean the following, per the source description:

| Source folder | Source code (filename token) | BIDS session | BIDS task | Condition |
|---|---|---|---|---|
| Baseline | `b1` | `ses-visit1` | `restpre` | Resting baseline before the VR task (Visit 1, test) |
| Test | `t1` | `ses-visit1` | `vrboxing` | VR boxing focus-ball task (Visit 1, test) |
| Baseline | `b2` | `ses-visit1` | `restpost` | Resting period after the VR task (Visit 1, test) |
| Baseline | `b3` | `ses-visit2` | `restpre` | Resting baseline before the VR task (Visit 2, retest, 24 h later) |
| Test | `t2` | `ses-visit2` | `vrboxing` | VR boxing focus-ball task (Visit 2, retest) |
| Baseline | `b4` | `ses-visit2` | `restpost` | Resting period after the VR task (Visit 2, retest) |

The participant number in each source filename (`p<N>`) becomes the BIDS subject (`sub-<NN>`). The source tokens for `sub-05` carry an extra trailing digit (for example `p5b12filtered`); these were read as block `b1`, and the same rule was applied to all of its files.

The layout is `sub-<NN>/ses-visit<N>/eeg/sub-<NN>_ses-visit<N>_task-<task>_eeg.edf`, with a matching `_eeg.json` and `_channels.tsv`. Each `sub-<NN>/sub-<NN>_scans.tsv` lists that participant's six recordings.

## What the events and timing are

There are no `*_events.tsv` files in this dataset, and no event markers were invented.

- **Rest recordings** (`restpre`, `restpost`) are the seated, eyes-open rest periods recorded before and after the VR exposure. Their duration is about 62 to 70 seconds.
- **Task recordings** (`vrboxing`) are continuous recordings over the whole VR protocol. The protocol was three 3-minute focus-ball rounds with 1-minute rests between rounds, about 11 minutes in total. Recording durations range from about 658 to 840 seconds.
- **Trigger channel:** each recording has a `Trigger` channel listed in `channels.tsv`. This release does not document what it contains. Its content was not checked for this release, so do not treat it as a marker for the rounds or rest periods without checking the signal yourself.

Timing within a task recording (for example, the round boundaries) is not provided as annotations. Derive it from the signal if you need it.

## Ethics and consent

Ethical approval was granted by the St Mary's University Ethics Committee (SMU_ETHICS_2023-24_494), in accordance with the ethical standards established in the Declaration of Helsinki. The publication states that informed written consent was provided by all participants. The approval statement is also recorded in `dataset_description.json` under `EthicsApprovals`.

## Directory layout

```
.
├── CHANGES
├── LICENSE
├── README
├── dataset_description.json
├── participants.tsv
├── participants.json
├── sub-01/ ... sub-10/
│   ├── sub-<NN>_scans.tsv
│   ├── ses-visit1/eeg/
│   │   ├── sub-<NN>_ses-visit1_task-restpre_{eeg.edf,eeg.json,channels.tsv}
│   │   ├── sub-<NN>_ses-visit1_task-vrboxing_{eeg.edf,eeg.json,channels.tsv}
│   │   └── sub-<NN>_ses-visit1_task-restpost_{eeg.edf,eeg.json,channels.tsv}
│   └── ses-visit2/eeg/
│       └── (same three tasks as ses-visit1)
└── derivatives/neuralreport/   (README.md, dataset_description.json, report.html, summary.json)
```

## Notes on the sidecars

- Each `_eeg.json` sets `TaskName` (`restpre`, `vrboxing` or `restpost`), `TaskDescription`, `Manufacturer` (Wearable Sensing), `ManufacturersModelName` (DSI-7), `SamplingFrequency` (300 Hz), `EEGReference` (`LE` for the 36 `-LE` recordings and `Pz` for the 24 `-Pz` recordings), and `SoftwareFilters` (the 1 to 50 Hz pre-filtering described above).
- Channel units are µV for the EEG channels. The `Trigger` channel has no unit.
- `RecordingDuration` in each sidecar is the length of that recording.
