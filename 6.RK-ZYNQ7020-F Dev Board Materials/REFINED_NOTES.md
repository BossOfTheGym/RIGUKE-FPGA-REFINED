# RK-ZYNQ7020-F development board

Start with the User Manual. The tutorials cover environment setup, FPGA designs, Vitis software and PetaLinux. English PDF and Markdown editions and the original documents are included. Backups of the source images remain in the unfiltered (PROCESSED) edition.

## Linux and factory software

- The PetaLinux installer, download mirror, shared state cache and `sdk.sh` are omitted because of their size (about 69 GB). DOWNLOAD.md notes in `3_source_code/Petalinux` identify each file. The BSP files of the board are included.
- Both SD card images are omitted. Their DOWNLOAD.md notes give sizes and checksums. The complete root filesystems cannot be rebuilt from the included projects alone.
- The kernel sources and the Debian root filesystem are split into parts below 100 MB. Follow the JOIN.md notes before extraction. The kernel copy in `5_Factory Image` is identical to the one in `3_source_code/Petalinux`.

## Archive guide

Project archives keep sources, constraints, scripts, project files, block designs, IP configurations and custom IP. Generated products, IDE state, logs and compiled programs are omitted. Each REGENERATE.md gives a recovery procedure and lists the omitted files with checksums. Rebuild steps are approximate. No builds or hardware tests were performed. Seven archives with external or unusual IP paths also keep their hardware export (.xsa). The Windows programs PCtoLCD2002, Image2Lcd, iperf and the vendor's network upgrade program are replaced by REMOVED notes.

| Archive | Original bytes | Here, bytes | Treatment |
|---|---:|---:|---|
| `2_Hardware/2_Chip Datasheets/LCD/02-1.47IPS Program Source Code.zip` | 44,299,114 | 11,190,603 | See REGENERATE.md |
| `2_Hardware/2_Chip Datasheets/LCD/03-LCD Bitmap Conversion Tutorial.zip` | 2,721,340 | 2,078,408 | See REMOVED.md |
| `2_Hardware/2_Chip Datasheets/LCD/04-Sample Images.zip` | 3,956 | 3,956 | Unchanged |
| `3_source_code/Petalinux/linux-xlnx-xlnx_rebase_v6.1_LTS_2023.1.zip` | 277,421,414 | 277,421,414 | 3 parts, see JOIN.md |
| `3_source_code/RK_XC7020_LINUX_Project.zip` | 267,319,095 | 13,642,004 | See REGENERATE.md |
| `3_source_code/RK_XC7Z020_FPGA_DEMO.zip` | 615,937,622 | 405,886 | See REGENERATE.md |
| `3_source_code/RK_XC7Z020_VITIS_DEMO.zip` | 889,455,897 | 19,768,319 | See REGENERATE.md |
| `5_Factory Image/factory/linux/linux-xlnx-xlnx_rebase_v6.1_LTS_2023.1.zip` | 277,421,414 | 0 | Duplicate, see DEDUPE.md |
| `5_Factory Image/factory/vivado/image_7020.zip` | 185,236,874 | 1,386,036 | See REGENERATE.md |
| `5_Factory Image/vdma_mipi/an5641_mipi_hdmi.zip` | 162,761,098 | 1,155,441 | See REGENERATE.md |
| `5_Factory Image/vdma_mipi/an5641_mipi_hdmi_vitis.zip` | 21,218,255 | 225,612 | See REGENERATE.md |
| `7_FMC Daughter Cards & Modules/AD9361/linux/linux-main.zip` | 277,369,141 | 277,369,141 | 3 parts, see JOIN.md |
| `7_FMC Daughter Cards & Modules/AD9361/vivado/fmc_ad9361_7020.zip` | 101,741,986 | 1,142,501 | See REGENERATE.md |
| `8.Community Contributions/ALINX OV5641(MIPI)+HDMI/ov5640_mipi_vdma_hdmi.zip` | 346,055,653 | 1,786,805 | See REGENERATE.md |
| `8.Community Contributions/ALINX WM8731/sd_axi_wm8731.zip` | 144,458,821 | 50,478,601 | See REGENERATE.md |
| `8.Community Contributions/Little Panda Dual Camera+HDMI/0v5640_vdma_hdmi.zip` | 265,566,896 | 1,822,825 | See REGENERATE.md |
| `8.Community Contributions/zynq Camera Design based on ov5640(mipi) Image Capture/mipi_vdma_hdmi_take_photo1920x1080.zip` | 245,117,643 | 1,725,550 | See REGENERATE.md |
| `3_source_code/Petalinux/debian_rootfs.tar.gz` | 477,366,659 | 477,366,659 | 6 parts, see JOIN.md |

## Section sizes

The table includes archive notes. The total includes this index. The repository FILELIST.txt provides the SHA-256 of every delivered file.

| Folder or file | Original bytes | Here, bytes |
|---|---:|---:|
| 1_User Manual | 20,001,097 | 18,541,090 |
| 2_Hardware | 171,097,685 | 137,346,029 |
| 3_source_code | 71,265,108,178 | 812,637,354 |
| 4_Documentation & Tutorials | 199,950,437 | 180,778,461 |
| 5_Factory Image | 4,559,576,501 | 10,809,817 |
| 7_FMC Daughter Cards & Modules | 4,286,889,880 | 281,395,165 |
| 8.Community Contributions | 1,007,610,269 | 62,226,258 |
| About Development Environment Setup.txt | 130 | 130 |
| **Total** | **81,510,234,177** | **1,503,738,642** |
