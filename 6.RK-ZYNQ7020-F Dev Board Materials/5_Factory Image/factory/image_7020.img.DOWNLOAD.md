# Factory SD image

The full board image is omitted from this edition because of its size. The original combines a FAT32 boot partition with an ext4 root filesystem.

The included Vivado design, BSP, kernel sources and device tree do not reproduce the whole root filesystem or the factory-test program.

The exact file is in the unfiltered (PROCESSED) edition at `5_Factory Image/factory/image_7020.img`. The original vendor share is identified in BAIDU.txt at the repository root. Access to the share was not verified.

- File name: `image_7020.img`
- Size: 3,904,897,024 bytes
- SHA-256: `e34433363ebdda19db3f9aea776878aecea857f28a42294e313158d9651e77ea`

## Contents of the original image

`/opt/qt_7020/bin/qt_7020` is the Qt factory-test program. Its interface is in Chinese. No source for it is included.

## /home/root/burn_qspi.sh

The Chinese comments describe the following operations in script order. **The script erases data on QSPI and eMMC.**

1. Write BOOT.BIN to QSPI partition 1.
2. Erase partition 2, which stores the environment.
3. Write boot.scr to QSPI partition 4 (the code writes /dev/mtd2, the third partition).
4. Write image.ub to QSPI partition 3 (the code writes /dev/mtd3, the fourth partition; the preceding erase command is commented out).
5. Unmount the eMMC partitions and delete the existing partition information.
6. Create a new eMMC partition.
7. Wait four seconds and check whether the eMMC partition has been mounted again.
8. Format the eMMC partition.
9. Check whether the SD card's ext4 partition is mounted.
10. Mount the eMMC partition.
