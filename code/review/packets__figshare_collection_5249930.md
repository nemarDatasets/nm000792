# Review packet: figshare_collection_5249930

- cid: figshare_collection:5249930 | family: table | census format: generic:mat | device: unknown | licence: unknown | census hours 3.43 | census participants 20
- BIDS tree: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/work/figshare_collection_5249930/bids
- converter snapshot: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/code/c23d9f42a1/scripts/fnirs_bids (commit c23d9f42a1)
- dataset config: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/code/c23d9f42a1/scripts/fnirs_bids/configs/figshare_collection_5249930.json

## Gate report
```json
{
 "id": "figshare_collection_5249930",
 "validator": {
  "rc": 0,
  "errors": 0,
  "warnings": 601,
  "codes": {
   "warning:SIDECAR_KEY_RECOMMENDED": 400,
   "warning:JSON_KEY_RECOMMENDED": 181,
   "warning:EVENTS_TSV_MISSING": 20
  },
  "schema": "1.2.7",
  "validator": null
 },
 "roundtrip": {
  "n": 20,
  "ok": 20,
  "data_exact": 20,
  "n_times_ok": 20,
  "time_equal": 20,
  "mne_ok": 20
 },
 "events": {
  "expected": 0,
  "tsv": 0,
  "src_stim_rows": 0,
  "duplicate_rows": 0,
  "placeholder_rows": 0,
  "from_source_events_tsv": 0
 },
 "warnings": [
  "task label unknown"
 ],
 "privacy": {
  "n_files": 105,
  "findings": 0,
  "kinds": {},
  "tokens_checked": 0
 },
 "files": 105,
 "bytes": 8117855,
 "subjects": 20,
 "hours": 3.426,
 "verdict": "GATE_OK",
 "reasons": []
}
```
## Conversion report summary
- selected format table; formats seen {'table': 20, 'duplicates_by_fingerprint': 0}; selected 20; ok 20; fail 0; subjects 20 (census measured 20); hours 3.426; subject rules {'auto:census': 20}
- errors: 0
- first and last recordings (of 20):
  - {"bids": "sub-01/nirs/sub-01_task-unknown_nirs.snirf", "n_times_src": 1115, "n_times_out": 1115, "n_ch_src": 32, "data_exact": true, "time_equal": true, "events_src": 0, "events_tsv": 0, "events_from": "reader_stim", "fs": 1.81, "duration_s": 616.022, "pos_dim": 0, "mne_ok": true, "notes": ["probe wavelengths [760.0, 830.0] nm from the struct field wavelength", "NIRS-KIT-style MATLAB struct (v5); fs from variable fs; source/detector indices are channel numbers"], "types": {"NIRSCWHBO": 16, "NIRSCWHBR": 16}}
  - {"bids": "sub-10/nirs/sub-10_task-unknown_nirs.snirf", "n_times_src": 1112, "n_times_out": 1112, "n_ch_src": 32, "data_exact": true, "time_equal": true, "events_src": 0, "events_tsv": 0, "events_from": "reader_stim", "fs": 1.81, "duration_s": 614.365, "pos_dim": 0, "mne_ok": true, "notes": ["probe wavelengths [760.0, 830.0] nm from the struct field wavelength", "NIRS-KIT-style MATLAB struct (v5); fs from variable fs; source/detector indices are channel numbers"], "types": {"NIRSCWHBO": 16, "NIRSCWHBR": 16}}
  - {"bids": "sub-11/nirs/sub-11_task-unknown_nirs.snirf", "n_times_src": 1109, "n_times_out": 1109, "n_ch_src": 32, "data_exact": true, "time_equal": true, "events_src": 0, "events_tsv": 0, "events_from": "reader_stim", "fs": 1.81, "duration_s": 612.707, "pos_dim": 0, "mne_ok": true, "notes": ["probe wavelengths [760.0, 830.0] nm from the struct field wavelength", "NIRS-KIT-style MATLAB struct (v5); fs from variable fs; source/detector indices are channel numbers"], "types": {"NIRSCWHBO": 16, "NIRSCWHBR": 16}}
  - {"bids": "sub-08/nirs/sub-08_task-unknown_nirs.snirf", "n_times_src": 1131, "n_times_out": 1131, "n_ch_src": 32, "data_exact": true, "time_equal": true, "events_src": 0, "events_tsv": 0, "events_from": "reader_stim", "fs": 1.81, "duration_s": 624.862, "pos_dim": 0, "mne_ok": true, "notes": ["probe wavelengths [760.0, 830.0] nm from the struct field wavelength", "NIRS-KIT-style MATLAB struct (v5); fs from variable fs; source/detector indices are channel numbers"], "types": {"NIRSCWHBO": 16, "NIRSCWHBR": 16}}
  - {"bids": "sub-09/nirs/sub-09_task-unknown_nirs.snirf", "n_times_src": 1093, "n_times_out": 1093, "n_ch_src": 32, "data_exact": true, "time_equal": true, "events_src": 0, "events_tsv": 0, "events_from": "reader_stim", "fs": 1.81, "duration_s": 603.867, "pos_dim": 0, "mne_ok": true, "notes": ["probe wavelengths [760.0, 830.0] nm from the struct field wavelength", "NIRS-KIT-style MATLAB struct (v5); fs from variable fs; source/detector indices are channel numbers"], "types": {"NIRSCWHBO": 16, "NIRSCWHBR": 16}}
- aggregates over recordings: {'data_exact': 20, 'time_equal': 20, 'mne_ok': 20, 'optodes_differ_from_first_run': 0, 'pos_dim_0': 20, 'events_from_reader_stim': 20}

## Tree (top level + first subject; tree total 105 files)
- README
- code
- dataset_description.json
- participants.json
- participants.tsv
- sub-01
- sub-02
- sub-03
- sub-04
- sub-05
- sub-06
- sub-07
- sub-08
- sub-09
- sub-10
- sub-11
- sub-12
- sub-13
- sub-14
- sub-15
- sub-16
- sub-17
- sub-18
- sub-19
- sub-20

## dataset_description.json
```
{
  "Name": "Is consumer neural response to visual merchandising types different depending on their fashion involvement? (fNIRS)",
  "BIDSVersion": "1.10.0",
  "DatasetType": "raw",
  "License": "CC-BY-4.0",
  "Authors": [
    "Hyoung-Sukh Kim",
    "Jin-Hwa Lee",
    "So-Hyeon Yoo"
  ],
  "ReferencesAndLinks": [
    "https://doi.org/10.1371/journal.pone.0241578"
  ],
  "GeneratedBy": [
    {
      "Name": "fnirs_bids converter (ieeg-discovery-agent, scripts/fnirs_bids)",
      "Version": "c23d9f42a1",
      "CodeURL": "https://github.com/bruAristimunha/ieeg-discovery-agent/tree/fnirs-bids/scripts/fnirs_bids",
      "Description": "Conversion of the public release to BIDS-NIRS for a private NEMAR copy"
    }
  ],
  "SourceDatasets": [
    {
      "DOI": "doi:10.1371/journal.pone.0241578"
    }
  ],
  "HowToAcknowledge": "Please cite the original data release and the associated paper (doi:10.1371/journal.pone.0241578)."
}

```
## participants.tsv
```
participant_id
sub-01
sub-02
sub-03
sub-04
sub-05
sub-06
sub-07
sub-08
sub-09
sub-10
sub-11
sub-12
sub-13
sub-14
sub-15
sub-16
sub-17
sub-18
sub-19
sub-20

```
## participants.json
```
{
  "participant_id": {
    "Description": "BIDS subject label (source code kept when it is a plain code; otherwise replaced by p### to avoid identifying names)"
  }
}

```
## README
```
# Is consumer neural response to visual merchandising types different depending on their fashion involvement? (fNIRS)

Private NEMAR copy of a public fNIRS data release, converted to BIDS-NIRS (BIDS 1.10, SNIRF). It is not for publication by this deposit; please obtain and cite the original release.

## Original description (repository metadata, shortened)

This study investigated consumers' responses to fashion visual merchandising (VM) from a neuroscientific perspective. The brain activations of 20 subjects differently involved in fashion were recorded using functional near-infrared spectroscopy in response to three different fashion VM types. [...]

## Source

- Repository: figshare (figshare_collection:5249930)
- Dataset DOI: https://doi.org/10.1371/journal.pone.0241578
- Authors (from the source dataset description; the repository account list differs): Hyoung-Sukh Kim; Jin-Hwa Lee; So-Hyeon Yoo
- Publication year: 2020
- Licence stated by the source: CC-BY-4.0
- Associated paper: doi:10.1371/journal.pone.0241578 (Is consumer neural response to visual merchandising types different depending on their fashion involvement?) [dataset config (reviewed)]

## Contents of this copy

- Recordings converted: 20 of 20 selected (table files in the release); subjects: 20; total duration: 3.426 h.
- fNIRS recording files found by the census, by format: {'table': 20}. Only the table files were converted.
- Other files in the release, not converted (file type: count, from the census inventory): {'mat': 20, 'tif': 7, 'xls': 3}. They stay available from the source repository.
- Figure TIFFs (pone.0241578.g001-g007) and result tables Table 1-3 (.xls) are paper material, not recordings.
- Tasks (BIDS task labels): unknown.
- Signal type (census): Hb concentration (table names/headers).
- BIDS channel types in the converted files (channel count over all runs): {'NIRSCWHBO': 320, 'NIRSCWHBR': 320}. channels.tsv units are n/a unless the SNIRF file states a dataUnit.

## Participants

- participants.tsv lists the 20 converted subjects. No per-subject demographic table was found in the release, so only participant_id is given.
- Paper text on participants (scope as stated in the paper, which may cover a subgroup or a larger sample than this release): "A total of twenty healthy subjects (all women in her age 20~39, ten in their 20s, ten in their 30s) participated in this experiment."

## Conversion

- NIRS-KIT-style MATLAB structs were written to SNIRF 1.1. Hemoglobin columns became processed channels (SNIRF dataType 99999 with dataTypeLabel HbO/HbR/HbT; BIDS types NIRSCWHBO/NIRSCWHBR, HbT as MISC); values are unchanged. The tables carry no probe pair list, so source/detector indices are the channel numbers of the export (S<k>_D<k>), not optode identities; no positions are stored (optodes n/a).
- Subject labels: plain source codes are kept; other source codes (names, initials, dates in folder names) are replaced by p###. The source-file -> BIDS mapping is kept by the depositor and not included.
- No signal was filtered, resampled, cropped or rescaled. The conversion was checked by re-reading every output SNIRF and comparing samples, time vector and channel list with the source file (all equal), and by counting events independently in the source.
- 20 of 20 converted files open with mne.io.read_raw_snirf (MNE-Python).
- Original files are not included under sourcedata/ in this copy (they keep acquisition dates and source folder names that this copy removes); they remain available from the source repository.
- Notes from the readers: NIRS-KIT-style MATLAB struct (v5); fs from variable fs; source/detector indices are channel numbers; probe wavelengths [760.0, 830.0] nm from the struct field wavelength.

## Optode positions

- The converted recording files carry no optode positions. Probe layouts or positions kept in other files of the release (for example probeInfo.mat or layout files) are not converted; optodes.tsv lists the optodes with n/a coordinates.
- Census position class: (e) none.

## Events

- 0 events over all runs.
- The converted files carry no events. The MATLAB structs contain no stimulus timing; the three visual-merchandising conditions are described only in the paper.

## Known gaps

- Data item DOI 10.1371/journal.pone.0241578.s001 (figshare 13486061, CC BY 4.0) is the actual source file; the converter records the paper DOI as SourceDatasets..


```
## sample sub-01/nirs/sub-01_task-unknown_nirs.json
```
{
  "TaskName": "unknown",
  "SamplingFrequency": 1.81,
  "NIRSChannelCount": 32,
  "NIRSSourceOptodeCount": 16,
  "NIRSDetectorOptodeCount": 16,
  "RecordingDuration": 616.022,
  "RecordingType": "continuous",
  "SourceDetectorDistance_as_stored": 2.5,
  "DPF": [
    7.15,
    5.98
  ],
  "SourceWavelengths_nm": [
    760,
    830
  ]
}

```
## sample sub-01/nirs/sub-01_task-unknown_channels.tsv
```
name	type	source	detector	wavelength_nominal	units	status
S1_D1 hbo	NIRSCWHBO	S1	D1	n/a	n/a	good
S1_D1 hbr	NIRSCWHBR	S1	D1	n/a	n/a	good
S2_D2 hbo	NIRSCWHBO	S2	D2	n/a	n/a	good
S2_D2 hbr	NIRSCWHBR	S2	D2	n/a	n/a	good
S3_D3 hbo	NIRSCWHBO	S3	D3	n/a	n/a	good
S3_D3 hbr	NIRSCWHBR	S3	D3	n/a	n/a	good
S4_D4 hbo	NIRSCWHBO	S4	D4	n/a	n/a	good
S4_D4 hbr	NIRSCWHBR	S4	D4	n/a	n/a	good
S5_D5 hbo	NIRSCWHBO	S5	D5	n/a	n/a	good
S5_D5 hbr	NIRSCWHBR	S5	D5	n/a	n/a	good
S6_D6 hbo	NIRSCWHBO	S6	D6	n/a	n/a	good
S6_D6 hbr	NIRSCWHBR	S6	D6	n/a	n/a	good
S7_D7 hbo	NIRSCWHBO	S7	D7	n/a	n/a	good
S7_D7 hbr	NIRSCWHBR	S7	D7	n/a	n/a	good
S8_D8 hbo	NIRSCWHBO	S8	D8	n/a	n/a	good
S8_D8 hbr	NIRSCWHBR	S8	D8	n/a	n/a	good
S9_D9 hbo	NIRSCWHBO	S9	D9	n/a	n/a	good
S9_D9 hbr	NIRSCWHBR	S9	D9	n/a	n/a	good
S10_D10 hbo	NIRSCWHBO	S10	D10	n/a	n/a	good
S10_D10 hbr	NIRSCWHBR	S10	D10	n/a	n/a	good
S11_D11 hbo	NIRSCWHBO	S11	D11	n/a	n/a	good
S11_D11 hbr	NIRSCWHBR	S11	D11	n/a	n/a	good
S12_D12 hbo	NIRSCWHBO	S12	D12	n/a	n/a	good
S12_D12 hbr	NIRSCWHBR	S12	D12	n/a	n/a	good
S13_D13 hbo	NIRSCWHBO	S13	D13	n/a	n/a	good
S13_D13 hbr	NIRSCWHBR	S13	D13	n/a	n/a	good
S14_D14 hbo	NIRSCWHBO	S14	D14	n/a	n/a	good
S14_D14 hbr	NIRSCWHBR	S14	D14	n/a	n/a	good
S15_D15 hbo	NIRSCWHBO	S15	D15	n/a	n/a	good
S15_D15 hbr	NIRSCWHBR	S15	D15	n/a	n/a	good
S16_D16 hbo	NIRSCWHBO	S16	D16	n/a	n/a	good
S16_D16 hbr	NIRSCWHBR	S16	D16	n/a	n/a	good

```
## sample sub-01/nirs/sub-01_task-unknown_events.tsv
```

```
## sample sub-01/nirs/sub-01_optodes.tsv
```
name	type	x	y	z	template_x	template_y	template_z
S1	source	n/a	n/a	n/a	n/a	n/a	n/a
S2	source	n/a	n/a	n/a	n/a	n/a	n/a
S3	source	n/a	n/a	n/a	n/a	n/a	n/a
S4	source	n/a	n/a	n/a	n/a	n/a	n/a
S5	source	n/a	n/a	n/a	n/a	n/a	n/a
S6	source	n/a	n/a	n/a	n/a	n/a	n/a
S7	source	n/a	n/a	n/a	n/a	n/a	n/a
S8	source	n/a	n/a	n/a	n/a	n/a	n/a
S9	source	n/a	n/a	n/a	n/a	n/a	n/a
S10	source	n/a	n/a	n/a	n/a	n/a	n/a
S11	source	n/a	n/a	n/a	n/a	n/a	n/a
S12	source	n/a	n/a	n/a	n/a	n/a	n/a
S13	source	n/a	n/a	n/a	n/a	n/a	n/a
S14	source	n/a	n/a	n/a	n/a	n/a	n/a
S15	source	n/a	n/a	n/a	n/a	n/a	n/a
S16	source	n/a	n/a	n/a	n/a	n/a	n/a
D1	detector	n/a	n/a	n/a	n/a	n/a	n/a
D2	detector	n/a	n/a	n/a	n/a	n/a	n/a
D3	detector	n/a	n/a	n/a	n/a	n/a	n/a
D4	detector	n/a	n/a	n/a	n/a	n/a	n/a
D5	detector	n/a	n/a	n/a	n/a	n/a	n/a
D6	detector	n/a	n/a	n/a	n/a	n/a	n/a
D7	detector	n/a	n/a	n/a	n/a	n/a	n/a
D8	detector	n/a	n/a	n/a	n/a	n/a	n/a
D9	detector	n/a	n/a	n/a	n/a	n/a	n/a
D10	detector	n/a	n/a	n/a	n/a	n/a	n/a
D11	detector	n/a	n/a	n/a	n/a	n/a	n/a
D12	detector	n/a	n/a	n/a	n/a	n/a	n/a
D13	detector	n/a	n/a	n/a	n/a	n/a	n/a
D14	detector	n/a	n/a	n/a	n/a	n/a	n/a
D15	detector	n/a	n/a	n/a	n/a	n/a	n/a
D16	detector	n/a	n/a	n/a	n/a	n/a	n/a

```
## sample sub-01/nirs/sub-01_coordsystem.json
```
{
  "NIRSCoordinateSystem": "Other",
  "NIRSCoordinateUnits": "n/a",
  "NIRSCoordinateSystemDescription": "The source file stores no optode positions; optodes.tsv coordinates are n/a."
}

```
