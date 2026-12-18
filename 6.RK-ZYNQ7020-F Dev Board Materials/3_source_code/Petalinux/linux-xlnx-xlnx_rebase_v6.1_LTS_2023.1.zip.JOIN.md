# Reassemble linux-xlnx-xlnx_rebase_v6.1_LTS_2023.1.zip

These 3 files are consecutive byte ranges of one archive. Keep them together and run one of the following commands in this directory. Do not extract each part separately.

## Linux

```sh
cat linux-xlnx-xlnx_rebase_v6.1_LTS_2023.1.zip.001 linux-xlnx-xlnx_rebase_v6.1_LTS_2023.1.zip.002 linux-xlnx-xlnx_rebase_v6.1_LTS_2023.1.zip.003 > linux-xlnx-xlnx_rebase_v6.1_LTS_2023.1.zip
sha256sum linux-xlnx-xlnx_rebase_v6.1_LTS_2023.1.zip
```

## Windows Command Prompt

```bat
copy /b linux-xlnx-xlnx_rebase_v6.1_LTS_2023.1.zip.001+linux-xlnx-xlnx_rebase_v6.1_LTS_2023.1.zip.002+linux-xlnx-xlnx_rebase_v6.1_LTS_2023.1.zip.003 linux-xlnx-xlnx_rebase_v6.1_LTS_2023.1.zip
certutil -hashfile linux-xlnx-xlnx_rebase_v6.1_LTS_2023.1.zip SHA256
```

Verify the combined archive before extracting it. Its size must be 277,421,414 bytes and its SHA-256 must be `03d82de8bb928f8ee8f59bc5ddd637c020ff0cd2014b892b875dc9974f263d9e`.

| Part | Bytes | SHA-256 |
|---|---:|---|
| `linux-xlnx-xlnx_rebase_v6.1_LTS_2023.1.zip.001` | 95000000 | `58e09ba60924da5a46e7063a299c54c66f28be64c005c475bb6b405451f131e4` |
| `linux-xlnx-xlnx_rebase_v6.1_LTS_2023.1.zip.002` | 95000000 | `99383f7d968b6d4fd603d3e34274cad442768097e7dd28666c89eaa595e24055` |
| `linux-xlnx-xlnx_rebase_v6.1_LTS_2023.1.zip.003` | 87421414 | `856dfe242db6bbcbb82df23533da1a271de71bbf346228d45e2b20aec268a1c1` |

The archive contains Linux symbolic links. Extract it on Linux.
