# DTS Sound (`com.rapli.dtssound`)

DTS Sound is an AOSP and LineageOS audio effect controller for **Infinix Hot 60 Pro+ (`X6886`)** and compatible Transsion devices using DTS Eagle V2 over the stock AIDL audio effect HAL.

## Repository Layout

```text
packages/apps/DtsSound/
  Android.bp
  AndroidManifest.xml
  config.mk
  preinstalled-packages-platform-dtssound.xml
  libs/
  res/
  src/
```

## Components

- **Privileged Jetpack Compose app (`DtsSound`):** Installs to `system_ext` with platform signature and provides output route tracking (`Phone Speaker`, `Wired Audio`, `Bluetooth Audio`, `USB Audio`), content modes (`Music`, `Movie`, `Game`), stereo widening (`Front`, `Wide`, `Natural`), enhancements (`Bass Boost`, `Treble Boost`, `Dialog Clarity`), a 5-band equalizer (`60 Hz`, `230 Hz`, `910 Hz`, `3.6 kHz`, `14 kHz`), JSON preset management, Quick Settings tile, Settings Sound entry, and boot restoration.
- **Stock AIDL backend integration:** Communicates with the device vendor `libdtsaudioaidl.so` effect (`UUID 146edfc0-7ed2-11e4-80eb-0002a5d5c51b`, `TYPE 1d4033c0-8557-11df-9f2d-0002a5d5c51b`) registered in `audio_effects_config.xml`.

This repository intentionally omits prebuilt DTS libraries and legacy HIDL wrappers because X6886 ships pure 64-bit `libdtsaudioaidl.so`, `libdts-eagle-shared.so`, and `libdtsdsec.so` in vendor.

## Device Tree Integration

1. Place this repository at `packages/apps/DtsSound`.

2. Inherit `config.mk` in `device.mk`:

```makefile
$(call inherit-product-if-exists, packages/apps/DtsSound/config.mk)
```

3. Ensure `PRODUCT_MODEL` matches an authorized entry in `/odm/etc/asset/audio/dts/dts-eagle.lic` (for `X6886`, `Infinix X6886`):

```makefile
PRODUCT_MODEL := Infinix X6886
```

4. Register `libdtsaudioaidl.so` in `configs/audio/audio_effects_config.xml`:

```xml
<library name="dtsaudio" path="libdtsaudioaidl.so"/>
<effect name="dtsaudio" library="dtsaudio" uuid="146edfc0-7ed2-11e4-80eb-0002a5d5c51b" type="1d4033c0-8557-11df-9f2d-0002a5d5c51b"/>
```

## Vendor & SELinux Requirements

- **Vendor files:** `/vendor/lib64/soundfx/libdtsaudioaidl.so`, `/vendor/lib64/libdts-eagle-shared.so`, `/vendor/lib64/libdtsdsec.so`, `/odm/etc/asset/audio/dts/*` (`dts-eagle.lic`, `customer.cfg`, `dts_audio_settings`, and tuning tables), and `/odm/etc/init/dts.rc`.
- **SELinux (`vendor`):** Label `/data/vendor/audio/dts(/.*)?` as `vendor_dts_data_file`, label `ro.vendor.dts.` and `vendor.dts.audio.` as `vendor_dts_prop`, allow `vendor_init` to set `vendor_dts_prop` and manage `vendor_dts_data_file`, and allow `hal_audio_default` to read `vendor_dts_prop` and read/write `vendor_dts_data_file`.

## Building & Verification

```bash
source build/envsetup.sh
lunch shinkai_X6886-userdebug
m DtsSound
```

Verify runtime behavior on device:

```bash
adb shell getprop ro.product.model
adb shell dumpsys media.audio_flinger | grep -A 25 "DTS Audio"
```

## License

Source code in this repository is licensed under the [Apache License, Version 2.0](LICENSE).
