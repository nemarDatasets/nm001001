[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001001-blue)](https://doi.org/10.82901/nemar.nm001001)

# Criteria for defining interictal epileptiform discharges in EEG: a clinical validation study

## What this dataset is

This BIDS dataset contains 100 anonymized routine clinical scalp EEG excerpts (11.0-14.0 s each, 500 Hz, 20-26 channels) from 100 patients (`sub-01` through `sub-100`), released on Dryad as supplementary data for Kural et al. (2020, *Neurology*). The recordings were used by seven clinical neurophysiologists to validate the six sensor-space criteria of the International Federation of Clinical Neurophysiology (IFCN) and a source-space method for identifying interictal epileptiform discharges (IEDs).

## Source and license

- Source record: https://doi.org/10.5061/dryad.xsj3tx99w (Dryad, `doi:10.5061/dryad.xsj3tx99w`)
- License on the source record: CC0-1.0
- Primary publication: Kural MA, Duez L, Sejer Hansen V, Larsson PG, Rampp S, Schulz R, Tankisi H, Wennberg R, Bibby BM, Scherg M, Beniczky S. *Criteria for defining interictal epileptiform discharges in EEG: a clinical validation study.* Neurology (2020), https://doi.org/10.1212/WNL.0000000000009439 (PMC7526669)

## Contents

- Participants: 100 (`sub-01` through `sub-100`).
- Recordings: 100 continuous scalp EEG BrainVision recordings (`sub-<NN>/eeg/sub-<NN>_task-clinical_eeg.{vhdr,vmrk,eeg}`), 1 per participant, 11.00-14.00 s each (0.351 h total).
- Sampling rate: 500 Hz (`PowerLineFrequency`: 50 Hz; sidecar `Manufacturer`: Brain Products).
- Channels: 26 channels (25 scalp `EEG` + 1 `ECG` channel `P EKG`) in 97 recordings and 20 channels (19 scalp `EEG` + 1 `ECG` channel `P EKG`) in 3 recordings (2,482 `EEG` + 100 `ECG` = 2,582 channels total, units `uV`, standard 10-20 / IFCN inferior temporal scalp labels `E FP1-Ref`, `E FP2-Ref`, etc.).
- Events: 100 `*_events.tsv` files preserving EDF annotation markers (predominantly `Marker: Annotation` and `Marker: Review Progress`).

## Conversion

The 100 source EDF files from Dryad were converted to BrainVision format using MNE-BIDS 0.20.0 without altering signal values or sampling rate (500 Hz, units `uV`), and organized under BIDS scalp `eeg/` (`task-clinical`). EDF annotations were exported to `*_events.tsv` and BrainVision `.vmrk` markers verbatim. Channels exhibiting held or clipped rail samples were flagged `status = bad` in `*_channels.tsv` with quantitative `status_description` entries.

## Known limitations

- 3D electrode coordinates and recording reference (`EEGReference`) were not provided in the source EDF files, so `EEGReference` is recorded as `n/a` and no `*_electrodes.tsv` or `*_coordsystem.json` files are included.
- Participant demographics (`age`, `sex`, `hand`, `weight`, `height` in `participants.tsv`) are `n/a` (not included in the Dryad release).
- Per-recording clinical diagnosis and expert rater scores are described in the published article and Dryad metadata rather than in BIDS tables.

## Ethics

> The regional ethics committee reviewed and cleared this project, in which only deidentified patient data were collected. According to Danish regulations, this study did not need written informed consent from the patients because it involved a retrospective analysis of anonymized data. The study was registered in ClinicalTrials.gov (Unique Protocol ID: CIED; identifier: NCT03533374).

Source: Kural et al. (2020), *Neurology*, https://doi.org/10.1212/WNL.0000000000009439 (Europe PMC PMC7526669, section "Standard protocol approvals, registrations, and patient consents").

## Citation and contact

Mustafa Aykut Kural, Lene Duez, Vibeke Sejer Hansen, Pål Gunnar Larsson, Stefan Rampp, Reinhard Schulz, Hatice Tankisi, Richard Wennberg, Bo Bibby, Michael Scherg, Sandor Beniczky. "Criteria for defining interictal epileptiform discharges in EEG: a clinical validation study". Dryad, https://doi.org/10.5061/dryad.xsj3tx99w, and *Neurology* (2020), https://doi.org/10.1212/WNL.0000000000009439.

Software references:
- Appelhoff et al. (2019), MNE-BIDS, *Journal of Open Source Software* 4:1896, https://doi.org/10.21105/joss.01896
- Pernet et al. (2019), EEG-BIDS, *Scientific Data* 6:103, https://doi.org/10.1038/s41597-019-0104-8

## At a glance

- 100 participant(s); 100 scalp EEG BrainVision recording(s); 500 Hz; 20-26 channels (19-25 EEG + 1 ECG); task(s): clinical (conversion is signal-identical; details in Conversion above).
