# FPGA-REFINED

English localization of the RIGUKE FPGA development board materials (originally in Chinese),
reduced to what you need to understand, build and use the boards: documents, schematics, drawings,
spreadsheets, HDL/C sources, constraints, scripts and project files. Regenerable build outputs were removed.
Original vendor source: Baidu Netdisk share, see `BAIDU.txt`.

> **Disclaimer.** This repository was produced with the help of AI: the translation, the selection of files,
> all notes and this README. It may contain inaccuracies, mistranslations or omissions. Nothing here has been
> tested on hardware and no project was rebuilt: the functionality of the files, notes and regeneration
> instructions was not verified. When in doubt, compare with the original (`*.orig.*` files or the vendor share).
> If you have questions or find an error, please open an issue.

## IMPORTANT: vendor warning
Boards with MX25U51245GZ4I00 flash (15EG, 19EG, KU5P) must not be used with Vivado 2023.2 or later
(2023.1 and earlier are fine; the flash is not supported and may end up write-protected).

## Contents (sections done so far)
| Folder | What it is |
|---|---|
| `1.RK-XCZU15EG V1.0 Dev Board Materials` | RK-XCZU15EG-F manuals, hardware, FPGA, Vitis and PetaLinux tutorials with projects, factory image projects, AD9523-1 clock configuration and AD9361 FMC materials. Kernel sources are split; see the JOIN.md notes. SD images and PetaLinux packages are documented separately. |
| `6.RK-ZYNQ7020-F Dev Board Materials` | RK-ZYNQ7020-F manuals, hardware, FPGA, Vitis and PetaLinux tutorials with projects, factory software, AD9361 FMC example and community projects. Large Linux archives are split; see the JOIN.md notes. SD images and PetaLinux packages are documented separately. |
| `7.RK-XCZU19EG-F Dev Board Materials` | RK-XCZU19EG-F manuals, hardware documents, factory projects with firmware (25G link test, camera over PCIe, PCIe speed test), PetaLinux BSPs and AD9361 FMC projects. SD images are documented separately. |
| `8.RK-ZYNQ7100-F Dev Board Materials` | RK-ZYNQ7100-F manuals, hardware, FPGA and Vitis projects, factory software and FMC examples. Reassemble the three Linux ZIP parts using the supplied JOIN.md. The SD image is documented separately. |
| `9.RK-XCKU5P-F Dev Board Materials` | RK-XCKU5P-F (Kintex UltraScale+ XCKU5P) development board: user manual, hardware docs, demo sources, tutorials, factory image |
| `10.FL3014` | RK-FL3014 FMC module (Cypress CYUSB3014 / FX3 USB 3.0): hardware docs, product spec, development guide, sources |
| `11.FH1159` | RK-FH1159 FMC module: hardware docs, development guide, sources |
| `15.JH-FH9009` | JH-FH9009 FMC module (ADRV9009 transceiver): hardware docs, FPGA and no-OS projects, PetaLinux BSPs and firmware for three boards. Stock ADI sources are replaced by links and patches. |
| `Software Installers` | Small Windows utilities, drivers and scripts of the vendor. The large installers (Vivado, PetaLinux, Ubuntu, Qt, VMware) are documented by DOWNLOAD.md notes. |
| `Open Source` | Open-source boards: JTAG-HS3 adapter and the FMC modules AD9361, SFP+, FL1010 and FL4322, with Altium projects, gerber files and test projects. |

## Conventions
- Folder and file names are translated; the tree mirrors the vendor share.
- Translated documents: `<name>.pdf` (rebuilt in English) and `<name>.md` with images in `<name>.assets/`.
  The original Chinese file is kept next to it as `<name>.orig.pdf` / `<name>.orig.xls`.
- Manuals and tutorials also come as `<name>.pageless.pdf`, the version for reading on screen (see below).
- Heading, figure and step numbers in the manuals and tutorials were made consistent (`8.1.2`, `Figure 8-3`),
  so they can differ from the numbers in `<name>.orig.pdf`.
- Each section has `REFINED_NOTES.md`: rules applied, what was removed and why, size before/after.
- Removed files leave a note behind: `*.DOWNLOAD.md`, `REGENERATE.md` (inside zips, next to the removed tree),
  `*.REMOVED.md` (compiled vendor host programs), `*.DEDUPE.md` (duplicate kept elsewhere).
  Each note gives size, sha256, the reason and how to get the file back. Regeneration steps are
  APPROXIMATE unless marked VERIFIED.
- Files kept as-is (binaries without source, drawings, etc.) carry a sidecar `*.NOTE.md` explaining what and why.
- Filtered project archives preserve the retained files from the English edition. Recovery notes describe omissions.
- `FILELIST.txt`: every file with its size and sha256 (tab-separated: path, bytes, sha256).

## Which PDF to open
| File | Use it for |
|---|---|
| `<name>.pageless.pdf` | Reading on screen. Each chapter is one long page, so pictures and code are not cut by page ends and there are no empty gaps. |
| `<name>.pdf` | Printing, page numbers, and viewers that cannot show very tall pages. Ordinary A4 pages. |
| `<name>.md` | Searching, copying code, reading on GitHub. |
| `<name>.orig.pdf` | The Chinese original, for comparison. |

Both English PDFs are built from the same `.md`, so the text and pictures are the same.

In a pageless PDF the rows of the Contents page are links, and the bar above and below each chapter leads to
`↑ Contents` and `Next chapter →`. The bookmarks panel lists all numbered sections. Very short documents have no Contents page.

Some chapters are very tall, up to about 15 m. The tallest ones were checked in Firefox and display completely.
Adobe Acrobat was not tested: its page limit is 14400 pt (about 5 m), so it may cut such chapters or refuse to show them.
Use the A4 file there.

## Copyright
All documents, schematics, drawings, sources and binaries here remain the property of their respective owners
(RIGUKE, AMD/Xilinx, Analog Devices, Infineon/Cypress, Digilent and others). This repository only provides an English translation for convenience.
