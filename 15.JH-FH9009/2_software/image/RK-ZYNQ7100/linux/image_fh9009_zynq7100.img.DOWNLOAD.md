# image_fh9009_zynq7100.img

Ready-made SD card image for Linux. It is omitted from this edition because of its size. There is no public download for it. The vendor share is identified in BAIDU.txt at the repository root.

- File name: `image_fh9009_zynq7100.img`
- Size: 3,145,728,000 bytes
- SHA-256: `68b4ed0a28520dba74e171d614ce5053b59ea06576e3d1520460908e4fc8f26b`

The exact file is in the unfiltered (PROCESSED) edition.

## Build an equivalent SD card

APPROXIMATE, not tested. The image has two partitions. The three files of the first partition were compared with the files in this folder and are identical. For the second partition only the file counts were compared with `rootfs.tar.gz`.

| Partition | Type | Sectors | Contents |
|---|---|---|---|
| 1 | FAT16, MBR type 0c, label FAT | 2048 to 393215 | `BOOT.BIN`, `image.ub`, `boot.scr` |
| 2 | ext4, MBR type 83, label EXT | 393216 to 4300799 | contents of `rootfs.tar.gz` |

1. Create the two partitions on the card and format them. This erases the card, so check the device name first.
2. Copy `BOOT.BIN`, `image.ub` and `boot.scr` to the first partition.
3. Extract the root filesystem to the second partition as root, for example mounted at `/mnt/ext`: `tar --numeric-owner -xpzf rootfs.tar.gz -C /mnt/ext`
4. Run `sync` and unmount both partitions.
