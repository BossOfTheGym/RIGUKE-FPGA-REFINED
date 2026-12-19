# hdl-main: what was omitted and how to rebuild

Vivado projects for the FH9009 module, based on the Analog Devices (ADI) HDL repository, commit `ce0a4c51b8e8fbef48e88b86443c30ad6c71aedc`.

| Project folder | Board | Part |
|---|---|---|
| `projects/adrv9009/19eg` | RK-XCZU19EG, connector FMC1 | xczu19eg-ffvc1760-2-i |
| `projects/adrv9009/zcu102` | RK-XCZU15EG | xczu15eg-ffvb1156-2-i |
| `projects/adrv9009/zc706` | RK-ZYNQ7100 | xc7z100ffg900-2 |

Kept: the complete ADI repository, the vendor's changes, project files, block designs, IP settings, packaged library IP, and the firmware (`system_top.bit`, `.ltx`, `.xsa`).
Omitted: 14542 files of build output (`ipcache`, `*.gen`, `*.runs`, `*.cache`, `*.ip_user_files`, `*.hw`, logs, journals) and one duplicate `.xsa`. `OMITTED.tsv` lists each one with size and SHA-256.

## Rebuild

APPROXIMATE, not tested. The projects were saved with Vivado 2023.1.

1. Extract the archive to a short path and keep the folder structure. The projects use `library/` as their IP repository.
2. Open the `.xpr` file of your board in Vivado 2023.1 and run Generate Bitstream.
3. Export the hardware including the bitstream to get `system_top.xsa`.

Do not rebuild with the ADI `make` command. Its scripts choose the part of the stock ADI board (ZC706 or ZCU102) from the project name, not the part of these boards.
