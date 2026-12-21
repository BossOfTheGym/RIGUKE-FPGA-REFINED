# Reassemble linux-adi-xilinx-2020.1.zip

These 3 files are consecutive byte ranges of one archive. Keep them together and run one of the following commands in this folder. Do not extract the parts separately.

## Linux

```sh
cat linux-adi-xilinx-2020.1.zip.001 linux-adi-xilinx-2020.1.zip.002 linux-adi-xilinx-2020.1.zip.003 > linux-adi-xilinx-2020.1.zip
sha256sum linux-adi-xilinx-2020.1.zip
```

## Windows Command Prompt

```bat
copy /b linux-adi-xilinx-2020.1.zip.001+linux-adi-xilinx-2020.1.zip.002+linux-adi-xilinx-2020.1.zip.003 linux-adi-xilinx-2020.1.zip
certutil -hashfile linux-adi-xilinx-2020.1.zip SHA256
```

Verify the combined archive before extracting it. Its size must be 217,057,208 bytes and its SHA-256 must be `b9f9ad5ce11009aa2b8ccd81fb3c7cd2ddc219948b73d1e22be065eba66b201b`.

| Part | Bytes | SHA-256 |
|---|---:|---|
| `linux-adi-xilinx-2020.1.zip.001` | 95000000 | `e1727959b3234e8b130f0693e8a4e9fee98cf703e7b1d697d6a2bb971c0e954a` |
| `linux-adi-xilinx-2020.1.zip.002` | 95000000 | `7ca92ffab3af3ff6a127a7c819a9cc39cac62625a40a4c450b0b4ca41eb11a2f` |
| `linux-adi-xilinx-2020.1.zip.003` | 27057208 | `695c7f3d22cfe45772786ca5098077963c28b4148ebb2ebf524fbe37cca9382f` |

The archive contains Linux symbolic links. Extract it on Linux.
