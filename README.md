[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm000792-blue)](https://doi.org/10.82901/nemar.nm000792)

# The data set of 20 subjects’ hemodynamic responses occurred by different visual merchandising types.

[![Paper DOI](https://img.shields.io/badge/Paper%20DOI-10.1371%2Fjournal.pone.0241578-blue)](https://doi.org/10.1371/journal.pone.0241578)

NEMAR copy of a public fNIRS data release, converted to BIDS-NIRS (BIDS 1.10, SNIRF). Please cite the original release.
## Dataset type: derivative
- dataset_description.json says DatasetType "derivative" because the release holds oxygenated haemoglobin (HbO) and deoxygenated haemoglobin (HbR) concentration changes, not measured light intensities. The values are those of the release, unchanged.
- The associated paper says: "Signals from the fNIRS device were used to calculate concentration changes of HbO and HbR (i.e., ΔCHbO(t) and ΔCHbR(t)) using the modified Beer-Lambert law (MBLL) as follows." Whether further processing steps described in the paper (for example filtering, detrending or motion correction) were applied to the released files is not stated by the source, unless noted elsewhere in this README. Source format as read by the converter: NIRS-KIT-style MATLAB structs.
## Original description (repository metadata, shortened)

This study investigated consumers' responses to fashion visual merchandising (VM) from a neuroscientific perspective. The brain activations of 20 subjects differently involved in fashion were recorded using functional near-infrared spectroscopy in response to three different fashion VM types.

## Source

- Repository: figshare (figshare_collection:5249930)
- Dataset DOI: https://doi.org/10.1371/journal.pone.0241578.s001 (https://plos.figshare.com/articles/dataset/13486061)
- Authors (from the source dataset description; the repository account list differs): Hyoung-Sukh Kim; Jin-Hwa Lee; So-Hyeon Yoo
- Publication year: 2020
- Licence stated by the source: CC-BY-4.0
- Associated paper: doi:10.1371/journal.pone.0241578 (Is consumer neural response to visual merchandising types different depending on their fashion involvement?)

## Source record title

`Name` in dataset_description.json is the title of the PLOS Figshare data record (version 1). The paper has its own title, given under "Paper and verification".

## At a glance

- **20 participants** (`sub-01`..`sub-20`), **20 SNIRF recordings** (`sub-01/nirs/`..`sub-20/nirs/`), **32 BIDS channels per recording** (`16` `NIRSCWHBO` + `16` `NIRSCWHBR` across 16 frontal source-detector pairs; 640 total channel rows across all 20 runs), **1.81 Hz** sampling frequency (DYNOT 232 CW-fNIRS, wavelengths 760 and 830 nm), total duration **3.426 h**.

## Contents of this copy

- Recordings converted: 20 of 20 selected (`Sub1.mat`..`Sub20.mat` NIRS-KIT MATLAB structs converted to BIDS SNIRF 1.1); subjects: 20; per-recording BIDS channel count: 32 channels (16 HbO `NIRSCWHBO` and 16 HbR `NIRSCWHBR`); sampling rate: 1.81 Hz; total duration: 3.426 h.
- Task: `task-visualmerchandising` — viewing three types of fashion visual merchandising (fact-based, corrected-processing and creative), as described in the paper. The label comes from the paper, not from the source files, which store no task name or event timestamps.
- Duration: the paper describes a 125-second session; the released recordings are longer (see `RecordingDuration` in each `*_nirs.json`). The released recordings last 604 to 626 seconds each (about 10 minutes). The source does not explain the difference.
- Signal type: processed haemoglobin concentration changes (`NIRSCWHBO`, `NIRSCWHBR`); `channels.tsv` units are `n/a` because the source structs do not declare an explicit unit string. The magnitudes are compatible with mM, but the source does not confirm this.

## Participants

- participants.tsv lists the 20 converted subjects. No per-subject demographic table was found in the release, so only participant_id is given.
- Paper text on participants (scope as stated in the paper, which may cover a subgroup or a larger sample than this release): "A total of twenty healthy subjects (all women in her age 20~39, ten in their 20s, ten in their 30s) participated in this experiment."

## Conversion

- NIRS-KIT-style MATLAB structs were written to SNIRF 1.1. Hemoglobin columns became processed channels (SNIRF dataType 99999 with dataTypeLabel HbO/HbR/HbT; BIDS types NIRSCWHBO/NIRSCWHBR, HbT as MISC); values are unchanged. The tables carry no probe pair list, so source/detector indices are the channel numbers of the export (S<k>_D<k>), not optode identities; no positions are stored (optodes n/a).
- Subject labels are `sub-01` to `sub-20`, one per participant.
- No signal was filtered, resampled, cropped or rescaled. The conversion was checked by re-reading every output SNIRF and comparing samples, time vector and channel list with the source file (all equal), and by counting events independently in the source.
- Notes from the readers: NIRS-KIT-style MATLAB struct (v5); fs from variable fs; source/detector indices are channel numbers; probe wavelengths [760.0, 830.0] nm from the struct field wavelength.

## Optode positions

- The converted recording files carry no optode positions. Probe layouts or positions kept in other files of the release (for example probeInfo.mat or layout files) are not converted; optodes.tsv lists the optodes with n/a coordinates.
- Census position class: (e) none.

## Events

- 0 events over all runs.
- The converted files carry no events. The MATLAB structs contain no stimulus timing; the three visual-merchandising conditions are described only in the paper.

## Known gaps

- Condition timing: the release gives no stimulus onsets or condition order, so the paper's comparison of the three merchandising types cannot be repeated from these files alone.
- Fashion involvement: the release does not say which participants belong to the high- or low-involvement group described in the paper.
- Infinite values: `sub-13` holds 6 infinite samples, copied unchanged from the source file `Sub13.mat`. They are in the last three time points: channels `S3_D3 hbo` and `S3_D3 hbr` at samples 1131 and 1132 of 1133, and `S5_D5 hbo` and `S5_D5 hbr` at sample 1133. Crop or replace them before filtering. The other 19 recordings hold only finite values.
- Amplitude outlier: the quality check in `code/qc/` flags `sub-13` because its typical signal standard deviation is much higher than in the other recordings (robust z = 5.22). All 20 recordings share the same channel layout.
- First author's name: the data record gives "Hyoung-Sukh Kim" and the paper gives "Hyoung Suk Kim". `Authors` follows the data record.
- Source file: PLOS figshare item 13486061 (https://plos.figshare.com/articles/dataset/13486061, CC BY 4.0), the S1 data file of the paper; SourceDatasets gives this URL.

## Source data, code and quality checks

- Original source files: this copy ships no `sourcedata/`. The 20 MATLAB files are available from https://plos.figshare.com/articles/dataset/13486061; the article, its figures and its summary tables are available from PLOS.
- `code/`: conversion scripts, configuration inputs, `run.sh`, `code/processing/` (`config.py`, `fnirs_pipeline.py`), `code/qc/` (`channels.json`, `recordings.tsv`, `units.json`), `code/paper_match/` (`MATCH.md`, `match.json`), and `code/review/` verification reports.
- `derivatives/neuralreport/`: automated quality-control summary (`dataset_description.json`, `README.md`, `report.html`, `summary.json`).

## Directory layout

- `dataset_description.json`, `README`, `CHANGES`, `LICENSE`, `participants.tsv`, `participants.json`
- `sub-01/nirs/` .. `sub-20/nirs/`: 20 participant directories, each containing `*_task-visualmerchandising_nirs.snirf`, `*_task-visualmerchandising_nirs.json`, `*_task-visualmerchandising_channels.tsv` (32 channels at 1.81 Hz), `*_optodes.tsv`, and `*_coordsystem.json`
- `derivatives/neuralreport/`: `dataset_description.json`, `README.md`, `report.html`, `summary.json`
- `code/`: conversion, processing, paper-match, and QC scripts/reports

## Paper and verification

- Paper: Hyoung Suk Kim (first author) (2020). Is consumer neural response to visual merchandising types different depending on their fashion involvement?. PLoS ONE. https://doi.org/10.1371/journal.pone.0241578
- Association with this dataset: confirmed (data statement: S1 Dataset (PLOS supporting information, figshare collection 5249930) = recorded fNIRS data of the 20 subjects / deposit ReferencesAndLinks https://doi.org/10.1371/journal.pone.0241578; N: 20 healthy women / deposit 20 sub-* folders, 20 recordings; task: viewing three fashion visual-merchandising types (fact-based, corrected-processing, creative); device: DYNOT 232 CW-fNIRS, 1.81 Hz, 16 channels on the frontal cortex / deposit 1.81 Hz; 16 pairs; wavelengths 760/830 from the struct; authors: Hyoung Suk Kim, Jin-Hwa Lee, So-Hyeon Yoo / deposit Authors: Hyoung-Sukh Kim; Jin-Hwa Lee; So-Hyeon Yoo).
- The paper-to-dataset comparison is in `code/paper_match/MATCH.md`. It was made on an earlier version, when the task label was still `unknown`.
- Ethics (paper): "The experiment was conducted upon the approval of the University Institutional Review Board, Pusan National University." (doi:10.1371/journal.pone.0241578, page 5, paragraph 32); consent: "Written consent was obtained from all subjects prior to starting.".
## SNIRF container notes
- Optode positions are stored as NaN in the SNIRF probe: the conversion kept only positions stored inside the original recording files, and these carried none (earlier versions of these files held zeros, which are not positions). Positions kept elsewhere in the original release (for example probe or layout files) may still be recovered.
- All 20 files open with `mne.io.read_raw_snirf` (MNE-Python 1.13.2) and pass the pysnirf2 validator; the data arrays are identical to the previous version.
