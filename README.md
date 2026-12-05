[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001121-blue)](https://doi.org/10.82901/nemar.nm001121)

# A dataset of neonatal EEG recordings with seizures annotations

## What this dataset is

BIDS (raw) EEG dataset: A dataset of neonatal EEG recordings with seizures annotations. This deposit contains 79 participant(s); 79 EEG recording(s); task(s): neonatalicu. Source record: https://zenodo.org/records/4940267.
Multi-channel EEG from 79 term neonates admitted to the neonatal intensive care unit of Helsinki University Hospital (median recording
duration 74 minutes), visually annotated for seizures by three independent experts. 111.9 h of EEG in total.


## Citation and contact

Nathan Stevenson, Karoliina Tapani, Leena Lauronen, Sampsa Vanhatalo. "A dataset of neonatal EEG recordings with seizures annotations". https://zenodo.org/records/4940267. This deposit is a signal-identical BIDS conversion of that release.

## Source
Upstream release: Stevenson et al., "A dataset of neonatal EEG recordings with seizures annotations", Zenodo version 4 (latest, record 4940267), https://doi.org/10.5281/zenodo.4940267 (CC-BY-4.0).
Data descriptor: https://doi.org/10.1038/sdata.2019.39

## What was converted
- `eeg<ID>.edf` are copied unmodified (no filtering, no resampling) to `sub-<ID>/eeg/`; only the EDF header date, patient and recording fields were anonymised.
  All channels are EEG.
- The three annotation matrices (`annotations_2017_A_fixed.csv`, `annotations_2017_B.csv`, `annotations_2017_C.csv`; one column per recording, one row per second,
  1 = seizure) are converted to `events.tsv` as runs of consecutive seizure seconds (`annotator` = A, B or C). Annotation rows beyond the end of a recording are not
  converted (0 seizure-marked samples across all annotators lie outside the recorded durations).
- `clinical_information.csv` becomes `participants.tsv` (values kept as given upstream, which are banded).

## What was left out
`annotations_2017.mat`, `Ethics_approval.pdf` (a scanned document), and the CSV annotation matrices themselves (converted to events.tsv).

## Conversion

Packaged as BIDS EEG (`DatasetType`: `raw`) with BIDS sidecars without altering the underlying signal values. Sidecar sampling frequency: 256.0 Hz.

## Licence and ethics status (2026-12-05)

- Licence recorded for this deposit: CC-BY-4.0 (matching the open licence stated by the source record).
- Ethics approvals recorded in dataset_description.json: Permission to publicly release the de-identified EEG recordings was received from the local ethics committee of the Children’s Hospital, Helsinki University Hospital, Finland. (europepmc:PMC6400100 (doi:10.1038/sdata.2019.39)).

## At a glance

- 79 participant(s); 79 EEG recording(s); task(s): neonatalicu; device (sidecar): n/a; sampling 256.0 Hz (conversion is signal-identical; details in Conversion above).
