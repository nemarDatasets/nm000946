# Review packet: doi_10_17026_dans_xrk_hnhb

- cid: doi:10.17026/dans-xrk-hnhb | family: txt | census format: txt | device: Hitachi ETG-4000 | licence: CC0-1.0 | census hours  | census participants 19
- BIDS tree: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/work/doi_10_17026_dans_xrk_hnhb/bids
- converter snapshot: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/code/046e289fd1/scripts/fnirs_bids (commit 046e289fd1)
- dataset config: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/code/046e289fd1/scripts/fnirs_bids/configs/doi_10_17026_dans_xrk_hnhb.json

## Gate report
```json
{
 "id": "doi_10_17026_dans_xrk_hnhb",
 "validator": {
  "rc": 0,
  "errors": 0,
  "warnings": 534,
  "codes": {
   "warning:SIDECAR_KEY_RECOMMENDED": 361,
   "warning:JSON_KEY_RECOMMENDED": 172,
   "warning:TOO_FEW_AUTHORS": 1
  },
  "schema": "1.2.7",
  "validator": null
 },
 "roundtrip": {
  "n": 19,
  "ok": 19,
  "data_exact": 19,
  "n_times_ok": 19,
  "time_equal": 19,
  "mne_ok": 0
 },
 "events": {
  "expected": 17952,
  "tsv": 17952,
  "src_stim_rows": 17952,
  "duplicate_rows": 0,
  "placeholder_rows": 0,
  "from_source_events_tsv": 0,
  "onsets_beyond_recording": 0,
  "onset_unparsable": 0
 },
 "warnings": [],
 "privacy": {
  "n_files": 121,
  "findings": 0,
  "kinds": {},
  "tokens_checked": 0
 },
 "files": 121,
 "bytes": 4044356281,
 "subjects": 19,
 "hours": 311.751,
 "verdict": "GATE_OK",
 "reasons": []
}
```
## Conversion report summary
- selected format table; formats seen {'table': 19, 'duplicates_by_fingerprint': 0}; selected 19; ok 19; fail 0; subjects 19 (census measured unknown); hours 311.751; subject rules {'regex': 19}
- errors: 0
- first and last recordings (of 19):
  - {"bids": "sub-01/nirs/sub-01_task-neurofeedback_nirs.snirf", "n_times_src": 586113, "n_times_out": 586113, "n_ch_src": 44, "data_exact": true, "time_equal": true, "events_src": 940, "events_tsv": 940, "events_from": "reader_stim", "fs": 10.0, "duration_s": 58611.3, "pos_dim": 0, "mne_ok": false, "notes": ["signal table without a probe layout: source/detector indices are the table channel numbers", "time = sample index / 10 Hz (release README.pdf: \"Each column of the data represents one sampling point (10Hz) of oxygenated hemoglobin\"; Hudak et al. 2018 PLoS ONE doi:10.1371/journal.pone.0200931 Methods: \"Sampling rate was set to 10 Hz.\")", "hemoglobin values are in mM.mm (concentration x path length) as released (stated by the data release (release README.pdf (DANS doi:10.17026/dans-xrk-hnhb))); SNIRF dataUnit left out because SNIRF/MNE have no such unit; channels.tsv units states it",
  - {"bids": "sub-10/nirs/sub-10_task-neurofeedback_nirs.snirf", "n_times_src": 603921, "n_times_out": 603921, "n_ch_src": 44, "data_exact": true, "time_equal": true, "events_src": 960, "events_tsv": 960, "events_from": "reader_stim", "fs": 10.0, "duration_s": 60392.1, "pos_dim": 0, "mne_ok": false, "notes": ["signal table without a probe layout: source/detector indices are the table channel numbers", "time = sample index / 10 Hz (release README.pdf: \"Each column of the data represents one sampling point (10Hz) of oxygenated hemoglobin\"; Hudak et al. 2018 PLoS ONE doi:10.1371/journal.pone.0200931 Methods: \"Sampling rate was set to 10 Hz.\")", "hemoglobin values are in mM.mm (concentration x path length) as released (stated by the data release (release README.pdf (DANS doi:10.17026/dans-xrk-hnhb))); SNIRF dataUnit left out because SNIRF/MNE have no such unit; channels.tsv units states it",
  - {"bids": "sub-11/nirs/sub-11_task-neurofeedback_nirs.snirf", "n_times_src": 594698, "n_times_out": 594698, "n_ch_src": 44, "data_exact": true, "time_equal": true, "events_src": 941, "events_tsv": 941, "events_from": "reader_stim", "fs": 10.0, "duration_s": 59469.8, "pos_dim": 0, "mne_ok": false, "notes": ["signal table without a probe layout: source/detector indices are the table channel numbers", "time = sample index / 10 Hz (release README.pdf: \"Each column of the data represents one sampling point (10Hz) of oxygenated hemoglobin\"; Hudak et al. 2018 PLoS ONE doi:10.1371/journal.pone.0200931 Methods: \"Sampling rate was set to 10 Hz.\")", "hemoglobin values are in mM.mm (concentration x path length) as released (stated by the data release (release README.pdf (DANS doi:10.17026/dans-xrk-hnhb))); SNIRF dataUnit left out because SNIRF/MNE have no such unit; channels.tsv units states it",
  - {"bids": "sub-08/nirs/sub-08_task-neurofeedback_nirs.snirf", "n_times_src": 598369, "n_times_out": 598369, "n_ch_src": 44, "data_exact": true, "time_equal": true, "events_src": 960, "events_tsv": 960, "events_from": "reader_stim", "fs": 10.0, "duration_s": 59836.9, "pos_dim": 0, "mne_ok": false, "notes": ["signal table without a probe layout: source/detector indices are the table channel numbers", "time = sample index / 10 Hz (release README.pdf: \"Each column of the data represents one sampling point (10Hz) of oxygenated hemoglobin\"; Hudak et al. 2018 PLoS ONE doi:10.1371/journal.pone.0200931 Methods: \"Sampling rate was set to 10 Hz.\")", "hemoglobin values are in mM.mm (concentration x path length) as released (stated by the data release (release README.pdf (DANS doi:10.17026/dans-xrk-hnhb))); SNIRF dataUnit left out because SNIRF/MNE have no such unit; channels.tsv units states it",
  - {"bids": "sub-09/nirs/sub-09_task-neurofeedback_nirs.snirf", "n_times_src": 657234, "n_times_out": 657234, "n_ch_src": 44, "data_exact": true, "time_equal": true, "events_src": 960, "events_tsv": 960, "events_from": "reader_stim", "fs": 10.0, "duration_s": 65723.4, "pos_dim": 0, "mne_ok": false, "notes": ["signal table without a probe layout: source/detector indices are the table channel numbers", "time = sample index / 10 Hz (release README.pdf: \"Each column of the data represents one sampling point (10Hz) of oxygenated hemoglobin\"; Hudak et al. 2018 PLoS ONE doi:10.1371/journal.pone.0200931 Methods: \"Sampling rate was set to 10 Hz.\")", "hemoglobin values are in mM.mm (concentration x path length) as released (stated by the data release (release README.pdf (DANS doi:10.17026/dans-xrk-hnhb))); SNIRF dataUnit left out because SNIRF/MNE have no such unit; channels.tsv units states it",
- aggregates over recordings: {'data_exact': 19, 'time_equal': 19, 'mne_ok': 0, 'optodes_differ_from_first_run': 0, 'pos_dim_0': 19, 'events_from_reader_stim': 19}

## Tree (top level + first subject; tree total 121 files)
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
- task-neurofeedback_events.json

## dataset_description.json
```
{
  "Name": "fNIRS neurofeedback training in adults with ADHD (Hudak et al. 2018)",
  "BIDSVersion": "1.10.0",
  "DatasetType": "raw",
  "License": "CC0-1.0",
  "Authors": [
    "Hudak, J.P."
  ],
  "ReferencesAndLinks": [
    "https://doi.org/10.17026/dans-xrk-hnhb",
    "https://lifesciences.datastations.nl/citation?persistentId=doi:10.17026/DANS-XRK-HNHB",
    "https://doi.org/10.1371/journal.pone.0200931"
  ],
  "GeneratedBy": [
    {
      "Name": "fnirs_bids converter (ieeg-discovery-agent, scripts/fnirs_bids)",
      "Version": "046e289fd1",
      "CodeURL": "https://github.com/bruAristimunha/ieeg-discovery-agent/tree/fnirs-bids/scripts/fnirs_bids",
      "Description": "Conversion of the public release to BIDS-NIRS for a private NEMAR copy"
    }
  ],
  "SourceDatasets": [
    {
      "DOI": "doi:10.17026/dans-xrk-hnhb",
      "URL": "https://lifesciences.datastations.nl/citation?persistentId=doi:10.17026/DANS-XRK-HNHB"
    }
  ],
  "HowToAcknowledge": "Please cite the original data release and the associated paper (doi:10.1371/journal.pone.0200931)."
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
# Functional near-infrared spectroscopy Neurofeedback in ADHD

Private NEMAR copy of a public fNIRS data release, converted to BIDS-NIRS (BIDS 1.10, SNIRF). It is not for publication by this deposit; please obtain and cite the original release.

## Source

- Repository: dataverse (doi:10.17026/dans-xrk-hnhb)
- Dataset DOI: https://doi.org/10.17026/dans-xrk-hnhb
- URL: https://lifesciences.datastations.nl/citation?persistentId=doi:10.17026/DANS-XRK-HNHB
- Creators (repository metadata): Hudak, J.P.
- Publication year: 2018
- Licence stated by the source: CC0-1.0
- Associated paper: doi:10.1371/journal.pone.0200931 (Functionally disconnected: A look at how study design influences neurofeedback data and mechanisms in attention-deficit/hyperactivity disorder) [repository metadata (unknown)]

## Contents of this copy

- Recordings converted: 19 of 19 selected (table files in the release); subjects: 19; total duration: 311.751 h.
- fNIRS recording files found by the census, by format: {'table': 19}. Only the table files were converted.
- Other files in the release, not converted (file type: count, from the census inventory): {'xml': 4, 'pdf': 2, '': 1}. They stay available from the source repository.
- PS1.txt / PS2.txt (MNI coordinates of the 22 channel midpoints of the left / right probeset), PS1_anatomy.txt / PS2_anatomy.txt (most probable Brodmann area per channel), README.pdf, draft_paper_functionally_disconnected.pdf and the DANS easy-migration.zip metadata are not converted.
- Tasks (BIDS task labels): neurofeedback.
- Device (census): Hitachi ETG-4000.
- BIDS channel types in the converted files (channel count over all runs): {'NIRSCWHBO': 836}. channels.tsv units are n/a unless the SNIRF file states a dataUnit or the Data provenance section below gives the unit.

## Participants

- participants.tsv lists the 19 converted subjects. Only participant_id is given as a column; see the notes below for what the release states about the participants.
- 19 adults with ADHD (combined subtype) who completed 30 fNIRS neurofeedback sessions (Hudak et al. 2018). Group summary only (README.pdf): age M = 30.37 years, SD = 9.25; 6 female; 7 prescribed methylphenidate.

## Conversion

- signal tables were written to SNIRF 1.1. Hemoglobin columns became processed channels (SNIRF dataType 99999 with dataTypeLabel HbO/HbR; BIDS types NIRSCWHBO/NIRSCWHBR); values are unchanged. The tables carry no probe pair list, so source/detector indices are the channel numbers of the export (S<k>_D<k>), not optode identities; no positions are stored (optodes n/a). Event codes from the marker (or Task) column became stim groups.
- Each subject file sub<N>.txt is a comma-separated table without header, one row per sample at 10 Hz and 45 columns: columns 1-22 hold oxygenated hemoglobin (O2Hb) of the left-hemisphere probeset (PS1 CH1-CH22), columns 23-44 O2Hb of the right-hemisphere probeset (PS2 CH1-CH22) and column 45 the trigger code (README.pdf: "the first 22 rows of which contain the raw NIRS data ... from the left-hemisphere probset. The second 22 rows contain the data from the right-hemisphere probeset ... The 45th row contains the triggers"; the README calls the sample axis 'columns', the files store samples as rows). Converted channel k (S<k>_D<k>) is table column k: k = 1-22 is left CH k, k = 23-44 is right CH k-22. All 30 neurofeedback sessions of a subject were concatenated by the depositors into one file (README: "All 30 sessions of NF were concatenated into single files for convenience"); the session boundaries are not marked, so each subject has one run of about 16 h.
- Subject labels: plain source codes are kept; other source codes (names, initials, dates in folder names) are replaced by p###. The source-file -> BIDS mapping is kept by the depositor and not included.
- No signal was filtered, resampled, cropped or rescaled. The conversion was checked by re-reading every output SNIRF and comparing samples, time vector and channel list with the source file (all equal), and by counting events independently in the source.
- 0 of 19 converted files open with mne.io.read_raw_snirf (MNE-Python).
- Original files are not included under sourcedata/ in this copy (they keep acquisition dates and source folder names that this copy removes); they remain available from the source repository.
- Notes from the readers: hemoglobin values are in mM.mm (concentration x path length) as released (stated by the data release (release README.pdf (DANS doi:10.17026/dans-xrk-hnhb))); SNIRF dataUnit left out because SNIRF/MNE have no such unit; channels.tsv units states it; probe wavelengths [695.0, 830.0] nm (hemoglobin-only source file) from from the device specification, not the dataset (Scholkmann et al. 2014 NeuroImage 85:6-27 Table 1 (compiled from company websites), https://www.zora.uzh.ch/server/api/core/bitstreams/06118426-c9d5-412c-ad3f-f); signal table without a probe layout: source/detector indices are the table channel numbers; stimulus names mapped to one spelling per trigger code (dataset config trial_type_map); the last table row has 29 of 45 fields (the source file ends inside that row); it is not converted; time = sample index / 10 Hz (release README.pdf: "Each column of the data represents one sampling point (10Hz) of oxygenated hemoglobin"; Hudak et al. 2018 PLoS ONE doi:10.1371/journal.pone.0200931 Methods: "Sampling rate was set to 10 Hz.").

## Data provenance

Acquisition facts that the recording files do not state, with where each value comes from. Confidence: stated (the release), paper (associated paper), device-spec (manufacturer specification of the named model), software-convention (documented export convention of the software that wrote the files), derived-from-data (a test on the data).

| Fact | Value | Source | Quote | Confidence |
|---|---|---|---|---|
| Hemoglobin unit | mM*mm | release README.pdf (DANS doi:10.17026/dans-xrk-hnhb) | Each column of the data represents one sampling point (10Hz) of oxygenated hemoglobin, with amplitude in mmol*mm relative to the pre-measurement baseline. | stated |
| Sampling frequency (Hz) | 10 | release README.pdf; Hudak et al. 2018 PLoS ONE 13(8):e0200931, doi:10.1371/journal.pone.0200931 (draft copy in the release) | Each column of the data represents one sampling point (10Hz) // Sampling rate was set to 10 Hz. | stated |
| Device | Hitachi ETG-4000 | release README.pdf; Hudak et al. 2018 doi:10.1371/journal.pone.0200931 | recorded from Hitachti's ETG-4000 Continuous Wave NIRS machine // fNIRS feedback was recorded by means of the ETG-4000, continuous wave system (Hitachi Medical Co., Japan) | stated |
| Wavelengths (nm) | 695, 830 | Scholkmann et al. 2014 NeuroImage 85:6-27 Table 1 (compiled from company websites), https://www.zora.uzh.ch/server/api/core/bitstreams/06118426-c9d5-412c-ad3... | D5 / ETG-4000 / (Hitachi), Japan / 10 / 18 / 8 / f / 20/30 / Laser / 695, 830 / APD / Raw // Light source: Laser diodes of two wavelengths (695nm and 830
```
## sample sub-01/nirs/sub-01_task-neurofeedback_nirs.json
```
{
  "TaskName": "neurofeedback",
  "SamplingFrequency": 10.0,
  "NIRSChannelCount": 44,
  "NIRSSourceOptodeCount": 44,
  "NIRSDetectorOptodeCount": 44,
  "RecordingDuration": 58611.3,
  "RecordingType": "continuous",
  "Manufacturer": "Hitachi",
  "ManufacturersModelName": "ETG-4000",
  "FactsProvenance": {
    "hb_unit": {
      "Value": "mM*mm",
      "Confidence": "stated",
      "Source": "release README.pdf (DANS doi:10.17026/dans-xrk-hnhb)",
      "Quote": "Each column of the data represents one sampling point (10Hz) of oxygenated hemoglobin, with amplitude in mmol*mm relative to the pre-measurement baseline.",
      "Note": "mmol*mm = mM*mm (concentration change x optical path length, Hitachi ETG-4000 output); written as channels.tsv unit mM.mm, values as released"
    },
    "sampling_frequency": {
      "Value": 10,
      "Confidence": "stated",
      "Source": "release README.pdf; Hudak et al. 2018 PLoS ONE 13(8):e0200931, doi:10.1371/journal.pone.0200931 (draft copy in the release)",
      "Quote": "Each column of the data represents one sampling point (10Hz) || Sampling rate was set to 10 Hz."
    },
    "device": {
      "Value": "Hitachi ETG-4000",
      "Confidence": "stated",
      "Source": "release README.pdf; Hudak et al. 2018 doi:10.1371/journal.pone.0200931",
      "Quote": "recorded from Hitachti's ETG-4000 Continuous Wave NIRS machine || fNIRS feedback was recorded by means of the ETG-4000, continuous wave system (Hitachi Medical Co., Japan)"
    },
   
```
## sample sub-01/nirs/sub-01_task-neurofeedback_channels.tsv
```
name	type	source	detector	wavelength_nominal	units	status
S1_D1 hbo	NIRSCWHBO	S1	D1	n/a	mM.mm	good
S2_D2 hbo	NIRSCWHBO	S2	D2	n/a	mM.mm	good
S3_D3 hbo	NIRSCWHBO	S3	D3	n/a	mM.mm	good
S4_D4 hbo	NIRSCWHBO	S4	D4	n/a	mM.mm	good
S5_D5 hbo	NIRSCWHBO	S5	D5	n/a	mM.mm	good
S6_D6 hbo	NIRSCWHBO	S6	D6	n/a	mM.mm	good
S7_D7 hbo	NIRSCWHBO	S7	D7	n/a	mM.mm	good
S8_D8 hbo	NIRSCWHBO	S8	D8	n/a	mM.mm	good
S9_D9 hbo	NIRSCWHBO	S9	D9	n/a	mM.mm	good
S10_D10 hbo	NIRSCWHBO	S10	D10	n/a	mM.mm	good
S11_D11 hbo	NIRSCWHBO	S11	D11	n/a	mM.mm	good
S12_D12 hbo	NIRSCWHBO	S12	D12	n/a	mM.mm	good
S13_D13 hbo	NIRSCWHBO	S13	D13	n/a	mM.mm	good
S14_D14 hbo	NIRSCWHBO	S14	D14	n/a	mM.mm	good
S15_D15 hbo	NIRSCWHBO	S15	D15	n/a	mM.mm	good
S16_D16 hbo	NIRSCWHBO	S16	D16	n/a	mM.mm	good
S17_D17 hbo	NIRSCWHBO	S17	D17	n/a	mM.mm	good
S18_D18 hbo	NIRSCWHBO	S18	D18	n/a	mM.mm	good
S19_D19 hbo	NIRSCWHBO	S19	D19	n/a	mM.mm	good
S20_D20 hbo	NIRSCWHBO	S20	D20	n/a	mM.mm	good
S21_D21 hbo	NIRSCWHBO	S21	D21	n/a	mM.mm	good
S22_D22 hbo	NIRSCWHBO	S22	D22	n/a	mM.mm	good
S23_D23 hbo	NIRSCWHBO	S23	D23	n/a	mM.mm	good
S24_D24 hbo	NIRSCWHBO	S24	D24	n/a	mM.mm	good
S25_D25 hbo	NIRSCWHBO	S25	D25	n/a	mM.mm	good
S26_D26 hbo	NIRSCWHBO	S26	D26	n/a	mM.mm	good
S27_D27 hbo	NIRSCWHBO	S27	D27	n/a	mM.mm	good
S28_D28 hbo	NIRSCWHBO	S28	D28	n/a	mM.mm	good
S29_D29 hbo	NIRSCWHBO	S29	D29	n/a	mM.mm	good
S30_D30 hbo	NIRSCWHBO	S30	D30	n/a	mM.mm	good
S31_D31 hbo	NIRSCWHBO	S31	D31	n/a	mM.mm	good
S32_D32 hbo	NIRSCWHBO	S32	D32	n/a	mM.mm	good
S33_D33 hbo	NIRSCWHBO	S33	D33	n/a	mM.m
```
## sample sub-01/nirs/sub-01_task-neurofeedback_events.tsv
```
onset	duration	trial_type	value
49.0	n/a	deactivation	1.0
107.0	n/a	deactivation	1.0
165.0	n/a	activation	1.0
215.0	n/a	deactivation	1.0
268.0	n/a	deactivation	1.0
326.0	n/a	activation	1.0
379.1	n/a	activation	1.0
432.1	n/a	deactivation	1.0
490.1	n/a	activation	1.0
548.1	n/a	activation	1.0
606.1	n/a	deactivation	1.0
664.1	n/a	activation	1.0
813.5	n/a	activation_transfer	1.0
866.5	n/a	deactivation_transfer	1.0
916.5	n/a	activation_transfer	1.0
966.5	n/a	deactivation_transfer	1.0
1016.5	n/a	deactivation_transfer	1.0
1074.5	n/a	activation_transfer	1.0
1127.8	n/a	deactivation_transfer	1.0
1182.0	n/a	activation_transfer	1.0
1399.9	n/a	activation	1.0
1458.9	n/a	deactivation	1.0
1511.9	n/a	activation	1.0
1571.9	n/a	deactivation	1.0
1624.9	n/a	deactivation	1.0
1677.9	n/a	deactivation	1.0
1730.9	n/a	activation	1.0
1788.9	n/a	activation	1.0
1840.9	n/a	deactivation	1.0
1888.9	n/a	activation	1.0
1938.9	n/a	activation	1.0
1992.9	n/a	deactivation	1.0
2072.1	n/a	activation	1.0
2130.1	n/a	activation	1.0
2183.1	n/a	deactivation	1.0
2238.1	n/a	activation	1.0
2296.1	n/a	deactivation	1.0
2349.1	n/a	deactivation	1.0
2407.1	n/a	deactivation	1.0
2465.1	n/a	deactivation	1.0
2518.1	n/a	activation	1.0
2575.8	n/a	activation	1.0
2626.7	n/a	deactivation	1.0
2680.7	n/a	activation	1.0
2759.2	n/a	activation	1.0
2813.4	n/a	deactivation	1.0
2866.3	n/a	deactivation	1.0
2922.4	n/a	activation	1.0
2982.3	n/a	deactivation	1.0
3037.2	n/a	activation	1.0
3095.2	n/a	activation	1.0
3153.2	n/a	deactivation	1.0
3206.2	n/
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
S17	source	n/a	n/a	n/a	n/a	n/a	n/a
S18	source	n/a	n/a	n/a	n/a	n/a	n/a
S19	source	n/a	n/a	n/a	n/a	n/a	n/a
S20	source	n/a	n/a	n/a	n/a	n/a	n/a
S21	source	n/a	n/a	n/a	n/a	n/a	n/a
S22	source	n/a	n/a	n/a	n/a	n/a	n/a
S23	source	n/a	n/a	n/a	n/a	n/a	n/a
S24	source	n/a	n/a	n/a	n/a	n/a	n/a
S25	source	n/a	n/a	n/a	n/a	n/a	n/a
S26	source	n/a	n/a	n/a	n/a	n/a	n/a
S27	source	n/a	n/a	n/a	n/a	n/a	n/a
S28	source	n/a	n/a	n/a	n/a	n/a	n/a
S29	source	n/a	n/a	n/a	n/a	n/a	n/a
S30	source	n/a	n/a	n/a	n/a	n/a	n/a
S31	source	n/a	n/a	n/a	n/a	n/a	n/a
S32	source	n/a	n/a	n/a	n/a	n/a	n/a
S33	source	n/a	n/a	n/a	n/a	n/a	n/a
S34	source	n/a	n/a	n/a	n/a	n/a	n/a
S35	source	n/a	n/a	n/a	n/a	n/a	n/a
S36	source	n/a	n/a	n/a	n/a	n/a	n/a
S37	source	n/a	n/a	n/a	n/a	n/a	n/a
S38	source	n/a	n/a	n/a	n/a	n/a	n/a
S39	source	n/a	n/a	n/a	n/a	n/a	n/a
S40	source	n/a	n/a	n/a	n/a	n/a	n/a
S41	source	n/a	n/a	n/a	n/a	n/a	n/a
S42	source	n/a	n/a	n/a	n/
```
## sample sub-01/nirs/sub-01_coordsystem.json
```
{
  "NIRSCoordinateSystem": "Other",
  "NIRSCoordinateUnits": "n/a",
  "NIRSCoordinateSystemDescription": "The source file stores no optode positions; optodes.tsv coordinates are n/a."
}

```
