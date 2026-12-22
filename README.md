# tigr_avb

Android Verified Boot 2.0 (AVB) in pure Tigr: parse vbmeta images and AVB footers, read every descriptor kind, rebuild an unsigned vbmeta, patch the verification flags (as Magisk does) and check hash descriptors with built-in SHA-256 and SHA-512.

See [the documentation](avb/docs/README.md).

## Install

```sh
daomai install tigr_avb
daomai install tigr_fs          # only for avb.files
daomai install tigr_win32       # needed by tigr_fs on Windows
```

DaoMai 0.2.4 does not install dependencies, hence the extra lines. The in-memory API needs none of them.

## Import

```python
import avb
from avb.files import footer_file_vbmeta, hash_descriptor_check_file, file_patch_flags
```

## Quick start

```python
from avb import footer_vbmeta, vbmeta_build_unsigned, image_patch_flags
from avb import FLAG_HASHTREE_DISABLED, FLAG_VERIFICATION_DISABLED

vb = footer_vbmeta(boot_img)                 # boot_img: list[int]
print(vb.release_string, len(vb.descriptors))
patched = image_patch_flags(boot_img, FLAG_HASHTREE_DISABLED | FLAG_VERIFICATION_DISABLED)
vbmeta_img = vbmeta_build_unsigned(vb, 3)    # new vbmeta, algorithm NONE
```

## Capabilities

- Parse and rebuild vbmeta: header, authentication block, public key, metadata, hash / hashtree / kernel-cmdline / chain-partition / property descriptors (unknown tags are kept). An avbtool-made vbmeta is rebuilt byte for byte.
- AVB footer: parse, build, locate the vbmeta and the original image size.
- Flag patch in memory (`patch_flags`, `image_patch_flags`) or on a file (`avb.files.file_patch_flags`).
- `vbmeta_build_unsigned`: a new vbmeta with algorithm NONE (no auth block, no key) and the flags you choose.
- SHA-256 / SHA-512 (`Hasher`, `sha256`, `sha512`); hash descriptor check on memory or, in pieces, on a file.
- `vbmeta_verify_hash`: integrity of an authenticated vbmeta (hash only).

Limits: no RSA signing and no RSA signature verification; SHA-1/MD5 descriptors are not hashed; hashtree contents are not verified.