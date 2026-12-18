# Reassemble linux-main.zip

These 3 files are consecutive byte ranges of one archive. Keep them together and run one of the following commands in this directory. Do not extract each part separately.

## Linux

```sh
cat linux-main.zip.001 linux-main.zip.002 linux-main.zip.003 > linux-main.zip
sha256sum linux-main.zip
```

## Windows Command Prompt

```bat
copy /b linux-main.zip.001+linux-main.zip.002+linux-main.zip.003 linux-main.zip
certutil -hashfile linux-main.zip SHA256
```

Verify the combined archive before extracting it. Its size must be 277,369,141 bytes and its SHA-256 must be `3b4b8907638b0c9587f07dbd0449bc25549e04f5871112d47b6f2e248209030a`.

| Part | Bytes | SHA-256 |
|---|---:|---|
| `linux-main.zip.001` | 95000000 | `d6a9599369fd0ed0fe9b54d7455d321ea3278a189633d46365e131224d177e5a` |
| `linux-main.zip.002` | 95000000 | `5d7d288c93af019345a5bed982da315a421487edb31095391b1c2f1956345383` |
| `linux-main.zip.003` | 87369141 | `531179c053cd4fd48bcd641e14b5865f5616d60c493dbb4ea9c8e4e06b4cd1eb` |

The archive contains Linux symbolic links. Extract it on Linux.
