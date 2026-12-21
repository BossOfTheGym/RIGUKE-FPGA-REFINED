# Reassemble linux-xlnx-xilinx-v2020.2.zip

These 3 files are consecutive byte ranges of one archive. Keep them together and run one of the following commands in this folder. Do not extract the parts separately.

## Linux

```sh
cat linux-xlnx-xilinx-v2020.2.zip.001 linux-xlnx-xilinx-v2020.2.zip.002 linux-xlnx-xilinx-v2020.2.zip.003 > linux-xlnx-xilinx-v2020.2.zip
sha256sum linux-xlnx-xilinx-v2020.2.zip
```

## Windows Command Prompt

```bat
copy /b linux-xlnx-xilinx-v2020.2.zip.001+linux-xlnx-xilinx-v2020.2.zip.002+linux-xlnx-xilinx-v2020.2.zip.003 linux-xlnx-xilinx-v2020.2.zip
certutil -hashfile linux-xlnx-xilinx-v2020.2.zip SHA256
```

Verify the combined archive before extracting it. Its size must be 214,024,095 bytes and its SHA-256 must be `611128b1bb14da18913c835456384c14a731900270b8c0374182f007fb949f26`.

| Part | Bytes | SHA-256 |
|---|---:|---|
| `linux-xlnx-xilinx-v2020.2.zip.001` | 95000000 | `7f9354d0c5d27faed891a8e183cb4007fa30dfba6a0a48b3de3adcee8131cab9` |
| `linux-xlnx-xilinx-v2020.2.zip.002` | 95000000 | `70a906336cb505c9b82092e26a2e36ce1e3fbf7c255d67ea2591106ac261c64a` |
| `linux-xlnx-xilinx-v2020.2.zip.003` | 24024095 | `dda9578757114ed5d037053a4d79873a919ddb56fd47785ff3279b1a4b5bd18f` |

The archive contains Linux symbolic links. Extract it on Linux.
