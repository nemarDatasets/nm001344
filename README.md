[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001344-blue)](https://doi.org/10.82901/nemar.nm001344)

# MultiModal Vigilance dataset

This NEMAR copy contains the EEG/EOG subset of the MultiModal Vigilance dataset used for the RSVP and SSVEP tasks: raw continuous EEG and EOG of 18 participants in four sessions each (two RSVP, two SSVEP), 144 recordings. The title above is the published title of the source record (Science Data Bank, https://doi.org/10.57760/sciencedb.ai.00010 , version V3).

## What this dataset is

Raw continuous EEG and EOG (Neuroscan SynAmps2, 1000 Hz) from 18 healthy adults, each recorded in four sessions on four days while performing long brain-computer interface (BCI) tasks used to study vigilance: two sessions of a rapid serial visual presentation (RSVP) target-image retrieval task and two sessions of a steady-state visual evoked potential (SSVEP) cursor-control task. This dataset holds the EEG and EOG part only. The source record's other modalities (ECG, EDA, PPG, EMG, eye tracking) and its processed data are not included. The recordings are raw: no filtering, re-referencing, resampling or epoching was applied.

## Source

- Source title: MultiModal Vigilance dataset
- Source record: Wei, Wei; Kangning Wang; Qiu, Shuang; Huiguang He (2024). Science Data Bank, version V3, https://doi.org/10.57760/sciencedb.ai.00010 , https://www.scidb.cn/en/detail?dataSetId=270bcdeaab0c48adb8eee700479daafd&version=V3
- Licence of the source record: Creative Commons Attribution 4.0 International. This dataset is distributed under the same licence (`CC-BY-4.0`).
- Publication: Wei, W., Wang, K., Qiu, S., & He, H. (2024). A MultiModal Vigilance (MMV) dataset during RSVP and SSVEP brain-computer interface tasks. Scientific Data. https://doi.org/10.1038/s41597-024-03729-8 . Its Data Records section and reference list cite the source record (doi:10.57760/sciencedb.ai.00010).

## What was converted and what was left out

The publication describes the record's four directories (Raw Data, Preprocessed Data, Trial Data, Feature Data), each with one folder per subject and session.
- Converted: the raw EEG/EOG files of the Raw Data directory (Neuroscan `.cnt`, file mark `eegeog`), one BIDS recording per subject, session and block: 144 recordings. They were converted to BrainVision files (32-bit float samples in µV, 1000 Hz) without filtering, re-referencing or resampling; identifying header fields were not carried over.
- Left out: the raw eye-tracking files (`.edf`, file mark `eye`), the raw biosignal files (`.mat`, file mark `bio`: ECG, EDA, PPG, EMG), and the Preprocessed Data, Trial Data and Feature Data directories and the record's code. They remain available in the source record.

## Participants, sessions and recordings

- Participants: 18. The publication states that eighteen voluntary participants were recruited; the record holds data for subject-01 to subject-18, labelled `sub-01` to `sub-18` here. `participants.tsv` lists the labels only; per-participant demographics were not included because they could not be checked against a source table. The publication reports for the group: twelve males and six females, ages 24.00 ± 2.54 years, all right-handed.
- Sessions: `ses-01` to `ses-04`, the four experimental sessions of the source (one per day). Each participant has two RSVP sessions and two SSVEP sessions; which session numbers hold which task differs between participants, as in the source.
- Runs: `run-01` and `run-02` are the source's blocks 01 and 02: a short calibration block (about 3 to 7 minutes) and, after a 3-minute rest, the long vigilance block (about 113 to 126 minutes for RSVP, 91 to 93 minutes for SSVEP).
- Recordings: 144 continuous recordings (18 participants x 4 sessions x 2 blocks), 131.26 h in total, measured from the file headers.
- Task labels: `rsvp` (street-scene images at 10 Hz, about 4% targets containing pedestrians; the participant presses the space bar for targets) and `ssvep` (four flickering targets at 8, 9, 10 and 11 Hz controlling a cursor, decoded online).
- Events: `events.tsv` lists the trigger codes recorded in the files, with the meanings given in the publication and in `events.json`: 1 target image, 2 non-target image, 3 button press (RSVP), 9 start of each SSVEP trial/segment.

## Channels

- RSVP sessions (reference near Cz): 66 channels, 64 typed `EEG` (62 scalp electrodes of the 10-20 system plus the mastoids `M1` and `M2`) and 2 typed `EOG` (`HEO`, `VEO`).
- SSVEP sessions (reference at the left mastoid M1, which is therefore not stored): 65 channels, 63 typed `EEG` (62 scalp electrodes plus `M2`) and 2 typed `EOG`.
- The publication describes horizontal and vertical EOG recorded from 4 electrodes; in the files they are stored as the two channels `HEO` and `VEO`. Ground was at AFz.

## Other content

- `derivatives/neuralreport/`: an automated signal-quality summary (HTML report and JSON summary) computed by NEMAR from the converted recordings. It is not part of the source record.

## Ethics

`EthicsApprovals` quotes the publication (Methods, Participants): "The experiment was carried out according to the Declaration of Helsinki. The ethical committee of the Institute of Automation, Chinese Academy of Sciences (institution number: EC-20230427-1014) approved this study, approved number: IA21-2203-18. All participants were asked to sign the informed consent before the experiments. These participants were identified only by their aliases “subject-01” through “subject-18”."

## Citation

Please cite the source record (Wei, Wang, Qiu & He, 2024, "MultiModal Vigilance dataset", Science Data Bank, https://doi.org/10.57760/sciencedb.ai.00010 , version V3) and the publication (https://doi.org/10.1038/s41597-024-03729-8).
