[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm000946-blue)](https://doi.org/10.82901/nemar.nm000946)

# Functional near-infrared spectroscopy Neurofeedback in ADHD

## Overview

This is a BIDS-NIRS derivative dataset (BIDS 1.10.0, SNIRF). It holds oxygenated haemoglobin (O2Hb) recordings of 19 adults with ADHD who completed fNIRS neurofeedback training of the prefrontal cortex.

- 19 participants, 19 recordings (one per participant), 311.751 hours in total.
- 44 O2Hb channels per recording, sampled at 10 Hz.
- Device: Hitachi ETG-4000.
- Task label `neurofeedback`. Events: 17,952 trial triggers.

DatasetType is `derivative` because the released values are concentration changes multiplied by path length (mmol*mm), not measured light intensities. The source does not describe how they were computed.

## Source

- Dataset: Hudak, J.P. Functional near-infrared spectroscopy Neurofeedback in ADHD. DANS Data Station Life Sciences. Version 2.1.
- DOI: https://doi.org/10.17026/dans-xrk-hnhb
- URL: https://lifesciences.datastations.nl/citation?persistentId=doi:10.17026/DANS-XRK-HNHB
- Paper: https://doi.org/10.1371/journal.pone.0200931

## Probe layout: channels are not physical optodes

The paper describes two 3x5 probe sets, one per hemisphere. Each has 8 light emitters and 7 detectors, 3 cm apart, which gives 22 channels per probe set. In total there are 16 emitters, 14 detectors and 44 channels.

The release gives one signal column per channel, and MNI coordinates of the 44 channel midpoints (`PS1.txt` and `PS2.txt`). It does not say which emitter and which detector form each channel, and it gives no optode coordinates. This dataset therefore does the following:

- `S1` to `S44` and `D1` to `D44` in `optodes.tsv` and `channels.tsv` are placeholders, one pair per channel, because the format needs a source and a detector for every channel. They are not 44 physical sources and 44 physical detectors.
- Their coordinates are n/a. Channel midpoints are not entered as optode positions.
- `*_nirs.json` gives no source or detector count, and explains the layout in `OptodeLayoutNote`. `optodes.json` and `channels.json` say the same.
- No emitter-detector mapping was invented. The mapping is missing from the release.

Channels 1 to 22 are the left probe set (PS1) and channels 23 to 44 are the right probe set (PS2), in the order of the release.

## What is included and what is not

Included: the signals and triggers of all 19 participant files of the release (`sub1.txt` to `sub19.txt`).

Not included, and available from DANS: the original text files, the channel-midpoint and Brodmann-area tables (`PS1.txt`, `PS2.txt`, `PS1_anatomy.txt`, `PS2_anatomy.txt`), the release README, the draft paper, and the archive metadata file.

## File layout

- `sub-<label>/nirs/`: one folder per participant with the recording (`*_task-neurofeedback_nirs.snirf`), its description (`*_nirs.json`), the channel table (`*_channels.tsv`), the events (`*_events.tsv`), the optode table (`*_optodes.tsv`) and the coordinate system file (`*_coordsystem.json`).
- `participants.tsv` and `participants.json`: participant table and column descriptions.
- `channels.json`, `optodes.json` and `task-neurofeedback_events.json`: descriptions that apply to all participants.
- `code/`: conversion code, facts and checks. `derivatives/neuralreport/`: signal quality report.

## Participants

`participants.tsv` lists the 19 participants without further columns, because the release gives only group values: mean age 30.37 years (SD 9.25), 6 female, 7 prescribed methylphenidate.

## Conversion

- The released values were written to SNIRF unchanged: no filtering, resampling, cropping or rescaling.
- The file of sub-16 ends in the middle of its last row in the release. That incomplete sample is not converted.
- Conversion code is in `code/`; see `code/README`.

## Units

- The release README states the unit: "amplitude in mmol*mm relative to the pre-measurement baseline". `channels.tsv` writes it as mM.mm. The SNIRF files have no `dataUnit` field, because the unit is a concentration multiplied by a path length.
- The numbers in the SNIRF files are the numbers of the release. All samples of all 44 channels in all 19 recordings were compared with `sub1.txt` to `sub19.txt` of version 2.1, and they are identical.
- The check in `code/qc/` flags the unit because it compares the values with typical concentrations in uM and does not account for the path length. The median channel standard deviation is 0.44 mmol*mm. This flag does not show an error of the stated unit, and it does not confirm the unit either. No value was rescaled.
- The values cannot be converted to a concentration without the optical path length, which the release does not give.

## Events

The triggers are column 45 of the released files: 1 activation, 2 deactivation, 3 activation transfer, 4 deactivation transfer. The code is given by name in `trial_type`; `value` holds the SNIRF stimulus amplitude (1.0), not the code. Durations are n/a because the release does not state them for each trigger code.

## Known limitations

- The depositors joined all sessions of a participant into one file, and the session boundaries are not marked. Each recording is therefore 15.24 to 18.26 hours long, and its time axis is not clock time.
- The release says that each participant completed 30 sessions of 32 trials (960 trials). Twelve files hold 959 to 962 trials; the other seven hold 897 to 941.
- Only O2Hb is released. MNE-Python 1.13.2 does not open SNIRF files that have HbO without HbR; h5py and SNIRF libraries do.
- Some recordings contain large transients (up to about 67 mmol*mm in sub-19), kept as released.
- The wavelengths in the SNIRF files (695 and 830 nm) are the nominal values of the device, not stated by the release or the paper.

## Quality report

`derivatives/neuralreport/` holds an automated signal quality report. MNE-Python was run for it with its HbO/HbR pairing check switched off, because the release has no HbR. `code/qc/` holds the unit and channel checks.

## Licence

CC0-1.0, the licence stated by the DANS record. See `LICENSE`.

## Ethics

The paper states: "The study (434/2010BO1) was approved by the local Ethics Committee of the Medical Faculty of the University and University Hospital of Tuebingen and conducted according to the ethical guidelines and principles of the international Declaration of Helsinki in its latest version."

## Citation

Please cite the DANS dataset and the paper above.
