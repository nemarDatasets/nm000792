VERDICT: FIX

# QA review: figshare_collection_5249930 (PLOS ONE pone.0241578, fashion VM, NIRS-KIT-style .mat)

## Summary
20 `SubN.mat` structs (`nirs_data.oxyData/dxyData`, 16 channels, fs 1.81 Hz) became 20 SNIRF files, one per subject, with exact data and time round trips. HbO/HbR are interleaved correctly per channel, and the subject codes (1..20 -> 01..20) match the paper's 20 participants. The blocking problem is the metadata. The licence is recorded as "unknown / not for redistribution", but the data item states CC BY 4.0. The Name is duplicated and truncated, and the README counts the converted .mat files as "not converted". Wavelengths, source-detector distance and DPF stored in every source file are dropped.

## Findings

### P1-1 Licence wrong: source data item is CC BY 4.0
- Evidence: a read-only lookup of figshare API `articles/13486061` (the s001 ZIP holding all 20 .mat files, DOI 10.1371/journal.pone.0241578.s001) gives license "CC BY 4.0". The collection record has no licence field, which is presumably why the census says unknown. dataset_description.json `License: "unknown"`; README "Source" says "no licence stated; private copy, not for redistribution", and Known gaps says "no licence stated by the source". All of these are false.
- Fix (config): `"license": "CC-BY-4.0"`, and add the s001 data DOI to the references (see P2-3).

### P2-2 Name duplicated and truncated (dataset_text.py:87-ish, name builder)
- Evidence: Name = the title, then the title again cut at "fashi", then "(fNIRS)". The README title is the same.
- Fix (config): `"name": "Is consumer neural response to visual merchandising types different depending on their fashion involvement? (fNIRS)"`.

### P2-3 SourceDatasets points to the paper DOI, not the data item
- Evidence: SourceDatasets `doi:10.1371/journal.pone.0241578` with no URL. The data file is figshare item 13486061 / `10.1371/journal.pone.0241578.s001`, inside collection 5249930.
- Fix (NEEDS_CODE or config `sidecar_extra` is not applicable; dataset_text should accept a `source_doi`/`source_url` override). Minimum: the README/ReferencesAndLinks should list `https://doi.org/10.1371/journal.pone.0241578.s001` and the collection URL `https://figshare.com/collections/_/5249930`.

### P2-4 README states the 20 converted .mat files were "not converted"
- Evidence: README "Contents": "Other files in the release, not converted ...: {'mat': 20, 'tif': 7, 'xls': 3}". The only .mat files in the census inventory are the 20 `pone.0241578.s001.zip!SubN.mat` files that were converted (census format `generic:mat`, selected as table family by `reader: nirskit_mat`).
- Fix (NEEDS_CODE, dataset_text.py "Other files" line): subtract the selected recordings' extensions from the census ext counts when the reader is a table/vendor reader. Meanwhile, `not_converted_note` can say: figure TIFFs and the three result tables (Table 1-3 .xls) are paper material, not recordings.

### P2-5 Source acquisition parameters dropped (readers_vendor.py read_nirskit_mat, ~line 116)
- Evidence: every struct has `wavelength = [760 830]`, `distance = 2.5` and `DPF = [7.15 5.98]`. SNIRF `probe/wavelengths` is empty, and nirs.json has no wavelength/DPF information. They are not needed for processed HbO/HbR, but they are stated by the source and help reuse.
- Fix: write `probe/wavelengths` = [760, 830] (wavelengthIndex can stay 0 for processed channels), and add `sidecar_extra` e.g. `{"SourceDetectorDistance_cm_as_stored": 2.5, "DPF": [7.15, 5.98]}` (the unit of `distance` is not stated, so label it "as stored"). The config route is possible now with `sidecar_extra`; the SNIRF wavelengths need code.

### P3-6 Author spelling differs from the repository record
- figshare collection authors: "Hyoung-Sukh Kim", "Jin-Hwa Lee", "So-Hyeon Yoo"; dataset_description has "Hyoung Suk Kim", "Jin Hwa Lee". Fix (config): `authors` as in the figshare record, or as on the paper byline after checking it.

### P3-7 Events absent; README could say what the paradigm was
- The .mat structs hold no stimulus timing (fields: oxyData, dxyData, nch, fs, wavelength, distance, DPF), so 0 events is correct. Suggest `events_note`: stimulus timing (three VM types) is described only in the paper and was not reconstructed.

## Checks performed
- Packet, config, census rec (20 recordings, paths, fs, durations; exts and names_sample).
- scipy read of one staged source .mat (fields, shapes, wavelength/distance/DPF).
- h5py read of sub-14 SNIRF: metaDataTags (no date, SubjectID 14), probe wavelengths empty, first samples interleave oxy/dxy per channel as in the source, time step 1/1.81 s, measurementList labels.
- Read-only figshare API lookups of collection 5249930 and article 13486061 (licence, DOI, authors).
- Gate: validator 0 errors; round trip 20/20 exact (independent re-read); privacy 0 findings with 0 tokens (the subject codes are plain numbers, no names in paths; nothing to leak); events 0 = 0.

## Not covered
- Paper text (device model, block timing) not read; MNE load (coordinator); HbO/HbR unit (not stated in the struct, n/a is correct).

## NEEDS_CODE
- P2-3 source DOI/URL override for SourceDatasets when the census cid is a collection.
- P2-4 "not converted" counts must exclude the converted generic:mat files.
- P2-5 carry nirs_data.wavelength into SNIRF probe/wavelengths.

## PROPOSED_CONFIG
```json
{
 "reader": "nirskit_mat",
 "include_regex": "(?i)\\.mat$",
 "license": "CC-BY-4.0",
 "name": "Is consumer neural response to visual merchandising types different depending on their fashion involvement? (fNIRS)",
 "authors": ["Hyoung-Sukh Kim", "Jin-Hwa Lee", "So-Hyeon Yoo"],
 "paper_doi": "10.1371/journal.pone.0241578",
 "subjects_expected": 20,
 "subjects_evidence": "Paper: twenty healthy subjects; release has Sub1..Sub20.mat",
 "sidecar_extra": {"SourceDetectorDistance_as_stored": 2.5, "DPF": [7.15, 5.98], "SourceWavelengths_nm": [760, 830]},
 "events_note": "The MATLAB structs contain no stimulus timing; the three visual-merchandising conditions are described only in the paper.",
 "not_converted_note": "Figure TIFFs (pone.0241578.g001-g007) and result tables Table 1-3 (.xls) are paper material, not recordings.",
 "known_gaps": ["Data item DOI 10.1371/journal.pone.0241578.s001 (figshare 13486061, CC BY 4.0) is the actual source file; the converter records the paper DOI as SourceDatasets."]
}
```
