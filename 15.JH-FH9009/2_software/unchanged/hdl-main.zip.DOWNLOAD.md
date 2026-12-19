# hdl-main.zip, replaced by a download link and the vendor's changes

Despite the folder name `unchanged`, this archive is not a clean copy of the Analog Devices (ADI) HDL repository. It is an earlier snapshot of the vendor's work, with one project, `projects/adrv9009/zcu102`, set up for the XCZU15EG board. The newer projects for all boards are in `../hdl-main.tar.gz`. Use that archive unless you need this earlier state.

## How it differs from hdl-main.tar.gz

- The block design contains a logic analyzer core (`ila_0`), and `system_top.v` routes the reference clock `ref_clk` to it. Both are gone in the newer version. It looks like a debugging state.
- There is no `19eg` project, and `zc706` is the original ADI version without the changes for the ZYNQ7100 board.

## Original archive

- File name: `hdl-main.zip`
- Size: 613,394,641 bytes
- SHA-256: `f5fdc70368ce891ba65ebdffdac1cee2a009a70508098f52fa8b927762c6fedd`
- 8,850 files: 2,635 identical to the ADI commit, 4 changed by the vendor and 6,211 added. Of the added files, 5,642 are build output and are omitted here.

The exact file is in the unfiltered (PROCESSED) edition.

## Download

https://github.com/analogdevicesinc/hdl/archive/ce0a4c51b8e8fbef48e88b86443c30ad6c71aedc.zip

Commit `ce0a4c51b8e8fbef48e88b86443c30ad6c71aedc` of 2024-09-23, about 6.4 MB. The script downloads it. If you do it yourself, use this exact link, not a branch.

## Restore

The script needs Python 3 and no other packages. Extract `hdl-main.delta.zip` and run:

```sh
python3 hdl-main.delta/apply.py /path/to/work
```

It downloads the ADI archive, checks it, unpacks it as `hdl-main`, applies the patch, copies the added files and checks the result. An existing `hdl-main` is never overwritten. On Windows use a short target path. The script saves the archive in the target folder and reuses it on the next run. You can delete it afterwards.

Without internet access on this computer, download the archive elsewhere and pass it to the script:

```sh
python3 hdl-main.delta/apply.py /path/to/work --archive ce0a4c51b8e8fbef48e88b86443c30ad6c71aedc.zip
```

## Contents

| Path | What it is |
|---|---|
| `apply.py` | The script |
| `patches/0001-vendor-changes.patch` | The vendor's changes to 4 ADI files |
| `original/` and `modified/` | The same 4 files before and after the change |
| `added/` | 569 files the vendor archive has in addition: the Vivado project, block design, IP settings, packaged library IP, and the firmware (`system_top.bit`, two different `system_top.xsa`, two `.ltx` probe files) |
| `RESULT.sha256` | Checksums of all 573 changed and added files |
| `OMITTED.tsv` | Every omitted file with size and SHA-256 |

Omitted are the folders `ipcache`, `*.gen`, `*.runs`, `*.cache`, `*.ip_user_files`, `*.hw`, and logs, journals and lock files. The firmware files from `*.runs` are kept.

## Open the project

APPROXIMATE, not tested. Open `projects/adrv9009/zcu102/adrv9009_zcu102.xpr` in Vivado 2023.1 and run Generate Bitstream. The part is already set to `xczu15eg-ffvb1156-2-i`. Do not rebuild with `make`: the ADI scripts choose the part of the ZCU102 board from the project name.

## What was checked

The script was run on 2026-12-19, both with its own download from GitHub and with `--archive`. All 3,208 resulting files have the same contents as in the vendor archive. 421 ADI files differ only in the executable flag, where the script follows ADI.
