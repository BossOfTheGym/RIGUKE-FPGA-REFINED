# Reassemble the Linux source archive

These three files are consecutive byte ranges of one ZIP. Keep them together and run one of the following commands in this directory. Use an empty destination for the combined archive. Do not extract each part separately.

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

Verify the combined archive before extracting it. Its size must be 277,420,005 bytes and its SHA-256 must be `fdb4515c34e5c55b7c3998be025ca9dd2443631cba3482966dd38d63adfcb2b7`.

| Part | Bytes | SHA-256 |
|---|---:|---|
| `linux-xlnx-xlnx_rebase_v6.1_LTS_2023.1.zip.001` | 95000000 | `f395fdd050929bc9d58dcf5f7277e0ad5cac79d9dbbc2f298c7e9c8a651f3cf2` |
| `linux-xlnx-xlnx_rebase_v6.1_LTS_2023.1.zip.002` | 95000000 | `377cc7542986255aea8beb19364db8ef5a4a2b0f325baacbc606af10a232597b` |
| `linux-xlnx-xlnx_rebase_v6.1_LTS_2023.1.zip.003` | 87420005 | `b860c80d7be1433ab43a03b07f181215ad5b7001e1795f8007057cf816c38c71` |

The original ZIP includes Linux symbolic links. The oe-logs and oe-workdir links refer to the vendor's build machine. Use an isolated extraction directory and leave those two links unused.
