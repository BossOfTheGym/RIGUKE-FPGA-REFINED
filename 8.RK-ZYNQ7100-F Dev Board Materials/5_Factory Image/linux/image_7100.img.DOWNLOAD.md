# Factory SD image

The full board image is omitted from this edition because of its size. The original combines a FAT16 boot partition with an ext4 root filesystem. It contains BOOT.BIN, image.ub, boot.scr and the vendor's Linux application environment.

To obtain the exact image, copy `5_Factory Image/linux/image_7100.img` from the unfiltered (PROCESSED) edition of this board's materials. The original vendor share is identified in BAIDU.txt at the repository root. Access to the share was not verified. The included Vivado design, BSP, kernel sources and device tree do not reproduce the entire original root filesystem or all application software.

- File name: `image_7100.img`
- Size: 3,904,897,024 bytes
- SHA-256: `db9b09601fee97fd2423f78828f0f12153e7a407633d777eecd96180fa88a176`

## Contents of the original image

`/opt/qt_7100/bin/qt_7100` is the supplied Qt factory-test interface. Its executable and Chinese interface are preserved. No source for this application is included.

## /opt/image/burn_qspi.sh

The ten Chinese comments describe the following operations in script order. **The script erases data on QSPI and eMMC.**

1. Write BOOT.BIN to QSPI partition 1.
2. Erase partition 2, which stores the environment.
3. Write boot.scr to QSPI partition 4.
4. Write image.ub to QSPI partition 3.
5. Unmount the eMMC partitions and delete the existing partition information.
6. Create a new eMMC partition.
7. Wait four seconds and check whether the eMMC partition has been mounted again.
8. Format the eMMC partition.
9. Check whether the SD card's ext4 partition is mounted.
10. Mount the eMMC partition.

## System packages

The image retains Microsoft YaHei fonts (`/usr/share/fonts/ttf/MSYH*.TTC`), localized file type descriptions under `/usr/share/mime`, Perl Unicode examples, font and keyboard mappings, Qt translation samples and encoding tables in system libraries. These are upstream language resources and examples. Reinstalling the matching packages restores the stock data.
