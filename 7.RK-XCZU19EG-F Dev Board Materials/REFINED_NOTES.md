# RK-XCZU19EG-F development board

Start with the Quick Start and the User Manual. English PDF and Markdown editions and the original documents are included. The vendor supplied no source code collection and no tutorials for this board. The two folders for them, `3_source_code` and `4_Documentation & Tutorials`, are empty in the vendor share and are not present here. The tutorials for the other boards in this repository cover the same tools.

Use Vivado 2023.1. Version 2023.2 or later must not be used with this board because of its flash memory.

## Where to start

| You want to | Use |
|---|---|
| Test the 25G transceivers | The bitstream in `5_Factory Image/ibert_gty.zip` |
| Show the camera picture on a PC over PCIe | `BOOT.bin` in `5_Factory Image/mipi_pcie.zip` and the Windows program in `mipi_pcie Host Software.zip` |
| Measure the PCIe speed | The bitstream in `5_Factory Image/pcie_test.zip` and the Windows program `pcie_speed_boxed.exe` |
| Change the factory design | `5_Factory Image/image_19eg/image_19eg.zip` and `PWM_2.0.zip` |
| Build Linux for the board | `5_Factory Image/image_19eg/image_19eg.bsp` |
| Use an AD9361 module | `6_FMC Daughter Cards & Modules/FMCOMMS3 AD9361`: one Vivado project and one BSP for each of the connectors FMC1 and FMC2 |
| Design your own carrier board | `2_Hardware/3_Files for Custom Carrier Boards` |

The archives keep sources, project files, IP settings and firmware. REGENERATE.md inside each archive explains how to use and rebuild the project and where the custom IP cores are. OMITTED.tsv lists what was left out. No project was built and nothing was tested on hardware for this edition.

## What differs from the original

"Original" means the complete English edition before the reduction.

| File | Original bytes | Here, bytes | Treatment |
|---|---:|---:|---|
| `5_Factory Image/ibert_gty.zip` | 647,332,149 | 2,221,340 | Build output removed, firmware kept. See REGENERATE.md inside |
| `5_Factory Image/image_19eg/image_19eg.zip` | 408,217,898 | 4,177,011 | Build output removed, firmware kept. See REGENERATE.md inside |
| `5_Factory Image/mipi_pcie.zip` | 1,382,316,021 | 19,179,541 | Build output removed, firmware kept. See REGENERATE.md inside |
| `5_Factory Image/pcie_test.zip` | 653,308,283 | 3,450,516 | Build output removed, firmware kept. See REGENERATE.md inside |
| `6_FMC Daughter Cards & Modules/FMCOMMS3 AD9361/vivado/fmc1-ad9361.zip` | 223,997,030 | 2,603,844 | Build output removed, firmware kept. See REGENERATE.md inside |
| `6_FMC Daughter Cards & Modules/FMCOMMS3 AD9361/vivado/fmc2-ad9361.zip` | 224,087,478 | 2,599,884 | Build output removed, firmware kept. See REGENERATE.md inside |
| `5_Factory Image/image_19eg/image_19eg.img` | 4,194,304,000 | 2,086 | Omitted because of its size. See DOWNLOAD.md |
| `6_FMC Daughter Cards & Modules/FMCOMMS3 AD9361/linux/fmc1_ad9361.img` | 3,221,225,472 | 1,672 | Omitted because of its size. See DOWNLOAD.md |
| `6_FMC Daughter Cards & Modules/FMCOMMS3 AD9361/linux/fmc2_ad9361.img` | 3,221,225,472 | 1,672 | Omitted because of its size. See DOWNLOAD.md |
| `6_FMC Daughter Cards & Modules/FMCOMMS3 AD9361/linux/linux-main.zip` | 277,380,034 | 34,793 | Download link, plus the differences, patches and a restore script |

Backups of the source images of the two manuals are also omitted. All other files are unchanged.

## Section sizes

The repository FILELIST.txt provides the SHA-256 of every delivered file.

| Folder | Original bytes | Here, bytes |
|---|---:|---:|
| 1_User Manual | 19,176,986 | 17,850,562 |
| 2_Hardware | 62,770,764 | 62,770,764 |
| 5_Factory Image | 7,373,046,361 | 116,599,933 |
| 6_FMC Daughter Cards & Modules | 7,179,738,837 | 17,068,848 |
| **Total, with this file** | **14,634,732,948** | **214,293,885** |
