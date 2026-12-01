# Proprietary vendor blobs for Xiaomi Mi A2 Lite (`daisy`)

Device-specific proprietary `/vendor` blobs (camera, ACDB audio calibration, fingerprint) for **Xiaomi Mi A2 Lite (`daisy`)** paired with [`fruzz3/proprietary_vendor_xiaomi_msm8953-common`](https://github.com/fruzz3/proprietary_vendor_xiaomi_msm8953-common) (`17-4.19`).

## Base & Branch Mapping
- **Upstream base:** [`ximi-daisy/proprietary_vendor_xiaomi_daisy`](https://github.com/ximi-daisy/proprietary_vendor_xiaomi_daisy) (`16` @ `5a4428485`)
- **Vendor branch:** `17-4.19`
- **Device tree:** [`fruzz3/android_device_xiaomi_daisy`](https://github.com/fruzz3/android_device_xiaomi_daisy) (`17-4.19`)
- **Kernel:** [`fruzz3/android_kernel_xiaomi_msm8953`](https://github.com/fruzz3/android_kernel_xiaomi_msm8953) (`daisy-4.19`)

## Notes
All `daisy`-specific camera, ACDB, and fingerprint blobs work unmodified with our Linux `4.19` kernel; all 4.19 binary adjustments live in `proprietary_vendor_xiaomi_msm8953-common`.
