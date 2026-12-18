# Reassemble debian_rootfs.tar.gz

These 6 files are consecutive byte ranges of one archive. Keep them together and run one of the following commands in this directory. Do not extract each part separately.

## Linux

```sh
cat debian_rootfs.tar.gz.001 debian_rootfs.tar.gz.002 debian_rootfs.tar.gz.003 debian_rootfs.tar.gz.004 debian_rootfs.tar.gz.005 debian_rootfs.tar.gz.006 > debian_rootfs.tar.gz
sha256sum debian_rootfs.tar.gz
```

## Windows Command Prompt

```bat
copy /b debian_rootfs.tar.gz.001+debian_rootfs.tar.gz.002+debian_rootfs.tar.gz.003+debian_rootfs.tar.gz.004+debian_rootfs.tar.gz.005+debian_rootfs.tar.gz.006 debian_rootfs.tar.gz
certutil -hashfile debian_rootfs.tar.gz SHA256
```

Verify the combined archive before extracting it. Its size must be 477,366,659 bytes and its SHA-256 must be `7a59a65c9ebff0eb4fe969dced1b33b8fc6598c7bd52541ad071c7a4d3ca34b9`.

| Part | Bytes | SHA-256 |
|---|---:|---|
| `debian_rootfs.tar.gz.001` | 95000000 | `31cdd49eaeade97c73a64d5f7b12e320611fc2fb26b490976cd606c402f0ed54` |
| `debian_rootfs.tar.gz.002` | 95000000 | `ec20608f1c7b9eb334f26b956284a86f82612a9893a95ae13b62c11e34d62459` |
| `debian_rootfs.tar.gz.003` | 95000000 | `5bbc95290a1f40bd7531393bfa89e7e6c3bb3034d950cc1f8e472cd8d06024ee` |
| `debian_rootfs.tar.gz.004` | 95000000 | `7fcf63f4681eee9dffab3986339a070f436a3bcda6e7ab264671bc1078489c50` |
| `debian_rootfs.tar.gz.005` | 95000000 | `d2e2a4cd2897a72ae54a23a751ae5874578f48f8f47d76b57d3d0b4c6a71164d` |
| `debian_rootfs.tar.gz.006` | 2366659 | `2aae1d664cba550b045d14a0aff7ee944b4c7ca13be3a0225f9e729741b66737` |

Extract the root filesystem on Linux as root, so that owners and permissions are kept.
