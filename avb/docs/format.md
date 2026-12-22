# Format notes

Written from the AVB specification (libavb `avb_vbmeta_image.h`, `avb_footer.h`, `avb_descriptor.h`). All values are big-endian.

## vbmeta image

`header (256) | authentication block | auxiliary block`; both blocks are padded to 64 bytes.

Header: 0 magic `AVB0`; 4/8 required libavb major/minor; 12 auth size (8); 20 aux size (8); 28 algorithm (4); 32 hash offset/size; 48 signature offset/size; 64 public key offset/size; 80 key metadata offset/size; 96 descriptors offset/size; 112 rollback index (8); 120 flags (4); 124 rollback index location (4); 128 release string (48, NUL padded); 176 reserved (80).

Offsets of hash and signature are relative to the authentication block, the others to the auxiliary block. Algorithms: 0 NONE, 1-3 SHA256_RSA2048/4096/8192, 4-6 SHA512_RSA2048/4096/8192. The authentication hash covers header + auxiliary block.

Flags: 1 HASHTREE_DISABLED, 2 VERIFICATION_DISABLED.

## Descriptors

Each descriptor: tag (8), number of bytes following (8, multiple of 8), body. Tags: 0 property, 1 hashtree, 2 hash, 3 kernel cmdline, 4 chain partition. The hash descriptor body is image_size (8), hash_algorithm (32), name/salt/digest lengths (3x4), flags (4), 60 reserved bytes, then name, salt, digest. The digest is `H(salt || image[0:image_size])`.

## Footer

The last 64 bytes of a partition image: `AVBf`, version major/minor (4+4), original image size (8), vbmeta offset (8), vbmeta size (8), 28 reserved.

## Rebuilt vbmeta

`vbmeta_pack` lays the auxiliary block out as avbtool does: descriptors, public key, key metadata. `vbmeta_build_unsigned` writes algorithm 0 with zero-sized authentication data and no key, as `avbtool make_vbmeta_image` without a key does.