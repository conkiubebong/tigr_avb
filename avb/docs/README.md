# avb

Android Verified Boot 2.0 vbmeta, footer and descriptors. Data are `list[int]` byte values; integers are big-endian on disk.

## Contents

- [Quick start](quick-start.md)
- [Format notes](format.md)

## API (`import avb`)

| Function | What it does |
| --- | --- |
| `vbmeta_parse(data, offset=0) -> AvbVBMeta` | parse; raises `ValueError` for bad magic, version, truncation, out of range blocks |
| `vbmeta_pack(vb) -> list[int]` | serialise (descriptors, key, metadata re-laid out as avbtool does; stored auth block copied) |
| `vbmeta_build_unsigned(vb, flags=-1)` | new vbmeta, algorithm NONE, no auth block / key; `flags` -1 keeps the old ones |
| `vbmeta_patch_flags(data, flags)` / `patch_flags(data, offset, flags)` | set header flags (offset 120), copy / in place |
| `vbmeta_verify_hash(vb)` | auth-block hash equals hash(header + aux)? (algorithm NONE -> True) |
| `vbmeta_total_size(header)` | size of the whole image from its first 256 bytes |
| `find_descriptor(vb, kind, name="")` | index or -1 |
| `descriptor_pack(d)` | bytes of one descriptor |
| `hash_descriptor_check(d, data)` / `hash_descriptor_compute(d, data)` | digest of salt + data[0:image_size] |
| `hash_descriptor_start(d)` / `hash_descriptor_finish(d, hasher)` | the same, fed in pieces |
| `footer_present`, `footer_parse`, `footer_pack`, `footer_vbmeta` | AVB footer at the end of a partition image |
| `image_patch_flags(data, flags)`, `image_original(data)` | flag patch through the footer; data without vbmeta and footer |
| `public_key_bits(vb)`, `public_key_sha256(vb)`, `algorithm_name(vb)` | key / algorithm info |
| `avb.sha`: `Hasher("sha256"/"sha512")`, `sha256`, `sha512`, `to_hex`, `from_hex`, `hash_size` | hashing |

Constants: `FLAG_HASHTREE_DISABLED = 1`, `FLAG_VERIFICATION_DISABLED = 2`.

`AvbDescriptor.kind` is `hash`, `hashtree`, `kernel_cmdline`, `chain_partition`, `property` or `unknown`; see the field list in `avb/__init__.tg`.

## Files (`import avb.files`, Windows, needs `tigr_fs` and `tigr_win32`)

| Function | What it does |
| --- | --- |
| `file_footer_present(path)`, `footer_file_parse(path)` | read only the last 64 bytes |
| `vbmeta_file_parse(path, offset=0)`, `footer_file_vbmeta(path)` | read only the vbmeta image |
| `file_digest(path, algo, salt, offset, length)` | digest in 1 MiB pieces |
| `hash_descriptor_check_file(d, path, offset=0)` | check a hash descriptor against a file |
| `file_patch_flags(path, flags)` | patch the 4 flag bytes in place (vbmeta image or footer image) |

## Limits

No RSA signing or verification (v0.1). After any change to header or descriptors the original hash and signature no longer match; use `vbmeta_build_unsigned` or the flag patch and a bootloader that accepts it. Hash algorithms: sha256, sha512 only.