# Proprietary vendor tree for HQ Y037B (`at30ao`)

Vendor blobs for the HQ Y037B / at30ao Android 13 TV, extracted from the
stock `AML962T` firmware (Amlogic T5W, TitanOS 1, Brazil M043). The tree is
paired with the `android_device_droidlogic_at30ao` device tree and installs
to `vendor/droidlogic/at30ao`.

## Contents

| Path | Description |
| --- | --- |
| `at30ao-vendor.mk` | 748 `PRODUCT_COPY_FILES` rules and 6 prebuilt packages |
| `Android.bp` | 2 APK imports and 4 dex jar imports |
| `Android.mk` | device guard |
| `BoardConfigVendor.mk` | vendor board configuration (empty) |
| `proprietary/` | 754 stock files, 204 MB |

The tree ships 758 files in total, about 205 MB. It contains no GMS
applications: Chrome, GmsCore and Play Store remain in the local dump, not
in this repository.

## Regeneration

From a LineageOS 20 checkout with the device tree at
`device/droidlogic/at30ao`:

```sh
cd device/droidlogic/at30ao
./extract-files.sh /path/to/hq/dump
```

The dump must contain the extracted stock partitions (`system/`, `vendor/`,
`product/`, `system_ext/`, `odm/`, `vendor_dlkm/`, `odm_dlkm/`,
`system_dlkm/`). With no argument, the script pulls from a connected device
through adb. `setup-makefiles.sh` regenerates this repository from the
device tree manifest.

The stock `vendor/etc/fstab.amlogic` is deliberately not shipped here; the
device tree installs its own copy from `rootdir/etc`. The 28 stock VINTF
fragments from `vendor/etc/vintf/manifest` were merged into the device
manifest and are not duplicated here.

## License

These binaries are proprietary components of the stock firmware. No
license, express or implied, is granted for them. They are included for
interoperability and preservation only. Amlogic, DroidLogic, HQ, TopTech,
TitanOS and their respective marks belong to their owners.
