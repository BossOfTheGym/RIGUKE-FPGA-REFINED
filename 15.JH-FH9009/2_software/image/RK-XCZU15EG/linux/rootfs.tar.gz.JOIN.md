# Reassemble rootfs.tar.gz

These 2 files are consecutive parts of one archive. Keep them in one folder and join them before extraction.

## Linux

```sh
cat rootfs.tar.gz.001 rootfs.tar.gz.002 > rootfs.tar.gz
sha256sum rootfs.tar.gz
```

## Windows Command Prompt

```bat
copy /b rootfs.tar.gz.001+rootfs.tar.gz.002 rootfs.tar.gz
certutil -hashfile rootfs.tar.gz SHA256
```

The result must be 174,761,468 bytes with SHA-256 `b3a2189ae58b66651bc11e2c0c939e8180dfbc6c0f6b0859157bbe5c6608baf0`. Extract it on Linux as root, so that owners and permissions are kept.

| Part | Bytes | SHA-256 |
|---|---:|---|
| `rootfs.tar.gz.001` | 95,000,000 | `89ce4e13fa15112a323046154d1414cddafef42de74c1ada2a04118f9f54b464` |
| `rootfs.tar.gz.002` | 79,761,468 | `08d4ef9a447ed602ca496922f2854701ec48a9751c232b9ff7009ec71cf49e88` |
