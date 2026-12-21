# rk-fmc-ad9361

The folder `rk-fmc-ad9361` replaces the archive `rk-fmc-ad9361.zip` of the unfiltered (PROCESSED) edition. It holds the same files, except:

- `rk-fmc-ad9361.img`, the SD card image, is omitted because of its size. See its DOWNLOAD.md note.
- `linux/linux-adi-xilinx-2020.1.zip`, the Analog Devices kernel, is split into parts below 100 MB. See its JOIN.md note.
- `vivado/hdl-main.zip` and `vivado/rk-fmc-ad9361.zip` keep the project inputs and omit build output. REGENERATE.md in each archive lists the omitted files and describes the rebuild.

The materials are for the FMC-AD9361 daughter card on the RK-XCZU15EG-F board: the user guide (`rk-fmc-ad9361 User Guide.pdf`, translated, with the original as `.orig.pdf`), the PetaLinux BSP and device tree, the kernel, HDL and libiio sources, the Vivado project and the SDR# receiver program for Windows (`sdrsharp-x86-noskin.zip`, kept as supplied, not tested).

The kernel tree retains upstream multilingual documentation: 43 Simplified Chinese, five Japanese and three Korean files under Documentation/translations. 14 other kernel files contain Chinese characters in developer names, comments or character data. All are ordinary upstream files. The vendor files, the BSP and the Vivado project contain no Chinese.

- File name: `rk-fmc-ad9361.zip`
- Size: 1,459,688,616 bytes
- SHA-256: `d98646cd0c08e94232de44c7fbd39af23104bbacb20df5a685e1c515f65eade6`
