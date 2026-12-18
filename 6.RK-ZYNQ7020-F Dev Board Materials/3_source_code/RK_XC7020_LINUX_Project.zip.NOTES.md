# RK_XC7020_LINUX_Project.zip

The archive in the unfiltered (PROCESSED) edition has 267,319,095 bytes, SHA-256 `7e0553592f95205aefcce441ab84de9ffe4ef3ff45acbe20c0d7c0d5d1cb6e2f`. This edition keeps the project inputs and omits generated files. The REGENERATE.md in each example folder lists the omitted files, sizes, checksums and recovery steps.

The PetaLinux projects are supplied as BSP files in `fpga_prj/RK_XC7020_LINUX_BSP` (chapters 1, 2 and 4 to 10). Create a project with `petalinux-create -t project -s <file>.bsp` in PetaLinux 2023.1 and build it to recreate BOOT.BIN, image.ub and boot.scr. Follow the Linux tutorial for the applications. Keep `my_ip` next to project 02. It holds the HDMI cores.
