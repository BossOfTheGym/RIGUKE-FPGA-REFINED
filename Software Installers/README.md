# Software Installers

Programs that the vendor supplies for working with the boards. The small Windows utilities, drivers and scripts are included as supplied. The large installers (about 343 GB in total) are replaced by DOWNLOAD.md notes with size, SHA-256 and the publisher's download page.

| File or folder | Here |
|---|---|
| `vivado` | Notes for six AMD/Xilinx installers (2018.3 to 2023.1) and the vendor's version advice (an empty text file whose name is the advice) |
| `VMware Workstation 17.6` | Notes for the VMware Workstation installers, with the vendor's checksum files |
| `petalinux-v2023.1-05012318-installer.run`, `qt-opensource-linux-x64-5.12.12.run`, `ubuntu-22.04.4-desktop-amd64.iso` | Notes |
| `JTAG FT2232HQ Driver`, `CH341SER.EXE` | Drivers for the JTAG adapter and the serial converter |
| `imageUSB.exe`, `NetAssist.exe`, `UartAssist.exe`, `WaveToMem.exe` | Small Windows utilities, see their NOTE.md |
| `iperf-3.1.3-win64.zip`, `MobaXterm_Installer_v24.0.zip` | Network throughput test and terminal program for Windows |
| `plnx-env-setup.sh` | AMD script that installs the host packages PetaLinux needs on Ubuntu |
| `y2k22_patch-1.2.zip` | AMD patch for the date problem of Vivado and Vitis HLS IP export since 2022 |
| `Z7 ZU+ Development Environment Setup 2023.1.pdf` | Duplicate of the translated guide, see DEDUPE.md |

Use Vivado 2020.2 for the RK-XCZU15EG-F board and 2023.1 for the other boards, as the vendor states in the text file in this folder. Do not use 2023.2 or later with the boards that have MX25U51245G flash (15EG, 19EG, KU5P).

The vendor's licence file and VMware activation keys are not included.
