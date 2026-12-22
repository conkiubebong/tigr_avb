# Quick start

```python
from avb import footer_parse, footer_vbmeta, hash_descriptor_check, image_original
from avb import image_patch_flags, vbmeta_build_unsigned, FLAG_VERIFICATION_DISABLED

ft = footer_parse(boot_img)                  # boot_img: the partition image bytes
vb = footer_vbmeta(boot_img)
for d in vb.descriptors:
    if d.kind == "hash":
        print(d.partition_name, d.hash_algorithm, hash_descriptor_check(d, image_original(boot_img)))

patched = image_patch_flags(boot_img, 3)      # HASHTREE_DISABLED | VERIFICATION_DISABLED
vbmeta_img = vbmeta_build_unsigned(vb, FLAG_VERIFICATION_DISABLED)   # standalone vbmeta, no signature
```

Large images (Windows; `tigr_fs` and `tigr_win32`):

```python
from avb.files import footer_file_vbmeta, hash_descriptor_check_file, file_patch_flags

vb = footer_file_vbmeta("boot.img")           # reads only the footer and vbmeta
print(hash_descriptor_check_file(vb.descriptors[0], "boot.img"))
file_patch_flags("vbmeta.img", 3)             # 4 bytes rewritten in place
```