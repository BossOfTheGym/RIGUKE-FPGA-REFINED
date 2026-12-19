# image_19eg.img

Factory SD card image with the board test program. Sections 2 and 3 of the Quick Start use it. It is omitted from this edition because of its size. There is no public download for it. The vendor share is identified in BAIDU.txt at the repository root.

- File name: `image_19eg.img`
- Size: 4,194,304,000 bytes
- SHA-256: `eb890f14f595ca751a3908fd4729d1b240f95e18983b3a6a59a46ca3ec855eb7`

The exact file is in the unfiltered (PROCESSED) edition.

## Contents

| Partition | Type | Sectors | Contents |
|---|---|---|---|
| 1 | FAT32, MBR type 0c, label FAT | 2048 to 1003519 | `BOOT.BIN` (38,099,344 bytes), `image.ub` (9,883,176 bytes), `boot.scr` (3,017 bytes) |
| 2 | ext4, MBR type 83, label EXT | 1003520 to 6864895 | Linux root filesystem (PetaLinux) with the vendor test program |


The test program that appears on the DisplayPort monitor exists only in the original image. No source code was supplied. The steps below should give a Linux system without that program.

## Build an equivalent SD card

APPROXIMATE, not tested.

1. Create a PetaLinux 2023.1 project: `petalinux-create -t project -s image_19eg.bsp`. The BSP expects the AMD kernel sources in a folder of the vendor's computer. The same kernel release is in `3_source_code/Petalinux/linux-xlnx-xlnx_rebase_v6.1_LTS_2023.1.zip` of `6.RK-ZYNQ7020-F Dev Board Materials`. Set its path with `petalinux-config`, under Linux Components Selection.
2. Build the project with `petalinux-build`, then run `petalinux-package --boot --fsbl images/linux/zynqmp_fsbl.elf --pmufw images/linux/pmufw.elf --fpga images/linux/system.bit --atf images/linux/bl31.elf --u-boot images/linux/u-boot.elf --force`.
3. Create the two partitions on the card and format them. This erases the card, so check the device name first.
4. Copy `BOOT.BIN`, `image.ub` and `boot.scr` from `images/linux` to the first partition.
5. Extract `images/linux/rootfs.tar.gz` to the second partition as root, for example mounted at `/mnt/ext`: `tar --numeric-owner -xpzf rootfs.tar.gz -C /mnt/ext`
6. Run `sync` and unmount both partitions.
