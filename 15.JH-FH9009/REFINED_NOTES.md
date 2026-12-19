# JH-FH9009 module (ADRV9009)

FMC module with the Analog Devices ADRV9009 transceiver. This section has the schematic, the dimension drawing, projects for three RIGUKE boards, ready-made firmware and the vendor's test screenshots. There is no user manual in the vendor share.

## Where to start

| You want to | Use |
|---|---|
| Run the module without an operating system | `2_software/image/BOARD/noos/BOOT.BIN` |
| Run Linux | the files in `2_software/image/BOARD/linux`. The SD card layout is described in the DOWNLOAD.md note there |
| Change the FPGA design | `2_software/hdl-main.tar.gz` and its REGENERATE.md |
| Change the program without an operating system | `2_software/no-OS-2022_R2.tar.gz` and its REGENERATE.md |
| Rebuild Linux | the BSP of your board and `2_software/unchanged/linux-main.delta.zip`, which restores the kernel sources |

| Board | FPGA project | no-OS project | PetaLinux BSP |
|---|---|---|---|
| RK-XCZU15EG | `projects/adrv9009/zcu102` | `projects/adrv9009` | `xczu15eg.bsp` |
| RK-XCZU19EG, connector FMC1 | `projects/adrv9009/19eg` | `projects/adrv9009-19eg` | `19eg-fmc1.bsp` |
| RK-ZYNQ7100 | `projects/adrv9009/zc706` | `projects/adrv9009-7100` | `zynq7100.bsp` |

The tools were version 2023.1. No project was built and nothing was tested on hardware for this edition.

## What differs from the original

| File | Original bytes | Here, bytes | Treatment |
|---|---:|---:|---|
| `2_software/hdl-main.tar.gz` | 1,491,446,364 | 27,781,296 | Build output removed, firmware kept. See REGENERATE.md |
| `2_software/no-OS-2022_R2.tar.gz` | 283,967,935 | 42,305,201 | Build output removed, firmware kept. See REGENERATE.md |
| `2_software/image/RK-XCZU15EG/linux/image_fh9009_xczu15eg.img` | 3,145,728,000 | 1,408 | Omitted because of its size. See DOWNLOAD.md |
| `2_software/image/RK-XCZU19EG FMC1/linux/image_fh9009_xczu19eg.img` | 3,145,728,000 | 1,319 | Omitted because of its size. See DOWNLOAD.md |
| `2_software/image/RK-ZYNQ7100/linux/image_fh9009_zynq7100.img` | 3,145,728,000 | 1,319 | Omitted because of its size. See DOWNLOAD.md |
| `2_software/image/RK-XCZU15EG/linux/rootfs.tar.gz` | 174,761,468 | 174,761,468 | Unchanged, split into 2 parts. See JOIN.md |
| `2_software/unchanged/no-OS-2022_R2.zip` | 34,037,922 | 1,966 | Stock ADI sources. See DOWNLOAD.md |
| `2_software/unchanged/linux-main.zip` | 277,380,034 | 40,020 | Download link, plus the differences, patches and a restore script |
| `2_software/unchanged/hdl-main.zip` | 613,394,641 | 9,960,167 | Download link, plus the differences, patches and a restore script |

All other files are unchanged. The Linux root filesystems and the ADI kernel contain translations and language data in Chinese that belong to the original open-source packages. They were left as they are.

## Section sizes

The repository FILELIST.txt provides the SHA-256 of every delivered file.

| Folder | Original bytes | Here, bytes |
|---|---:|---:|
| 1_hardware | 4,075,254 | 4,075,254 |
| 2_software | 12,607,877,614 | 550,570,323 |
| test | 1,600,574 | 1,600,574 |
| **Total, with this file** | **12,613,553,442** | **556,249,274** |
