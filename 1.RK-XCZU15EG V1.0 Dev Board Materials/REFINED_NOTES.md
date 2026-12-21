# RK-XCZU15EG-F V1.0 development board

Start with `RK-XCZU15EG-F V1.0 Development Board - Read Before Purchase` and the User Manual. The tutorials in `4_Documentation & Tutorials` cover FPGA designs, Vitis software and PetaLinux. English PDF and Markdown editions and the original documents are included. Backups of the source images of the documents remain in the unfiltered (PROCESSED) edition.

The vendor used Vivado, Vitis and PetaLinux 2020.2. Do not use Vivado 2023.2 or later with this board, because of its MX25U51245G flash memory.

## Where to start

| You want to | Use |
|---|---|
| Learn the board | `1_User Manual` |
| Design your own carrier board | `2_Hardware` |
| Follow the FPGA tutorial | `RK_15EG_FPGA.pdf` and `3_source_code/RIGUKE-ZU15EG-FPGA-DEMO.zip` |
| Follow the Vitis tutorial | `RK_15EG_Vitis.pdf` and `3_source_code/RIGUKE-ZU15EG-VITIS-DEMO_V0.1.zip` |
| Follow the Linux tutorial | `RK_15EG_Linux.pdf`, `3_source_code/RIGUKE-ZU15EG-LINUX-DEMO.zip` and the kernel and U-Boot sources in `3_source_code/petalinux_tool` |
| Change or rebuild the factory image | `5_Factory Image`: `vivado.zip`, `petalinux.zip` and `image_15eg.bsp` |
| Configure the AD9523-1 clock chip | `5_Factory Image/PLL` with its guide |
| Use the FMC-AD9361 card | `7_FMC Daughter Cards & Modules/rk-fmc-ad9361` |

## Linux and factory software

- The PetaLinux download mirror and shared state cache, the vendor's SDK installer and the Ubuntu 18.04.2 installer are omitted because of their size (about 70 GB). DOWNLOAD.md notes in `3_source_code/petalinux_tool` identify each file.
- The factory SD image and the SD image of the AD9361 card are omitted. Their DOWNLOAD.md notes give sizes and checksums. The complete root filesystems cannot be rebuilt from the included projects alone.
- The kernel sources are split into parts below 100 MB. Follow the JOIN.md notes before extraction. The kernel and U-Boot archives in `5_Factory Image` are identical to the ones in `3_source_code/petalinux_tool` and are replaced by DEDUPE.md notes. The kernel of the AD9523-1 configuration is reduced to its differences from the Xilinx kernel.
- The archive `rk-fmc-ad9361.zip` is unpacked into the folder `rk-fmc-ad9361`, because its kernel had to be split. See `rk-fmc-ad9361.NOTES.md`.

## Archive guide

Project archives keep sources, constraints, scripts, project files, block designs, IP settings, custom IP, bitstreams, hardware exports and boot images. Generated products, IDE state, logs and prebuilt Linux images are omitted. REGENERATE.md in each archive describes the rebuild, OMITTED.tsv lists the omitted files with checksums. Rebuild steps are approximate. No builds or hardware tests were performed. The Windows programs (`imageUSB.exe`, the vendor's network upgrade program in the Vitis demos and SDR#) are kept as supplied.

| File | Original bytes | Here, bytes | Treatment |
|---|---:|---:|---|
| `3_source_code/RIGUKE-ZU15EG-FPGA-DEMO.zip` | 1,245,090,751 | 3,550,496 | Build output removed, see REGENERATE.md inside |
| `3_source_code/RIGUKE-ZU15EG-LINUX-DEMO.zip` | 1,861,574,092 | 65,199,452 | Build output removed, see REGENERATE.md inside |
| `3_source_code/RIGUKE-ZU15EG-VITIS-DEMO_V0.1.zip` | 2,055,557,700 | 63,516,800 | Build output removed, see REGENERATE.md inside |
| `3_source_code/petalinux_tool/downloads_2020.2.tar.gz` | 38,661,888,105 | 938 | Omitted because of its size, see DOWNLOAD.md |
| `3_source_code/petalinux_tool/linux-xlnx-xilinx-v2020.2.zip` | 214,024,095 | 214,024,095 | Split, see JOIN.md |
| `3_source_code/petalinux_tool/sdk.sh` | 2,193,463,446 | 736 | Omitted because of its size, see DOWNLOAD.md |
| `3_source_code/petalinux_tool/sstate_aarch64_2020.2.tar.gz` | 27,787,794,376 | 972 | Omitted because of its size, see DOWNLOAD.md |
| `3_source_code/petalinux_tool/ubuntu-18.04.2-desktop-amd64.iso` | 1,996,488,704 | 751 | Omitted because of its size, see DOWNLOAD.md |
| `5_Factory Image/PLL/linux/linux-ad9523-1-v2020.2.zip` | 218,372,232 | 63,552 | Differences only, see NOTES.md |
| `5_Factory Image/image_rk15eg.img` | 3,904,897,024 | 975 | Omitted because of its size, see DOWNLOAD.md |
| `5_Factory Image/linux-xlnx-xilinx-v2020.2.zip` | 214,024,095 | 268 | Duplicate, see DEDUPE.md |
| `5_Factory Image/petalinux.zip` | 255,452,201 | 8,908,903 | Build output removed, see REGENERATE.md inside |
| `5_Factory Image/u-boot-xlnx-xilinx-v2020.2.zip` | 27,441,143 | 226 | Duplicate, see DEDUPE.md |
| `5_Factory Image/vivado.zip` | 52,214,218 | 1,744,515 | Build output removed, see REGENERATE.md inside |
| `7_FMC Daughter Cards & Modules/rk-fmc-ad9361/linux/linux-adi-xilinx-2020.1.zip` | 217,057,208 | 217,057,208 | Split, see JOIN.md |
| `7_FMC Daughter Cards & Modules/rk-fmc-ad9361/rk-fmc-ad9361.img` | 3,904,897,024 | 766 | Omitted because of its size, see DOWNLOAD.md |
| `7_FMC Daughter Cards & Modules/rk-fmc-ad9361/vivado/hdl-main.zip` | 705,593,277 | 10,025,077 | Build output removed, see REGENERATE.md inside |
| `7_FMC Daughter Cards & Modules/rk-fmc-ad9361/vivado/rk-fmc-ad9361.zip` | 188,452,091 | 2,461,921 | Build output removed, see REGENERATE.md inside |

"Original" means the complete English edition before the reduction. For files inside `rk-fmc-ad9361` it is the file inside `rk-fmc-ad9361.zip`. Backups of the source images of the documents are also omitted. All other files are unchanged.

## Section sizes

The total includes this file. The repository FILELIST.txt provides the SHA-256 of every delivered file.

| Folder or file | Original bytes | Here, bytes |
|---|---:|---:|
| 1_User Manual | 24,892,386 | 22,855,466 |
| 2_Hardware | 252,969,904 | 252,969,904 |
| 3_source_code | 76,043,332,244 | 373,744,966 |
| 4_Documentation & Tutorials | 145,568,357 | 126,527,530 |
| 5_Factory Image | 4,784,981,829 | 122,573,204 |
| 6_Reference | 8,558,221 | 8,558,221 |
| 7_FMC Daughter Cards & Modules | 1,459,689,740 | 240,288,617 |
| About Development Environment Setup.txt | 155 | 155 |
| RK-XCZU15EG-F V1.0 Development Board - Read Before Purchase.md | 3,423 | 3,423 |
| RK-XCZU15EG-F V1.0 Development Board - Read Before Purchase.orig.pdf | 93,409 | 93,409 |
| RK-XCZU15EG-F V1.0 Development Board - Read Before Purchase.pdf | 28,006 | 28,006 |
| **Total** | **82,720,117,674** | **1,147,649,177** |
