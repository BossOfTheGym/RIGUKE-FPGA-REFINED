# Open-source boards

Design files of five small boards that the vendor published as open source. Most of them are FMC modules for the RIGUKE development boards.

| Folder | Board | What is inside |
|---|---|---|
| `2.JTAG-HS3` | USB JTAG adapter with the FT232HL chip | Schematic, Altium project, program that writes the JTAG-HS3 identity to the board |
| `3.FMC-AD9361` | FMC module with the AD9361 transceiver | Altium project, gerber files, Analog Devices reference designs, SDR# receiver program |
| `4.RK-FMC-SFP+` | FMC module with SFP+ connectors | Altium projects V1.0 (lanes DP0-3) and V2.0 (lanes DP4-7). V2.0 is a variant, not an upgrade |
| `12.FL1010` | FMC module with SMA connectors for one transceiver lane | Schematic, drawings, Altium project, IBERT link test for the XCZU15EG |
| `13.FL4322` | FMC module with the AD9643 ADC and the AD9122 DAC | Schematic, Altium project, gerber files, sine-wave demo for the XCZU19EG |

The vendor states that the specifications of `3.FMC-AD9361` and `13.FL4322` were not tested and that the basic functions work. No project was built and nothing was tested on hardware for this edition.

Altium files are unchanged. The Chinese text inside them is translated in the NOTES.md file next to each project.

## Download sites of the third-party programs

| Program | Site |
|---|---|
| SDR# | https://airspy.com/download/ (current builds only, the folder here holds build 1.0.0.1716) |
| PlutoSDR plugin 0.5.4 for SDR# | https://github.com/Manawyrm/sdrsharp-plutosdr/releases/tag/v0.5.4 |
| DigilentFTDIConfig.exe | No official download site was found |

## What differs from the original

| File | Original bytes | Here, bytes | Treatment |
|---|---:|---:|---|
| `12.FL1010/XCZU15EG.zip` | 575,517,481 | 555,516 | Build output removed, firmware kept. See REGENERATE.md inside |
| `13.FL4322/demo/fmcadda_9643_9122_sinewave_demo_for_zu19eg_fmc2.zip` | 87,348,925 | 2,280,467 | Build output removed, firmware kept. See REGENERATE.md inside |
| `3.FMC-AD9361/Reference/ad-fmcomms3-ebz-designsupport.zip` | 2,158,308 | 269 | Omitted, the unpacked folder has the same files. See DEDUPE.md |
| `3.FMC-AD9361/Reference/ad-fmcomms5-ebz-designsupport.zip` | 5,253,693 | 269 | Omitted, the unpacked folder has the same files. See DEDUPE.md |
| `3.FMC-AD9361/Reference/sdrsharp-x86-noskin.zip` | 2,963,377 | 249 | Omitted, the unpacked folder has the same files. See DEDUPE.md |

"Original" in this file means the complete English edition before the reduction. `AD9361_cn.pdf` is the official Chinese data sheet. The link to the English one is in the note next to it.

## Section sizes

The repository FILELIST.txt provides the SHA-256 of every delivered file.

| Folder | Original bytes | Here, bytes |
|---|---:|---:|
| 2.JTAG-HS3 | 8,154,578 | 8,154,578 |
| 3.FMC-AD9361 | 93,103,679 | 82,729,170 |
| 4.RK-FMC-SFP+ | 21,258,429 | 21,258,429 |
| 12.FL1010 | 607,677,266 | 32,715,301 |
| 13.FL4322 | 106,677,264 | 21,608,263 |
| **Total, with this file** | **836,871,216** | **166,468,776** |
