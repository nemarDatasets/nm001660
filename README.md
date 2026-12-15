[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001660-blue)](https://doi.org/10.82901/nemar.nm001660)

# Indonesian Motor Imagery Dataset (InMID)

This raw EEG BIDS conversion contains all 92 EDF recordings from the `Raw InMID` folder of Mendeley Data version 2 (doi:10.17632/rjx76wd5v6.2).

## Scope and participants

The source record states that 23 participants contributed data, and this tree has one `sub-` label for each of those 23 people. Each source filename encodes participant, source phase (`1` or `2`), and source run (`1` or `2`). To avoid bare numeric session labels, source phase 1 is `ses-phase1` and source phase 2 is `ses-phase2`; the final source number is retained as the BIDS run. The task label `motorimagery` comes from the registered dataset title. No cross-session identity was inferred: the same explicit `Pxx` source identifier is used across phases.

The source contains 237 files. All 92 EDF recordings were converted. The 145 omitted original files are 138 derived MATLAB condition files, two XLSX summary files, two PDF documents, one MP4 stimulus, one RAR converter archive, and one MATLAB converter script. The RAR was recursively inspected and contained two MATLAB scripts; neither scripts nor the archive are shipped. No document, image, video, workbook, archive, or MATLAB file is included here.

## Signals and events

Each recording has 58 source channels sampled at 128 Hz: 14 named EEG electrodes and 44 source telemetry, quality, battery, timestamp, or marker channels. EEG channel units are `uV` as declared by the EDF headers. Non-EEG channel units are `n/a` because the source does not document physical units for those telemetry fields. Source measurement dates were shifted to before 1925 and empty patient header fields were cleared during lossless conversion to BrainVision. The signal sample counts and sampling rate were not changed.

Events were derived only from nonzero samples in the source `MarkerValueInt` channel. Raw values 1 and 3 are retained as `code1` and `code3`; their meanings are explicitly not documented upstream and were not guessed. Across the deposited recordings, the conversion found 26 code-1 and 26 code-3 marker samples.

Header-measured duration is 19.478133681 hours.

## Ethics

The source release includes an Ethical Clearance document for the named motor-imagery proposal. Its English approval statement is quoted character-for-character in `dataset_description.json` as `EthicsApprovals`. The PDF itself is omitted from this BIDS tree.

## Source and licence

- Registry title: Indonesian Motor Imagery Dataset (InMID)
- Immutable release: https://data.mendeley.com/datasets/rjx76wd5v6/2
- Versioned DOI: doi:10.17632/rjx76wd5v6.2
- Licence: Creative Commons Attribution 4.0 International (CC BY 4.0)
- Creators, in registry order: I Made Agus Wirawan; I Gede Mahendra Darmawiguna; Dechrit Maneetham; Padma Nyoman Crisnapati; Yamin Thwe
