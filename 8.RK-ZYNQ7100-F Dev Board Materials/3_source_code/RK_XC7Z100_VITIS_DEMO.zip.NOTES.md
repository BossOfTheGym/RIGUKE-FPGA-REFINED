# RK_XC7Z100_VITIS_DEMO.zip

The vendor archive in the unfiltered (PROCESSED) edition has 2,082,694,290 bytes, SHA-256 `55de382e2cf6747aa8abf4e40d2d077f294fe4d6d602879e8d8efaafb92ae6b3`. This edition preserves project inputs and omits generated products. Each project REGENERATE.md lists the omitted files, sizes, checksums and recovery instructions.

Start with the included Vivado design. In projects 14 and 16, comment changes can invalidate IP checksums. Repackage the IP and run Upgrade IP if needed. Project 14 retains a vendor mismatch between register bits 1 and 31. See the accompanying archive notes.

Project 14 reads set_en from slv_reg1 bit 1 in the HDL. The CPU writes bit 31. This may prevent breathing levels 1, 3 and 5 from taking effect. The logic is unchanged.

Project 24 holds the common PCIe host sources, Linux and Windows driver source packages, and the supplied driver files for Windows. These prebuilt driver components and redistributable libraries preserve the supplied configurations, including the customized INF files. Building the driver sources may require additional tools and signing. The redundant Windows binary distribution, debug symbols and compiled host applications were omitted. The Qt projects target Qt 5.6 with MinGW. Projects 25 and 26 point to the shared copy. See the REMOVED notes for the purpose of each omitted program.

The older constraints inside implementation checkpoints, localized IDE history, log messages and display settings described in the unfiltered edition were part of the removed build state. Use the translated application and constraint sources.
