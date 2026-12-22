# Module map

## Capabilities

| Capability | Public API | Verified target |
| --- | --- | --- |
| Parse and build vbmeta | `vbmeta_parse`, `vbmeta_pack`, `AvbVBMeta`, `AvbDescriptor`, `descriptor_pack`, `find_descriptor` | windows-x64 |
| Unsigned rebuild and flag patch | `vbmeta_build_unsigned`, `vbmeta_patch_flags`, `patch_flags`, `image_patch_flags` | windows-x64 |
| Footer | `footer_parse`, `footer_pack`, `footer_present`, `footer_vbmeta`, `image_original`, `AvbFooter` | windows-x64 |
| Verification | `vbmeta_verify_hash`, `hash_descriptor_check`, `hash_descriptor_compute`, `hash_descriptor_start`, `hash_descriptor_finish` | windows-x64 |
| SHA-256 / SHA-512 | `avb.sha`: `Hasher`, `sha256`, `sha512`, `to_hex`, `from_hex` | windows-x64 |
| Files | `avb.files`: `footer_file_parse`, `vbmeta_file_parse`, `footer_file_vbmeta`, `file_digest`, `hash_descriptor_check_file`, `file_patch_flags` | windows-x64 |

Public import: `avb`; install with `daomai install tigr_avb`.
Direct dependencies: none for `avb` and `avb.sha`; `avb.files` needs `tigr_fs` and `tigr_win32`.

## Scope

AVB 2.0 vbmeta header, authentication and auxiliary blocks, the five descriptor kinds (unknown tags are kept), the footer, header flag patching, unsigned vbmeta building, SHA-256/SHA-512 hash descriptor checks. Not done: RSA signing and signature verification, SHA-1/MD5 digests, hashtree content verification, A/B or rollback logic.

## Source ownership

Written from the format description. No upstream source is copied.

## Upstream references

- AOSP external/avb libavb headers (Apache-2.0): the format. See `LICENSE-UPSTREAM`.