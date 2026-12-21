# Factory SD image

The full board image is omitted from this edition because of its size. It combines a FAT32 boot partition with an ext4 root filesystem.

The included Vivado design, BSP and kernel sources do not reproduce the whole root filesystem or the factory test program.

The exact file is in the unfiltered (PROCESSED) edition at `5_Factory Image/image_rk15eg.img`. The original vendor share is identified in BAIDU.txt at the repository root. Access to the share was not verified.

- File name: `image_rk15eg.img`
- Size: 3,904,897,024 bytes
- SHA-256: `9bef1153e0bf819421931c76288cbb5e83af15e38bec3dc2548176d3d0c3bc87`

## Contents of the original image

`/opt/qt_15eg/bin/qt_15eg` is the Qt factory-test program. Its interface is in Chinese. No source for it is included.

The scripts in `/home/root` and `/shells-for-testing-peripheral-devices` contain no Chinese. Other Chinese text on the image belongs to standard packages (translations, fonts, Qt examples).
