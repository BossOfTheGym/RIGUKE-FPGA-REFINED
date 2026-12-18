# RK-ZYNQ7100-F development board

Use the Quick Start and User Manual first. The tutorials cover environment setup, FPGA designs and Vitis software. English Markdown, the PDF editions and the original technical documents are included. Source-image backups for the translation process remain in the unfiltered (PROCESSED) edition.

## Factory software

- The 3,904,897,024-byte factory SD image is available separately. See `5_Factory Image/linux/image_7100.img.DOWNLOAD.md` for identification, recovery and the SHA-256 checksum. The complete filesystem cannot be rebuilt from the included projects alone.
- The full Linux kernel ZIP is split into three consecutive parts. Follow the adjacent JOIN.md before extraction. No kernel files were removed. The supplied BSP is also intact.
- Some designs reference external packaged IP. Check the notes inside each archive before resetting generated directories. Five hardware exports are retained for the factory, FMC and camera projects with external dependencies. Shared HDL includes the PWM, clock, ADI and camera modules. The original drawing and its English DXF are both included.

## Archive guide

Nine project archives have been filtered. Each project has REGENERATE.md with a recovery procedure and original member checksums. Rebuild steps are approximate. No builds or hardware tests were performed. Build state, including implementation checkpoints, generated libraries, IDE history and simulation products, can be recovered exactly from the unfiltered edition.

The Vitis demo archive keeps the common PCIe host files in project 24. Projects 25 and 26 include pointers to that copy. The compiled host utilities have individual REMOVED notes. Driver components, custom installation files, source packages and the prebuilt simulation models in my_ip are retained. The Linux kernel and my_ip archives are unchanged after reassembly.

| Archive | Original bytes | Here, bytes | Treatment |
|---|---:|---:|---|
| `RK_XC7Z100_FPGA_DEMO.zip` | 562,894,519 | 937,950 | See project REGENERATE.md |
| `RK_XC7Z100_VITIS_DEMO.zip` | 2,082,694,290 | 26,628,380 | See project REGENERATE.md |
| `linux-xlnx-xlnx_rebase_v6.1_LTS_2023.1.zip` | 277,420,005 | 277,420,005 | Three parts, see JOIN.md |
| `image_7100.zip` | 227,331,125 | 1,727,940 | See project REGENERATE.md |
| `lwip.zip` | 25,851,175 | 1,967,275 | See project REGENERATE.md |
| `mipi_hdmi.zip` | 182,121,740 | 1,438,295 | See project REGENERATE.md |
| `pcie_hdmi_inout.zip` | 402,309,668 | 5,829,981 | See project REGENERATE.md |
| `fmc_ad9361_7100.zip` | 81,765,593 | 1,131,154 | See project REGENERATE.md |
| `PL hdmi outputs only one picture i.zip` | 113,374,427 | 431,152 | See project REGENERATE.md |
| `my_ip.zip` | 6,124,038 | 6,124,038 | Complete IP repository |
| `ov5640_dual(only for ALINX 40-pin dual camera).zip` | 222,183,670 | 1,468,807 | See project REGENERATE.md |

## Section sizes

The table includes archive notes. The total includes this index. The repository FILELIST.txt provides the SHA-256 of every delivered file.

| Folder or file | Original bytes | Here, bytes |
|---|---:|---:|
| 1_User Manual | 18,386,739 | 16,680,564 |
| 2_Hardware | 136,242,807 | 136,242,807 |
| 3_source_code | 2,645,593,647 | 27,568,470 |
| 4_Documentation & Tutorials | 141,369,900 | 130,057,939 |
| 5_Factory Image | 5,025,328,792 | 293,781,631 |
| 6_FMC Daughter Cards & Modules | 81,766,320 | 1,131,734 |
| 7_Community Contributions | 341,684,322 | 8,025,440 |
| About Development Environment Setup.txt | 131 | 131 |
| **Total** | **8,390,372,658** | **613,492,296** |
