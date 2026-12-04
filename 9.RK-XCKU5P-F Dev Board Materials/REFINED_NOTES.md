# REFINED notes - 9.RK-XCKU5P-F Dev Board Materials

Generated on 2026-11-24. This file indexes everything that was removed from or specially kept in the REFINED copy of this section. Member-level decisions are kept in the project's internal records (not published). (updated 2026-12-03) The post-close fixes of 2026-12-03 are described in the last section of this file.

## Purpose

REFINED is the PROCESSED (translated) section without binary build junk. It keeps what you need to build and use the board: sources, constraints, Tcl and build scripts, project files, documents, schematics and drawings. Compiled outputs that the included projects can regenerate were removed. Each removal has a note next to it. A loose file gets `<name>.DOWNLOAD.md`. Inside a zip, each project gets `REGENERATE.md` or `DOWNLOAD.md` next to the removed tree. Each note gives the size, sha256, reason and how to get the file back. The PROCESSED copy still holds every removed file.

## Rules applied (short)

- R1: drop only binary junk that is more likely unneeded than needed AND obtainable (download/regenerate); unclear cases are kept and logged as DIFFICULT.
- R2: never drop schematics or technical files (docs, sources, constraints, spreadsheets, datasheets).
- R3: a download instruction is VERIFIED only if the page was opened in a browser without login (dated); otherwise APPROXIMATE with what was not checked.
- R4: tree mirrors PROCESSED (same names, files 644, dirs 755, no symlinks); removals get notes; this file indexes them.
- R5: keep translated .pdf/.md/assets and original *.orig.pdf / *.orig.xls; drop *.orig.* image copies inside *.assets (processing artefacts).
- R6: zips stay zips; repacked with untouched members raw-identical, notes added inside the zip next to each dropped tree.
- R7: duplicates inside this section keep one copy plus a pointer note; no dedupe across sections.
- R8: no Vivado builds were run; regeneration notes name tool + version read from project files and are APPROXIMATE (rebuild not executed); hand-edited files under .gen were checked and kept.
- R9: every keep/drop/dedupe decision is recorded in the project's internal records (not published).
- R10: the section file list is in `FPGA-REFINED/FILELIST.txt` (lines starting with this section's folder name).
- R11: APPROXIMATE download sources were re-opened in a browser without login (see below).
- R12: size comparison PROCESSED vs REFINED (see below).
- R13: keep only what the project builds from; regenerable compiled objects (.dcp, .obj/.o, bit/bin/mcs/xsa/elf, IP/.gen/.cache/.runs outputs, Qt/VS build dirs) are dropped; prebuilt binaries with no source in this section are kept with a 'prebuilt, no source' note. (updated 2026-12-03) Exception (user ruling R-C): the compiled vendor host programs (Qt) and their build intermediates are removed from REFINED and replaced by `<name>.REMOVED.md`; PROCESSED keeps them unchanged with a sidecar note.
- R14: `5_Factory Image/program ku5p/download.bit` is kept as-is (flash the factory image without Vivado) with `download.bit.NOTE.md`.

## Size: PROCESSED vs REFINED

| Subfolder | PROCESSED files | PROCESSED bytes | REFINED files | REFINED bytes | REFINED/PROCESSED |
|---|---:|---:|---:|---:|---:|
| 1_User Manual | 67 | 11,393,463 (10.9 MiB) | 48 | 10,010,284 (9.5 MiB) | 87.86% |
| 2_Hardware | 11 | 11,325,663 (10.8 MiB) | 11 | 11,325,663 (10.8 MiB) | 100.00% |
| 3_source_code | 2 | 2,927,489,549 (2.73 GiB) | 2 | 5,985,557 (5.7 MiB) | 0.20% |
| 4_Documentation & Tutorials | 508 | 67,012,371 (63.9 MiB) | 376 | 59,621,719 (56.9 MiB) | 88.97% |
| 5_Factory Image | 10 | 2,003,484,251 (1.87 GiB) | 8 | 23,078,577 (22.0 MiB) | 1.15% |
| 6_Temporary (tutorials not finished yet, see these projects) | 10 | 514,153,118 (490.3 MiB) | 5 | 2,982,286 (2.8 MiB) | 0.58% |
| **Total** | 608 | 5,534,858,415 (5.15 GiB) | 450 | 113,004,086 (107.8 MiB) | 2.04% |

REFINED counts exclude this REFINED_NOTES.md. File counts include the added notes (*.NOTE.md, *.NOTES.md, *.REMOVED.md). (updated 2026-12-03) Both tables were re-measured on 2026-12-03 after the post-close fixes; PROCESSED also changed (new sidecar notes, the DWG translation, R-D/R-G zip repacks, rebuilt PDFs).

| Zip | PROCESSED bytes | REFINED bytes | Entries P -> R | Removed files (uncompressed bytes) | REFINED md5 |
|---|---:|---:|---:|---:|---|
| 3_source_code/KU5P_DEMO.zip | 2,927,482,104 (2.73 GiB) | 5,982,502 (5.7 MiB) | 19457 -> 1703 | 13811 (5,549,213,462) | `947ba7c3baaf445b4c4e3dae0c082370` |
| 5_Factory Image/IP Used by the Image/03_ip.zip | 724,273,809 (690.7 MiB) | 10,397,400 (9.9 MiB) | 5262 -> 554 | 3723 (1,054,094,083) | `52005fdd0b36e6aeb38c32a859fb145b` |
| 5_Factory Image/ibert_ultrascale_gty_0_ex.zip | 258,847,147 (246.9 MiB) | 24,263 (23.7 KiB) | 495 -> 20 | 391 (389,953,894) | `2550ebfb4810e36a8af9a07fa591010a` |
| 5_Factory Image/image_ku5p Test Tool.zip | 43,095,816 (41.1 MiB) | - (removed 2026-12-03, see `image_ku5p Test Tool.zip.REMOVED.md`) | 50 -> 0 | 44 (whole zip) | - |
| 5_Factory Image/image_ku5p.zip | 966,030,162 (921.3 MiB) | 1,425,006 (1.4 MiB) | 5993 -> 803 | 3958 (1,568,754,507) | `120faad00fe98df590c6de707d02b660` |
| 6_Temporary (tutorials not finished yet, see these projects)/12_UDP_TEST.zip | 25,210,559 (24.0 MiB) | 62,269 (60.8 KiB) | 450 -> 37 | 339 (52,543,300) | `0bbae8c873b9f7ebf7f6a99a4504bc8c` |
| 6_Temporary (tutorials not finished yet, see these projects)/ddr4_0_ex.zip | 107,022,119 (102.1 MiB) | 2,704,680 (2.6 MiB) | 546 -> 54 | 356 (171,681,247) | `e0593801215b774ed758fe9a6a99c81f` |
| 6_Temporary (tutorials not finished yet, see these projects)/pcie_test.zip | 336,062,570 (320.5 MiB) | 41,117 (40.2 KiB) | 1517 -> 28 | 1095 (534,499,844) | `306dda29db19b467731fc034a6e6dca2` |
| 6_Temporary (tutorials not finished yet, see these projects)/top_sd_rw ku5p.zip | 11,344,156 (10.8 MiB) | 172,761 (168.7 KiB) | 276 -> 23 | 201 (33,969,497) | `a750ca14bc87bec72719fee432003aef` |

(updated 2026-12-04) Sizes and md5s re-measured on 2026-12-04, after the text of the notes inside the REFINED zips was edited to remove internal project references (only note members changed; all other members are raw-identical). (updated 2026-12-03) Zip table re-measured on 2026-12-03: 'Removed files' = PROCESSED file members whose name is not in the REFINED zip (uncompressed bytes). For `top_sd_rw ku5p.zip` this includes the PROCESSED-only `SD Card Read-Write Test.orig.vsdx` (R-G); for `KU5P_DEMO.zip` the 2026-11-24 count was 13607; the 2026-12-03 drops removed 206 files from the REFINED zip, 204 of them PROCESSED members and 2 the REFINED-only `PREBUILT_NO_SOURCE.md` notes (never in PROCESSED), so 13607 + 204 = 13811.

## 1_User Manual, 2_Hardware, 4_Documentation & Tutorials

All files are copied unchanged (md5 equal to PROCESSED). That includes the translated PDFs, the Markdown sources, the original PDFs (`*.orig.pdf`), the spreadsheets with their originals (`*.orig.xls`) and the AutoCAD drawing (`.DWG`). The only removals are the pre-repaint original image copies inside the `*.assets` folders (R5). They are processing artefacts and no .md or .pdf references them. They stay in PROCESSED, so there is no per-file DOWNLOAD.md.

| Removed | Files | Bytes | Reason | Replacement |
|---|---:|---:|---|---|
| `1_User Manual/RK-XCKU5P-F V1.2 Development Board User Manual.assets/*.orig.*` | 19 | 1,383,179 | R5 processing artefact | PROCESSED copy |
| `4_Documentation & Tutorials/RK_KU5P.assets/*.orig.*` | 132 | 7,390,652 | R5 processing artefact | PROCESSED copy |

Image references checked: the User Manual .md references all 45 files of its .assets folder, and RK_KU5P.md references all 373 files of `RK_KU5P.assets` (371 Markdown image refs, plus `p72_img1.jpg` and `p72_img2.jpg`, which are used in a raw typst block for Fig 5-1). All references resolve in REFINED and none points to `*.orig.*`.

## 3_source_code: KU5P_DEMO.zip

Final zip md5 (updated 2026-12-04) `947ba7c3baaf445b4c4e3dae0c082370`, 1703 entries (after the post-close fixes; see the last section). Each project folder 01..13 in the zip has a `REGENERATE.md`. The Vivado and Vitis projects need 2023.1 (version read from the .xpr files). For the steps, open the project's REGENERATE.md. Two decisions were amended during review. The `06_DDR_AXI/Source/01_ip_core/ddr4_0/` IP output products were dropped: 206 files, 81,669,867 B, byte-identical to Vivado 2023.1 generated copies. `WdfCoinstaller01011.dll` is kept as a prebuilt binary with no source.

| Where | Removed group | Files | Bytes (uncompressed) | Note | Status |
|---|---|---:|---:|---|---|
| `KU5P_DEMO.zip!01_LED` | Bitstreams / flash images / XSA / ELF | 2 | 8,369,763 | `KU5P_DEMO.zip!01_LED/REGENERATE.md` | APPROXIMATE (rebuild not executed) |
| `KU5P_DEMO.zip!01_LED` | Vivado generated trees (.runs/.cache/.gen/.ip_user_files/.sim/.hw/.Xil) | 158 | 31,545,932 | `KU5P_DEMO.zip!01_LED/REGENERATE.md` | APPROXIMATE (rebuild not executed) |
| `KU5P_DEMO.zip!01_LED` | Vivado checkpoints (.dcp) | 1 | 63,794 | `KU5P_DEMO.zip!01_LED/REGENERATE.md` | APPROXIMATE (rebuild not executed) |
| `KU5P_DEMO.zip!02_key_led` | Bitstreams / flash images / XSA / ELF | 2 | 8,903,400 | `KU5P_DEMO.zip!02_key_led/REGENERATE.md` | APPROXIMATE (rebuild not executed) |
| `KU5P_DEMO.zip!02_key_led` | Vivado generated trees (.runs/.cache/.gen/.ip_user_files/.sim/.hw/.Xil) | 158 | 33,279,126 | `KU5P_DEMO.zip!02_key_led/REGENERATE.md` | APPROXIMATE (rebuild not executed) |
| `KU5P_DEMO.zip!02_key_led` | Vivado checkpoints (.dcp) | 1 | 20,119 | `KU5P_DEMO.zip!02_key_led/REGENERATE.md` | APPROXIMATE (rebuild not executed) |
| `KU5P_DEMO.zip!03_PLL` | Bitstreams / flash images / XSA / ELF | 1 | 4,368,856 | `KU5P_DEMO.zip!03_PLL/REGENERATE.md` | APPROXIMATE (rebuild not executed) |
| `KU5P_DEMO.zip!03_PLL` | Vivado generated trees (.runs/.cache/.gen/.ip_user_files/.sim/.hw/.Xil) | 242 | 37,409,161 | `KU5P_DEMO.zip!03_PLL/REGENERATE.md` | APPROXIMATE (rebuild not executed) |
| `KU5P_DEMO.zip!03_PLL` | Vivado checkpoints (.dcp) | 2 | 20,563 | `KU5P_DEMO.zip!03_PLL/REGENERATE.md` | APPROXIMATE (rebuild not executed) |
| `KU5P_DEMO.zip!04_UART` | Bitstreams / flash images / XSA / ELF | 2 | 8,206,302 | `KU5P_DEMO.zip!04_UART/REGENERATE.md` | APPROXIMATE (rebuild not executed) |
| `KU5P_DEMO.zip!04_UART` | Vivado generated trees (.runs/.cache/.gen/.ip_user_files/.sim/.hw/.Xil) | 252 | 35,185,523 | `KU5P_DEMO.zip!04_UART/REGENERATE.md` | APPROXIMATE (rebuild not executed) |
| `KU5P_DEMO.zip!04_UART` | Vivado checkpoints (.dcp) | 2 | 41,357 | `KU5P_DEMO.zip!04_UART/REGENERATE.md` | APPROXIMATE (rebuild not executed) |
| `KU5P_DEMO.zip!05_SD_card` | Bitstreams / flash images / XSA / ELF | 2 | 30,862,379 | `KU5P_DEMO.zip!05_SD_card/REGENERATE.md` | APPROXIMATE (rebuild not executed) |
| `KU5P_DEMO.zip!05_SD_card` | Vivado generated trees (.runs/.cache/.gen/.ip_user_files/.sim/.hw/.Xil) | 261 | 85,076,249 | `KU5P_DEMO.zip!05_SD_card/REGENERATE.md` | APPROXIMATE (rebuild not executed) |
| `KU5P_DEMO.zip!05_SD_card` | Vivado checkpoints (.dcp) | 2 | 110,966 | `KU5P_DEMO.zip!05_SD_card/REGENERATE.md` | APPROXIMATE (rebuild not executed) |
| `KU5P_DEMO.zip!06_DDR_AXI` | Bitstreams / flash images / XSA / ELF | 2 | 12,296,829 | `KU5P_DEMO.zip!06_DDR_AXI/REGENERATE.md` | APPROXIMATE (rebuild not executed) |
| `KU5P_DEMO.zip!06_DDR_AXI` | Vivado generated trees (.runs/.cache/.gen/.ip_user_files/.sim/.hw/.Xil) | 483 | 265,128,655 | `KU5P_DEMO.zip!06_DDR_AXI/REGENERATE.md` | APPROXIMATE (rebuild not executed) |
| `KU5P_DEMO.zip!06_DDR_AXI` | Vivado checkpoints (.dcp) | 2 | 7,386,411 | `KU5P_DEMO.zip!06_DDR_AXI/REGENERATE.md` | APPROXIMATE (rebuild not executed) |
| `KU5P_DEMO.zip!07_UDP_STACK` | Bitstreams / flash images / XSA / ELF | 2 | 30,862,379 | `KU5P_DEMO.zip!07_UDP_STACK/REGENERATE.md` | APPROXIMATE (rebuild not executed) |
| `KU5P_DEMO.zip!07_UDP_STACK` | Vivado generated trees (.runs/.cache/.gen/.ip_user_files/.sim/.hw/.Xil) | 396 | 290,199,025 | `KU5P_DEMO.zip!07_UDP_STACK/REGENERATE.md` | APPROXIMATE (rebuild not executed) |
| `KU5P_DEMO.zip!07_UDP_STACK` | Vivado checkpoints (.dcp) | 1 | 524,419 | `KU5P_DEMO.zip!07_UDP_STACK/REGENERATE.md` | APPROXIMATE (rebuild not executed) |
| `KU5P_DEMO.zip!08_IBERT` | Vivado generated trees (.runs/.cache/.gen/.ip_user_files/.sim/.hw/.Xil) | 486 | 299,261,115 | `KU5P_DEMO.zip!08_IBERT/REGENERATE.md` | APPROXIMATE (rebuild not executed) |
| `KU5P_DEMO.zip!09_Build_Driver` | Duplicate (R7) | 1 | 34,998,272 | `KU5P_DEMO.zip!09_Build_Driver/REGENERATE.md` | duplicate, kept copy byte-identical |
| `KU5P_DEMO.zip!09_Build_Driver` | VS/WDK driver build output + IDE caches | 229 | 181,130,120 | `KU5P_DEMO.zip!09_Build_Driver/REGENERATE.md` | APPROXIMATE (rebuild not executed) |
| `KU5P_DEMO.zip!10_PCIE_XDMA` | Bitstreams / flash images / XSA / ELF | 2 | 17,967,805 | `KU5P_DEMO.zip!10_PCIE_XDMA/REGENERATE.md` | APPROXIMATE (rebuild not executed) |
| `KU5P_DEMO.zip!10_PCIE_XDMA` | Vivado generated trees (.runs/.cache/.gen/.ip_user_files/.sim/.hw/.Xil) | 1242 | 718,812,580 | `KU5P_DEMO.zip!10_PCIE_XDMA/REGENERATE.md` | APPROXIMATE (rebuild not executed) |
| `KU5P_DEMO.zip!10_PCIE_XDMA` | Vivado checkpoints (.dcp) | 1 | 215,360 | `KU5P_DEMO.zip!10_PCIE_XDMA/REGENERATE.md` | APPROXIMATE (rebuild not executed) |
| `KU5P_DEMO.zip!10_PCIE_XDMA` | VS/WDK driver build output + IDE caches | 196 | 118,988,400 | `KU5P_DEMO.zip!10_PCIE_XDMA/REGENERATE.md` | APPROXIMATE (rebuild not executed) |
| `KU5P_DEMO.zip!11_PCIE_XDMA_rw_memory` | Bitstreams / flash images / XSA / ELF | 2 | 17,967,805 | `KU5P_DEMO.zip!11_PCIE_XDMA_rw_memory/REGENERATE.md` | APPROXIMATE (rebuild not executed) |
| `KU5P_DEMO.zip!11_PCIE_XDMA_rw_memory` | Vivado generated trees (.runs/.cache/.gen/.ip_user_files/.sim/.hw/.Xil) | 1242 | 718,812,580 | `KU5P_DEMO.zip!11_PCIE_XDMA_rw_memory/REGENERATE.md` | APPROXIMATE (rebuild not executed) |
| `KU5P_DEMO.zip!11_PCIE_XDMA_rw_memory` | Vivado checkpoints (.dcp) | 1 | 215,360 | `KU5P_DEMO.zip!11_PCIE_XDMA_rw_memory/REGENERATE.md` | APPROXIMATE (rebuild not executed) |
| `KU5P_DEMO.zip!11_PCIE_XDMA_rw_memory/Windows_APP` | Third-party runtime (Qt 6.7.2 / VC++ redist) | 485 | 129,209,648 | `KU5P_DEMO.zip!11_PCIE_XDMA_rw_memory/Windows_APP/DOWNLOAD.md` | APPROXIMATE (download pages VERIFIED 2026-11-24; file identity not checked) |
| `KU5P_DEMO.zip!11_PCIE_XDMA_rw_memory` | Compiled objects of the Qt-generated .cpp (updated 2026-12-03): the generated .cpp were removed too, see `Windows_APP/GENERATED_AND_OBJECTS.REMOVED.md` | 8 | 639,122 | `KU5P_DEMO.zip!11_PCIE_XDMA_rw_memory/REGENERATE.md` | APPROXIMATE (rebuild not executed) |
| `KU5P_DEMO.zip!12_PCIE_XDMA_GPIO` | Bitstreams / flash images / XSA / ELF | 2 | 17,967,805 | `KU5P_DEMO.zip!12_PCIE_XDMA_GPIO/REGENERATE.md` | APPROXIMATE (rebuild not executed) |
| `KU5P_DEMO.zip!12_PCIE_XDMA_GPIO` | Vivado generated trees (.runs/.cache/.gen/.ip_user_files/.sim/.hw/.Xil) | 1211 | 523,312,123 | `KU5P_DEMO.zip!12_PCIE_XDMA_GPIO/REGENERATE.md` | APPROXIMATE (rebuild not executed) |
| `KU5P_DEMO.zip!12_PCIE_XDMA_GPIO` | Vivado checkpoints (.dcp) | 1 | 261,468 | `KU5P_DEMO.zip!12_PCIE_XDMA_GPIO/REGENERATE.md` | APPROXIMATE (rebuild not executed) |
| `KU5P_DEMO.zip!13_IMX415_FH1159` | Bitstreams / flash images / XSA / ELF | 10 | 92,315,734 | `KU5P_DEMO.zip!13_IMX415_FH1159/REGENERATE.md` | APPROXIMATE (rebuild not executed) |
| `KU5P_DEMO.zip!13_IMX415_FH1159` | Vivado generated trees (.runs/.cache/.gen/.ip_user_files/.sim/.hw/.Xil) | 5525 | 1,560,743,800 | `KU5P_DEMO.zip!13_IMX415_FH1159/REGENERATE.md` | APPROXIMATE (rebuild not executed) |
| `KU5P_DEMO.zip!13_IMX415_FH1159` | Vivado checkpoints (.dcp) | 1 | 338,523 | `KU5P_DEMO.zip!13_IMX415_FH1159/REGENERATE.md` | APPROXIMATE (rebuild not executed) |
| `KU5P_DEMO.zip!13_IMX415_FH1159` | Vitis/BSP build output, IDE metadata | 782 | 102,737,631 | `KU5P_DEMO.zip!13_IMX415_FH1159/REGENERATE.md` | APPROXIMATE (rebuild not executed) |
| `KU5P_DEMO.zip!06_DDR_AXI` | IP output products | 206 | 81,669,867 | `KU5P_DEMO.zip!06_DDR_AXI/REGENERATE.md` | APPROXIMATE (rebuild not executed) |

## 5_Factory Image

Final md5s are in the size table above. `image_ku5p.zip` md5 is `120faad00fe98df590c6de707d02b660` (803 entries). `03_ip.zip` holds the MiLianKe IP sources. Only compiled and generated outputs were removed from each IP folder, and each of those folders has a `REGENERATE.md`. (updated 2026-12-03) `image_ku5p Test Tool.zip` was removed from REFINED (user ruling R-C, 2026-12-03); see `5_Factory Image/image_ku5p Test Tool.zip.REMOVED.md`. PROCESSED keeps it unchanged.

| Where | Removed group | Files | Bytes (uncompressed) | Note | Status |
|---|---|---:|---:|---|---|
| `03_ip.zip!03_ip/<IP folder> (27 IP folders)` | Vivado generated trees (.runs/.cache/.gen/.ip_user_files/.sim/.hw/.Xil) | 3619 | 980,030,804 | `03_ip.zip!03_ip/<IP folder>/REGENERATE.md` | APPROXIMATE (rebuild not executed) |
| `03_ip.zip!03_ip/<IP folder> (14 IP folders)` | Stale Vivado session artefacts (journal/log backups) | 56 | 73,392,962 | `03_ip.zip!03_ip/<IP folder>/REGENERATE.md` | APPROXIMATE (rebuild not executed) |
| `image_ku5p.zip!image_ku5p` | Vivado generated trees (.runs/.cache/.gen/.ip_user_files/.sim/.hw/.Xil) | 3450 | 1,492,148,989 | `image_ku5p.zip!image_ku5p/REGENERATE.md` | APPROXIMATE (rebuild not executed) |
| `image_ku5p.zip!image_ku5p` | Vitis/BSP build output, IDE metadata | 505 | 62,012,858 | `image_ku5p.zip!image_ku5p/REGENERATE.md` | APPROXIMATE (rebuild not executed) |
| `image_ku5p.zip!image_ku5p` | Bitstreams / flash images / XSA / ELF | 3 | 14,592,782 | `image_ku5p.zip!image_ku5p/REGENERATE.md` | APPROXIMATE (rebuild not executed) |
| `ibert_ultrascale_gty_0_ex.zip!ibert_ultrascale_gty_0_ex` | Vivado generated trees (.runs/.cache/.gen/.ip_user_files/.sim/.hw/.Xil) | 388 | 389,816,802 | `ibert_ultrascale_gty_0_ex.zip!ibert_ultrascale_gty_0_ex/REGENERATE.md` | APPROXIMATE (rebuild not executed) |
| `ibert_ultrascale_gty_0_ex.zip!ibert_ultrascale_gty_0_ex` | Vivado checkpoints (.dcp) | 1 | 16,626 | `ibert_ultrascale_gty_0_ex.zip!ibert_ultrascale_gty_0_ex/REGENERATE.md` | APPROXIMATE (rebuild not executed) |

## 6_Temporary

`ddr4_0_ex.zip` md5 is (updated 2026-12-04) `e0593801215b774ed758fe9a6a99c81f` (54 entries). `ddr4_test.mcs` and `ddr4_test.prm` are kept (KEEP-NOBIN). They come from an earlier build (2024-12-02) whose source state is not in this section, so they cannot be regenerated. (updated 2026-12-03) `pcie_speed.exe` was removed from REFINED (user ruling R-C, 2026-12-03); see `6_Temporary (tutorials not finished yet, see these projects)/pcie_speed.exe.REMOVED.md`. PROCESSED keeps it unchanged.

| Where | Removed group | Files | Bytes (uncompressed) | Note | Status |
|---|---|---:|---:|---|---|
| `12_UDP_TEST.zip!12_UDP_TEST` | Vivado generated trees (.runs/.cache/.gen/.ip_user_files/.sim/.hw/.Xil) | 338 | 52,541,620 | `12_UDP_TEST.zip!12_UDP_TEST/REGENERATE.md` | APPROXIMATE (rebuild not executed) |
| `ddr4_0_ex.zip!ddr4_0_ex` | Vivado generated trees (.runs/.cache/.gen/.ip_user_files/.sim/.hw/.Xil) | 352 | 170,865,406 | `ddr4_0_ex.zip!ddr4_0_ex/REGENERATE.md` | APPROXIMATE (rebuild not executed) |
| `ddr4_0_ex.zip!ddr4_0_ex` | Vivado checkpoints (.dcp) | 1 | 81,697 | `ddr4_0_ex.zip!ddr4_0_ex/REGENERATE.md` | APPROXIMATE (rebuild not executed) |
| `ddr4_0_ex.zip!ddr4_0_ex` | Bitstreams / flash images / XSA / ELF | 1 | 699,599 | `ddr4_0_ex.zip!ddr4_0_ex/REGENERATE.md` | APPROXIMATE (rebuild not executed) |
| `pcie_test.zip!pcie_test` | Vivado generated trees (.runs/.cache/.gen/.ip_user_files/.sim/.hw/.Xil) | 1094 | 534,453,231 | `pcie_test.zip!pcie_test/REGENERATE.md` | APPROXIMATE (rebuild not executed) |
| `top_sd_rw ku5p.zip!top_sd_rw ku5p` | Vivado generated trees (.runs/.cache/.gen/.ip_user_files/.sim/.hw/.Xil) | 197 | 33,717,487 | `top_sd_rw ku5p.zip!top_sd_rw ku5p/REGENERATE.md` | APPROXIMATE (rebuild not executed) |

## Kept prebuilt binaries (no source in this section) and NOTE files

(updated 2026-12-03) The rows marked REMOVED were removed from REFINED on 2026-12-03 (user ruling R-C); their notes are now `*.REMOVED.md`. The other rows are still kept.

| Path | Files | Bytes | Why kept | Note |
|---|---:|---:|---|---|
| `KU5P_DEMO.zip!10_PCIE_XDMA/Windows_APP/PCIE_Speed/pcie_speed_boxed.exe` | 1 | 34,998,272 | REMOVED 2026-12-03 (user ruling R-C); was KEEP-NOBIN, prebuilt with no source in this section; PROCESSED keeps it | `KU5P_DEMO.zip!10_PCIE_XDMA/Windows_APP/PCIE_Speed/pcie_speed_boxed.exe.REMOVED.md` |
| `KU5P_DEMO.zip!11_PCIE_XDMA_rw_memory/Windows_APP/main.obj` | 1 | 32,509 | REMOVED 2026-12-03 (user ruling R-C); was KEEP-NOBIN, prebuilt with no source in this section; PROCESSED keeps it | `KU5P_DEMO.zip!11_PCIE_XDMA_rw_memory/Windows_APP/GENERATED_AND_OBJECTS.REMOVED.md` |
| `KU5P_DEMO.zip!11_PCIE_XDMA_rw_memory/Windows_APP/pcie_dev.obj` | 1 | 20,034 | REMOVED 2026-12-03 (user ruling R-C); was KEEP-NOBIN, prebuilt with no source in this section; PROCESSED keeps it | `KU5P_DEMO.zip!11_PCIE_XDMA_rw_memory/Windows_APP/GENERATED_AND_OBJECTS.REMOVED.md` |
| `KU5P_DEMO.zip!11_PCIE_XDMA_rw_memory/Windows_APP/pcie_gpio_control.exe` | 1 | 100,352 | REMOVED 2026-12-03 (user ruling R-C); was KEEP-NOBIN, prebuilt with no source in this section; PROCESSED keeps it | `KU5P_DEMO.zip!11_PCIE_XDMA_rw_memory/Windows_APP/pcie_gpio_control.exe.REMOVED.md` |
| `KU5P_DEMO.zip!11_PCIE_XDMA_rw_memory/Windows_APP/pcie_gpio_control.obj` | 1 | 88,579 | REMOVED 2026-12-03 (user ruling R-C); was KEEP-NOBIN, prebuilt with no source in this section; PROCESSED keeps it | `KU5P_DEMO.zip!11_PCIE_XDMA_rw_memory/Windows_APP/GENERATED_AND_OBJECTS.REMOVED.md` |
| `KU5P_DEMO.zip!11_PCIE_XDMA_rw_memory/Windows_APP/pcie_gpio_control_resource.res` | 1 | 5,104 | REMOVED 2026-12-03 (user ruling R-C); was KEEP-NOBIN, prebuilt with no source in this section; PROCESSED keeps it | `KU5P_DEMO.zip!11_PCIE_XDMA_rw_memory/Windows_APP/GENERATED_AND_OBJECTS.REMOVED.md` |
| `KU5P_DEMO.zip!11_PCIE_XDMA_rw_memory/Windows_APP/pcie_interrupt.exe` | 1 | 100,352 | REMOVED 2026-12-03 (user ruling R-C); was KEEP-NOBIN, prebuilt with no source in this section; PROCESSED keeps it | `KU5P_DEMO.zip!11_PCIE_XDMA_rw_memory/Windows_APP/pcie_interrupt.exe.REMOVED.md` |
| `KU5P_DEMO.zip!11_PCIE_XDMA_rw_memory/Windows_APP/pcie_interrupt.obj` | 1 | 81,145 | REMOVED 2026-12-03 (user ruling R-C); was KEEP-NOBIN, prebuilt with no source in this section; PROCESSED keeps it | `KU5P_DEMO.zip!11_PCIE_XDMA_rw_memory/Windows_APP/GENERATED_AND_OBJECTS.REMOVED.md` |
| `KU5P_DEMO.zip!11_PCIE_XDMA_rw_memory/Windows_APP/pcie_interrupt_resource.res` | 1 | 5,096 | REMOVED 2026-12-03 (user ruling R-C); was KEEP-NOBIN, prebuilt with no source in this section; PROCESSED keeps it | `KU5P_DEMO.zip!11_PCIE_XDMA_rw_memory/Windows_APP/GENERATED_AND_OBJECTS.REMOVED.md` |
| `KU5P_DEMO.zip!11_PCIE_XDMA_rw_memory/Windows_APP/pcie_memory_rw.exe` | 1 | 56,320 | REMOVED 2026-12-03 (user ruling R-C); was KEEP-NOBIN, prebuilt with no source in this section; PROCESSED keeps it | `KU5P_DEMO.zip!11_PCIE_XDMA_rw_memory/Windows_APP/pcie_memory_rw.exe.REMOVED.md` |
| `KU5P_DEMO.zip!11_PCIE_XDMA_rw_memory/Windows_APP/pcie_memory_rw.obj` | 1 | 86,071 | REMOVED 2026-12-03 (user ruling R-C); was KEEP-NOBIN, prebuilt with no source in this section; PROCESSED keeps it | `KU5P_DEMO.zip!11_PCIE_XDMA_rw_memory/Windows_APP/GENERATED_AND_OBJECTS.REMOVED.md` |
| `KU5P_DEMO.zip!11_PCIE_XDMA_rw_memory/Windows_APP/pcie_memory_rw_resource.res` | 1 | 5,096 | REMOVED 2026-12-03 (user ruling R-C); was KEEP-NOBIN, prebuilt with no source in this section; PROCESSED keeps it | `KU5P_DEMO.zip!11_PCIE_XDMA_rw_memory/Windows_APP/GENERATED_AND_OBJECTS.REMOVED.md` |
| `KU5P_DEMO.zip!11_PCIE_XDMA_rw_memory/Windows_APP/pcie_speed.exe` | 1 | 460,800 | REMOVED 2026-12-03 (user ruling R-C); was KEEP-NOBIN, prebuilt with no source in this section; PROCESSED keeps it | `KU5P_DEMO.zip!11_PCIE_XDMA_rw_memory/Windows_APP/pcie_speed.exe.REMOVED.md` |
| `KU5P_DEMO.zip!11_PCIE_XDMA_rw_memory/Windows_APP/pcie_speed.obj` | 1 | 23,757 | REMOVED 2026-12-03 (user ruling R-C); was KEEP-NOBIN, prebuilt with no source in this section; PROCESSED keeps it | `KU5P_DEMO.zip!11_PCIE_XDMA_rw_memory/Windows_APP/GENERATED_AND_OBJECTS.REMOVED.md` |
| `KU5P_DEMO.zip!11_PCIE_XDMA_rw_memory/Windows_APP/pcie_speed_resource.res` | 1 | 5,080 | REMOVED 2026-12-03 (user ruling R-C); was KEEP-NOBIN, prebuilt with no source in this section; PROCESSED keeps it | `KU5P_DEMO.zip!11_PCIE_XDMA_rw_memory/Windows_APP/GENERATED_AND_OBJECTS.REMOVED.md` |
| `KU5P_DEMO.zip!09_Build_Driver/xdma_driver_win_src/build/x64/XDMA_Driver/Win7_Release/XDMA_Driver/WdfCoinstaller01011.dll` | 1 | 1,795,952 | KEEP-NOBIN: Microsoft KMDF 1.11 co-installer redistributable, not built from this section sources, no verified download (review decision) | `KU5P_DEMO.zip!09_Build_Driver/xdma_driver_win_src/build/x64/XDMA_Driver/Win7_Release/XDMA_Driver/PREBUILT_NO_SOURCE.md` |
| `5_Factory Image/program ku5p/download.bit` | 1 | 11,224,657 | KEEP-R14: R14 factory bitstream kept as-is (needed to flash without Vivado) | `5_Factory Image/program ku5p/download.bit.NOTE.md` |
| `5_Factory Image/image_ku5p Test Tool.zip` | 50 | 43,095,816 | REMOVED 2026-12-03 (user ruling R-C); was KEEP-NOBIN, prebuilt with no source in this section; PROCESSED keeps it | `5_Factory Image/image_ku5p Test Tool.zip.REMOVED.md` |
| `6_Temporary (tutorials not finished yet, see these projects)/pcie_speed.exe` | 1 | 34,508,288 | REMOVED 2026-12-03 (user ruling R-C); was KEEP-NOBIN, prebuilt with no source in this section; PROCESSED keeps it | `6_Temporary (tutorials not finished yet, see these projects)/pcie_speed.exe.REMOVED.md` |
| `ddr4_0_ex.zip!ddr4_0_ex/ddr4_test.mcs+.prm` | 2 | 15,551,474 | KEEP-NOBIN: prebuilt QSPI flash image of an earlier build, no matching source state in this section (R1, R13 n/a) | `ddr4_0_ex.zip!ddr4_0_ex/ddr4_test.mcs.NOTE.md` |

Notes in the KU5P_DEMO.zip rows refer to members of `3_source_code/KU5P_DEMO.zip`. (updated 2026-12-03) The loose NOTE file is `5_Factory Image/program ku5p/download.bit.NOTE.md`; the loose REMOVED notes are `5_Factory Image/image_ku5p Test Tool.zip.REMOVED.md` and `6_Temporary (tutorials not finished yet, see these projects)/pcie_speed.exe.REMOVED.md`. Notes inside zips: `ddr4_0_ex.zip!ddr4_0_ex/ddr4_test.mcs.NOTE.md`, `PREBUILT_NO_SOURCE.md` in `KU5P_DEMO.zip!09_Build_Driver/xdma_driver_win_src/build/x64/XDMA_Driver/Win7_Release/XDMA_Driver/`, and the `*.REMOVED.md` notes in `KU5P_DEMO.zip!10_PCIE_XDMA/Windows_APP/PCIE_Speed/` and `KU5P_DEMO.zip!11_PCIE_XDMA_rw_memory/Windows_APP/`. The two `PREBUILT_NO_SOURCE.md` files in `10_PCIE_XDMA/Windows_APP/PCIE_Speed/` and `11_PCIE_XDMA_rw_memory/Windows_APP/` were removed with the programs they described.

`program_qspi.bat` (R14 flash script) is kept as well.

## Download sources re-checked in a browser (R11, 2026-11-24, no login)

| Source | Result | Status |
|---|---|---|
| https://docs.amd.com/r/en-US/pg195-pcie-dma | opened; title "DMA/Bridge Subsystem for PCI Express Product Guide (PG195)" (v4.2, page date 2026-07-22), Introduction page | VERIFIED |
| https://download.qt.io/archive/qt/6.7/6.7.2/ | opened; "Index of /archive/qt/6.7/6.7.2", lists submodules/ and single/ (18-Jun-2024) = Qt 6.7.2 SOURCE archives only | VERIFIED (page; it holds sources only). The prebuilt msvc2019_64 binaries are in the Qt online repository (see the next paragraph), not here |
| https://www.qt.io/download | opened; redirects to https://www.qt.io/development/download, title "Try Qt | Develop Applications and Embedded Systems | Qt", offers Online Installer | VERIFIED (page); not verified: installer use needs a Qt account login: not done -> installer route APPROXIMATE |
| https://www.uisrc.com/ | opened; (MiLianKe/uisrc news site); no download link on home page | APPROXIMATE; not verified: MiLianKe IP source download not located (03_ip.zip kept, sources only copy) |
| http://www.yuanzige.com/ | opened; redirects https://www.yuanzige.com/, ALIENTEK video course site | APPROXIMATE; not verified: original 12_UDP_TEST / top_sd_rw tutorial source not located |
| http://www.openedv.com/ | opened (was "no connection" at the first check); redirects https://www.openedv.com/, has a materials-download link | APPROXIMATE; not verified: specific tutorial package not located/downloaded; identity not checked (sources kept anyway) |
| https://github.com/analogdevicesinc/hdl/commit/ce0a4c51b8e8fbef48e88b86443c30ad6c71aedc | opened; commit ce0a4c5 "docs: Cosmetic & functional fixes to comply with PDF generation req." | VERIFIED (commit exists); not verified: zip not downloaded; per image_ku5p REGENERATE.md the BD uses no IP from VIVADO202/hdl-main, so not needed |
| https://www.amd.com/en/support/downloads/adaptive-socs-and-fpgas/development-tools/2023-1.html | opened; title "Adaptive SoCs & FPGA Design Tools Downloads - 2023.1", lists AMD Unified Installer 2023.1 | VERIFIED (page); not verified: installer download requires AMD account login: not done -> tool download APPROXIMATE (login) |
| (no URL) IBERT example re-generation (Vivado 'Open IP Example Design') | needs Vivado | APPROXIMATE; not verified: not attempted (no Vivado runs, R8) |
| (pcie_speed.exe) Qt6 runtime exact version | not determinable from packed bundle; pages already opened for the zip notes | APPROXIMATE; not verified: exact Qt 6 minor version |

Already opened in a browser without login on 2026-11-24 and recorded in the notes: the Microsoft legacy WDK downloads page, Visual Studio older downloads, the latest VC++ redistributable page, the Qt 6.7.2 MSVC 2019 x64 package directory of the Qt online repository (https://download.qt.io/online/qtsdkrepository/windows_x86/desktop/qt6_672/qt.qt6.672.win64_msvc2019_64/, which holds the binary qtbase/qtdeclarative/qtsvg/qttools/qttranslations .7z packages; re-opened during review on 2026-11-24), Qt official_releases/archive, Qt 5.12.10 archive, PG150, PG196, OpenCV 4.11.0 release. Two in-zip notes predate this check and still say 'not re-opened': `pcie_test.zip!pcie_test/REGENERATE.md` (PG195) and `KU5P_DEMO.zip!11_PCIE_XDMA_rw_memory/Windows_APP/DOWNLOAD.md` (Qt 6.7.2 archive). Both pages were re-opened in a browser without login on 2026-11-24 and are VERIFIED (PG195 v4.2 page; the Qt 6.7.2 archive holds sources only). This supersedes the 'not re-opened' wording in those two notes; the zips were not repacked for this.

## Known source defects (present in REFINED)

- `5_Factory Image/IP Used by the Image/03_ip.zip!03_ip/uiturn/component.xml` lists 8 files that are not in the zip. They were already missing in the original source; nothing was removed by REFINED.
- `image_ku5p.xpr` also lists IP repositories `../../../VIVADO202/IP` and `../../../VIVADO202/hdl-main` that are not shipped. The block design uses no IP from them (see `image_ku5p.zip!image_ku5p/REGENERATE.md`).
- Lossy source comments in the original (characters lost when the vendor saved the file): `03_ip.zip!03_ip/BLC_measurement/BLC_measurement.v`, `03_ip.zip!03_ip/image correction/uisrc/01_rtl/image_correction.v` and `KU5P_DEMO.zip!06_DDR_AXI/Source/02_ddr/aq_axi_master.v`. The readable part was translated. (updated 2026-12-03) Ruling R-D: where the lost character was restored by meaning (BLC_measurement.v, aq_axi_master.v, and the corrupted tail of `KU5P_DEMO.zip!{10_PCIE_XDMA,11_PCIE_XDMA_rw_memory}/Source/00_Top/pice_top.v`), the restoration is documented in `3_source_code/KU5P_DEMO.zip.NOTES.md` and `5_Factory Image/IP Used by the Image/03_ip.zip.NOTES.md`. In image_correction.v the meaning could not be restored and no intact copy was found, so the translated comment now ends with the placeholder `[ENCODING ERROR]`; the guesses are in the 03_ip note.
- Copy-paste comments in the vendor sources (uii2c, rgb_dB_control, icmp_tx) were translated faithfully, with notes added.
- User Manual p9 'BANK67 67' (FMC LA) is a source typo: the schematic puts the FMC_LA nets on banks 66 and 67.
- Vivado may mark runs or IP out-of-date because only comments changed in the sources. Regenerating them is expected anyway.

## Remaining DIFFICULT items present in REFINED

The difficult items of this section are listed in the project's internal records (not published); `l.N` below is the item number in that list. (updated 2026-12-03) On 2026-12-03 all items of this section were closed with `RESOLVED` lines (fixed, documented in a note, or kept as-is by user ruling), except l.57. What is still present in REFINED:

- `1_User Manual/...User Manual.pdf` p9 'BANK67 67' source typo, kept faithful with an inline '(sic)' note (l.57, informational, the only open item of this section; ruling R-E).
- `1_User Manual/...User Manual.pdf` p18 photos and `4_Documentation & Tutorials/RK_KU5P.pdf` p236/p237 photos: kept as photos; a translation note now stands under each image in the .md and the PDFs were rebuilt (l.45, 56, 71 RESOLVED).
- `6_Temporary (tutorials not finished yet, see these projects)/top_sd_rw ku5p.zip!top_sd_rw ku5p/doc/SD Card Read-Write Test.vsdx`: metadata translated and render-verified; the embedded thumbnail preview has no legible text (l.53, 59 RESOLVED).
- `03_ip.zip` lossy comments (restored by meaning, or `[ENCODING ERROR]` placeholder), `KU5P_DEMO.zip` pice_top.v and aq_axi_master.v (restored by meaning): see the two REFINED `*.zip.NOTES.md` (l.44, 51, 55, 58, 63, 66, 67, 70 RESOLVED).
- Removed from REFINED and replaced by `*.REMOVED.md` (kept as-is in PROCESSED by user ruling): `image_ku5p Test Tool.zip` (l.47, 60), loose `pcie_speed.exe` (l.49, 77), the KU5P_DEMO.zip Windows_APP programs, Qt-generated files and `pcie_speed_boxed.exe` (l.43, 54, 76). `main_qml.obj`, `Qt6Gui.dll`, the `.qm` catalogs and all `.dcp` were already dropped earlier (l.42, 62, 74, 75).

The filesystem CJK check (cjkcheck, which also scans office/Visio zip members) of the REFINED section returns 0 on 2026-12-03, and so does the UTF-8 text-member scan of the 8 REFINED zips.

## Update 2026-12-03: Dimension Drawing

- `2_Hardware/RK-XCKU5P-F V1.2 Dimension Drawing.DWG` (original, unchanged) now has a translated copy `...Dimension Drawing.en.dxf` and a note `...Dimension Drawing.DWG.NOTE.md`. The same files were added to PROCESSED.
- Result: no visible Chinese text in the drawing; only two font-style names were translated. DIFFICULT l.37 is resolved.

## Update 2026-12-03: post-close fixes

Source: user rulings of 2026-12-03 (R-A to R-G, with the amendment for compiled programs). Member drop lists with size and sha256 are kept in the project's internal records (not published). The block of this section in `FILELIST.txt` (repository root) was regenerated from the REFINED tree; the diff (added / removed / changed with old and new sha256) is kept in the internal records as well.

### R-A: notes for originals kept unchanged

- PROCESSED, 10 new notes: `3_source_code/KU5P_DEMO.zip.NOTES.md`; in `5_Factory Image/`: `IP Used by the Image/03_ip.zip.NOTES.md`, `image_ku5p.zip.NOTES.md`, `ibert_ultrascale_gty_0_ex.zip.NOTES.md`, `image_ku5p Test Tool.zip.NOTE.md`; in `6_Temporary (tutorials not finished yet, see these projects)/`: `12_UDP_TEST.zip.NOTES.md`, `ddr4_0_ex.zip.NOTES.md`, `pcie_test.zip.NOTES.md`, `top_sd_rw ku5p.zip.NOTES.md`, `pcie_speed.exe.NOTE.md`. Each says what the kept build/temp outputs, programs or binary members are, what Chinese they contain (translated) and how to regenerate them.
- REFINED, 2 new notes: `3_source_code/KU5P_DEMO.zip.NOTES.md` and `5_Factory Image/IP Used by the Image/03_ip.zip.NOTES.md` (R-D restorations in the REFINED copies, pointers to the removed files).
- REFINED, 2 loose notes removed with their programs (replaced by REMOVED.md): `5_Factory Image/image_ku5p Test Tool.zip.NOTE.md` (1,436 B, sha256 `a5f52ab97f5b0d1be48467e74212c79588303bec4c2b91998d79ab4617b3c8a2`) and `6_Temporary (tutorials not finished yet, see these projects)/pcie_speed.exe.NOTE.md` (1,190 B, sha256 `1e1bf47f48ece5db066bf4092139a92cf9541adf990176681aebd82cfe3e4617`).

### R-B: build/temp leftovers removed from REFINED zips

Session logs and IDE/tool caches that a build recreates. Each project's `REGENERATE.md` in the zip got a section for them. File members only (directory entries not counted).

| Zip (REFINED) | Removed | Files | Bytes (uncompressed) |
|---|---|---:|---:|
| `3_source_code/KU5P_DEMO.zip` | Vivado journals/logs (44), 13_IMX415 Vitis `.metadata` (111), Vitis IDE/platform/build logs (3), clk_wiz_0 output products in 03/04/05 (18), 13_IMX415 `.mmi`/`.prm` by-products (4) | 180 | 3,375,737 |
| `5_Factory Image/IP Used by the Image/03_ip.zip` | Vivado journals/logs of the 24 IP projects | 48 | 670,317 |
| `5_Factory Image/ibert_ultrascale_gty_0_ex.zip` | Vivado journal/log | 2 | 120,466 |
| `6_Temporary (tutorials not finished yet, see these projects)/ddr4_0_ex.zip` | Vivado journal/log | 2 | 34,545 |
| `6_Temporary (tutorials not finished yet, see these projects)/top_sd_rw ku5p.zip` | Vivado journals/logs | 3 | 32,185 |
| `6_Temporary (tutorials not finished yet, see these projects)/12_UDP_TEST.zip` | Vivado log | 1 | 1,680 |
| `6_Temporary (tutorials not finished yet, see these projects)/pcie_test.zip` | Vivado log | 1 | 46,613 |

The image_ku5p `axi_protocol_converter_v2_1_vl_rfs.v` false positive is a Vivado-generated `.gen` file and was already absent from REFINED `image_ku5p.zip` (unchanged by these fixes). The 6 kept `.gen/.../design_1_wrapper.v` files (KU5P_DEMO 4, image_ku5p 1, pcie_test 1), `WdfCoinstaller01011.dll`, `datafile4K.bin`, `ddr4_test.mcs/.prm` and the image_ku5p `_ide` files are still kept.

### R-C: compiled vendor programs removed from REFINED

Each removed program has a short `<name>.REMOVED.md` (what it did, where the original is in PROCESSED, whether source exists). PROCESSED keeps all of them unchanged.

| Removed from REFINED | Size (B) | sha256 | Note |
|---|---:|---|---|
| `5_Factory Image/image_ku5p Test Tool.zip` (image_ku5p.exe + Qt 5.12.10 runtime) | 43,095,816 | `801ae93f1353360a394d9dbad4e29558985f5ebd2a09609d72df8f312f492c1f` | `5_Factory Image/image_ku5p Test Tool.zip.REMOVED.md` |
| `6_Temporary (tutorials not finished yet, see these projects)/pcie_speed.exe` | 34,508,288 | `42af540f4e10d0c19a474002a5e6e9ccd83a1bc01d4a6c22cf8271ca0fd53b59` | `6_Temporary (tutorials not finished yet, see these projects)/pcie_speed.exe.REMOVED.md` |
| `KU5P_DEMO.zip!10_PCIE_XDMA/Windows_APP/PCIE_Speed/pcie_speed_boxed.exe` | 34,998,272 | `396f586bfc0e6f7ea8242a43f7d3179917fd20d254739442dca88e50c179cc3a` | `KU5P_DEMO.zip!10_PCIE_XDMA/Windows_APP/PCIE_Speed/pcie_speed_boxed.exe.REMOVED.md` |
| `KU5P_DEMO.zip!11_PCIE_XDMA_rw_memory/Windows_APP/pcie_gpio_control.exe` | 100,352 | `0a6e2798586a735ac5c24bcaf15affc1a09b820e31882a5260ee4f6d79a39f76` | `...Windows_APP/pcie_gpio_control.exe.REMOVED.md` |
| `KU5P_DEMO.zip!11_PCIE_XDMA_rw_memory/Windows_APP/pcie_interrupt.exe` | 100,352 | `6208b34ee799303afea9c1650b4346d5e1a2768f302a514916feccb0c73a0a78` | `...Windows_APP/pcie_interrupt.exe.REMOVED.md` |
| `KU5P_DEMO.zip!11_PCIE_XDMA_rw_memory/Windows_APP/pcie_memory_rw.exe` | 56,320 | `7915ba811ba1d1126ea82aaa9e446b9ee430f3725b3a7b1697c727429801ef5a` | `...Windows_APP/pcie_memory_rw.exe.REMOVED.md` |
| `KU5P_DEMO.zip!11_PCIE_XDMA_rw_memory/Windows_APP/pcie_speed.exe` | 460,800 | `6f961e408622f027a2aba48b1341132c0176f4b0def1ce7cc4a73e55c86ec7bc` | `...Windows_APP/pcie_speed.exe.REMOVED.md` |
| `KU5P_DEMO.zip!11_PCIE_XDMA_rw_memory/Windows_APP/`: 6 `.obj`, 4 `.res`, 9 Qt-generated files (`moc_*.cpp` x4, `moc_predefs.h`, `qrc_img.cpp`, `qrc_qml_qmlcache.cpp`, `main_qml.cpp`, `qmlcache_loader.cpp`) | 2,695,303 (19 files) | see FX2R drop list | `...Windows_APP/GENERATED_AND_OBJECTS.REMOVED.md` |
| `KU5P_DEMO.zip!{10_PCIE_XDMA/Windows_APP/PCIE_Speed,11_PCIE_XDMA_rw_memory/Windows_APP}/PREBUILT_NO_SOURCE.md` (described only the removed programs) | 4,569 (2 files) | see FX2R drop list | - |

In `KU5P_DEMO.zip`, `11_PCIE_XDMA_rw_memory/Windows_APP/DOWNLOAD.md` and the `REGENERATE.md` of the projects were updated to point to the REMOVED notes and to PROCESSED. The second copy of `pcie_speed_boxed.exe` (`09_Build_Driver/`) was already absent from REFINED (R7 duplicate).

### R-D: lossy source characters

- PROCESSED `5_Factory Image/IP Used by the Image/03_ip.zip` md5 `052062cffcd07b821be90c43f7a2402b` -> `8d8a5826235d4207d758380a80d0725c` and PROCESSED `5_Factory Image/image_ku5p.zip` md5 `7831d3828cdb08deddb9e4a31ab8dec2` -> `f8a50157b54220618b5dd25f23f1312a`: `image_correction.v` comment now ends with `[ENCODING ERROR]` (only that line changed; all other members raw-identical).
- REFINED `03_ip.zip`: same placeholder, then the R-B drops; the image_correction.v copies inside image_ku5p.zip are under `.gen` and not in REFINED.
- BLC_measurement.v, aq_axi_master.v and pice_top.v: restorations by meaning documented in the notes; the files were not changed again.

### R-E: inline sic notes

No change. The '(sic)' notes stay as they are, including BANK67.

### R-F: photos with untranslated Chinese

Photos kept; a translation note was added under each image in the .md, and the PDFs were rebuilt (PROCESSED and REFINED identical):

| File | Old md5 | New md5 | New size (B) |
|---|---|---|---:|
| `1_User Manual/RK-XCKU5P-F V1.2 Development Board User Manual.pdf` (24 pages) | `47bb3443bb9df2b83f2cfd22c62a3a48` | `c18bdc8895b7276623a41bdb292f52bc` | 3,254,599 |
| `4_Documentation & Tutorials/RK_KU5P.pdf` (241 pages, pdfx pipeline) | `733f2d0e11a5a9656f3eed4c1067ed38` | `9c6aecb8b6d04b4a94f7613852f3a53e` | 19,055,819 |

The two .md files changed with them (User Manual .md 16,503 B, RK_KU5P.md 339,928 B).

### R-G: Visio drawing in top_sd_rw ku5p.zip

`doc/SD Card Read-Write Test.vsdx` metadata (page tab names, shape/master names, prompts, keywords, document titles, style/theme names, font name SimHei) is translated and was verified by a LibreOffice render comparison (7 of 7 pages identical). PROCESSED `top_sd_rw ku5p.zip` md5 `0c4a807e47b821cc0ae7c8556a969b81` -> `0ba1c2c64e7a623cb8200128eeacb342` (translated vsdx plus the original as `SD Card Read-Write Test.orig.vsdx`). The REFINED copy already held the same translated vsdx; that zip changed only by the R-B drops.

### Changed REFINED zips

| Zip | Old md5 | New md5 | Size (B) old -> new | Entries old -> new |
|---|---|---|---|---|
| `3_source_code/KU5P_DEMO.zip` | `20e0add3f8dd86730e6477abc3e29def` | `5063bccbf1c649a044404a000f3ead2c` | 41,256,593 -> 5,982,871 | 2019 -> 1703 |
| `5_Factory Image/IP Used by the Image/03_ip.zip` | `c4ce937ff91a1ef512d78c96f51750eb` | `e8bead7ab43109f775bc464a2aeea324` | 10,490,871 -> 10,398,112 | 602 -> 554 |
| `5_Factory Image/ibert_ultrascale_gty_0_ex.zip` | `279e75e45fcde27c244e070109269742` | `7d0f94507e2dd1f6f6530fd70847af6f` | 34,234 -> 24,289 | 22 -> 20 |
| `6_Temporary (tutorials not finished yet, see these projects)/12_UDP_TEST.zip` | `aefad210f817e794900b59b66d614a4c` | `fcac91bbdf5b77196abda472a98b7576` | 62,753 -> 62,299 | 38 -> 37 |
| `6_Temporary (tutorials not finished yet, see these projects)/ddr4_0_ex.zip` | `d13e31e912184714870f2f4b944f671d` | `8d5b396c9564e5c6698c80f30f262cdd` | 2,711,177 -> 2,704,704 | 56 -> 54 |
| `6_Temporary (tutorials not finished yet, see these projects)/pcie_test.zip` | `5bd0219965edd0959238b657b088e08a` | `2a9fdd588f115b3f1161d2f2a23a5d0d` | 48,869 -> 41,151 | 29 -> 28 |
| `6_Temporary (tutorials not finished yet, see these projects)/top_sd_rw ku5p.zip` | `04d4f001a2c86b61e16886f6d7b17664` | `65a3d78ac6d54c46057c1331706e928a` | 180,329 -> 172,791 | 26 -> 23 |

All repacks keep the untouched members raw-identical (proved during repacking). `image_ku5p.zip` was not changed by these fixes. The md5s in this table are those of 2026-12-03; the current md5s (after the note text edit of 2026-12-04) are in the size table at the top.
