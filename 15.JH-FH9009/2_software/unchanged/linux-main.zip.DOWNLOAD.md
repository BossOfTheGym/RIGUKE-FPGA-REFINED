# linux-main.zip, replaced by a download link and a patch

`linux-main.zip` is the kernel source tree for the three PetaLinux BSPs of this module. It is the Analog Devices (ADI) kernel 6.1 at one fixed commit plus 28 small files left by the vendor's PetaLinux build. The ADI part can be downloaded, so this edition keeps only the 28 files and a script that puts everything back.

## Original archive

- File name: `linux-main.zip`
- Size: 277,380,034 bytes
- SHA-256: `85c437aef9d2d72bf0401f88dd4b74576831df813bc656e82c66af3b90a33e10`
- 80,453 files, of which 80,425 are identical to the ADI commit and 28 were added. No ADI file was changed or removed.

The exact file is in the unfiltered (PROCESSED) edition.

## Download

https://github.com/analogdevicesinc/linux/archive/0b3d96fbc075ccd36593cbed0825154e7ef8a17e.zip

Commit `0b3d96fbc075ccd36593cbed0825154e7ef8a17e` of 2024-09-20, about 278 MB. The script downloads it. If you do it yourself, use this exact link. The `main` branch has moved on since then. GitHub may produce a ZIP with a different checksum, so the script checks the git tree hash of the contents instead.

## Restore on Linux

The script needs Python 3 and no other packages. Extract `linux-main.delta.zip` and run:

```sh
python3 linux-main.delta/apply.py linux /path/to/work
```

It downloads the ADI archive, checks it, unpacks it as `linux-main`, applies the patch and checks the result. An existing `linux-main` is never overwritten. The script saves the archive in the target folder and reuses it on the next run. You can delete it afterwards.

Without internet access on this computer, download the archive elsewhere and pass it to the script:

```sh
python3 linux-main.delta/apply.py linux /path/to/work --archive 0b3d96fbc075ccd36593cbed0825154e7ef8a17e.zip
```

## Set the kernel path in a PetaLinux project

The BSPs point to a folder on the vendor's computer, for example `/home/riguke/jhhh/15.FH9009/19eg-fmc1/linux-main`. Create the project from the BSP, then run:

```sh
petalinux-create -t project -s 19eg-fmc1.bsp -n 19eg-fmc1
python3 linux-main.delta/apply.py bsp 19eg-fmc1 --linux /path/to/work/linux-main
```

The board is taken from the project folder name. For any other folder name add `--board 19eg-fmc1`, `--board xczu15eg` or `--board zynq7100`. Two settings change:

- `CONFIG_SUBSYSTEM_COMPONENT_LINUX__KERNEL_NAME_EXT_LOCAL_SRC_PATH` in `project-spec/configs/config`
- `CONFIG_EXTRA_FIRMWARE_DIR` in a kernel `user_*.cfg` file

Run this once per project. If the kernel folder moves later, edit the two lines by hand.

## Contents

| Path | What it is |
|---|---|
| `apply.py` | The script |
| `patches/0001-petalinux-metadata.patch` | Adds 26 files: kernel configuration fragments and build metadata |
| `patches/0002-vendor-oe-links.patch` | Adds `oe-logs` and `oe-workdir`, two symbolic links to the vendor's computer. They are broken elsewhere, so they are added only with `--with-oe-links` |
| `files/` | The same 26 files as they are in the vendor archive, and the link targets in `oe-links.txt` |
| `bsp/BOARD/original/` | The two settings files of each BSP before the change |
| `bsp/BOARD/linux-main-path.patch` | The path change. The script replaces `@LINUX_MAIN@` with your folder |
| `RESULT.sha256` | Checksums of the added files |

The four `user_*.cfg` files in `files/.kernel-meta/configs/` show the kernel options the vendor added: ADI converter drivers, DMA and NVMe. PetaLinux normally writes the `.kernel-meta` folder itself during a build.

`patches/` also works with `git apply`.

## What was checked

The script was run on 2026-12-19, both with its own download from GitHub and with `--archive`. With `--with-oe-links` the result matched all 80,453 files of the vendor archive, including modes and links. The path patch was applied to the contents of all three BSPs. No PetaLinux build was run.
