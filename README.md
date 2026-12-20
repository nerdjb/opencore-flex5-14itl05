# OpenCore EFI — Lenovo IdeaPad Flex 5 14ITL05 / 15ITL05

Sanitized OpenCore EFI for a Tiger Lake IdeaPad Flex 5 (i5-1135G7, Intel Xe iGPU).
macOS 26.x (tested 26.7.4 / 25G429) · SMBIOS `MacBookPro16,2`.

**This EFI contains no serial numbers, MLB, UUID or MAC address.** All four SMBIOS
fields are placeholders — you must generate your own before using Apple services.
See `SANITIZATION-REPORT.md` for exactly what was removed.

## Contents

| File | What it is |
|---|---|
| `EFI/` | the bootloader folder — copy this to the EFI partition |
| `HACKINTOSH-GUIDE.md` | full install guide, English (BIOS → USB → install → post-install → troubleshooting) |
| `HACKINTOSH-GUIDE.ar.md` | دليل التثبيت الكامل بالعربية |
| `TOUCH-PEN-TRACKPAD-GUIDE.md` | touchscreen, pen & trackpad guide (EN) |
| `TOUCH-PEN-TRACKPAD-GUIDE.ar.md` | دليل شاشة اللمس والقلم والتاتش باد |
| `SANITIZATION-REPORT.md` | list of removed identifiers + commands to re-verify |
| `SHA256SUMS.txt` | checksums of the archive |

## Quick start

1. **BIOS**: Secure Boot off, UEFI only, Fast Boot off, DVMT 64 MB.
2. **USB**: make a macOS installer with `createinstallmedia`, then copy `EFI/` to its EFI partition.
3. **SMBIOS**: run GenSMBIOS for `MacBookPro16,2`, check the serial on checkcoverage.apple.com,
   put serial / MLB / UUID / ROM (your MAC) into `EFI/OC/config.plist → PlatformInfo → Generic`.
4. **Boot**: F12 → OpenCore → Install macOS → Disk Utility → erase APFS/GUID → install.
5. **Post-install**: copy `EFI/` to the internal disk's EFI partition, then sign in to iCloud.

Full details, kext/SSDT tables and fixes: **`HACKINTOSH-GUIDE.md`**.

## Hardware notes

Works: CPU power management, Intel Xe graphics, audio (layout 100), battery, backlight,
keyboard, I2C touchpad, touchscreen, USB, Bluetooth, NVMe.
Limited: Intel Wi-Fi via itlwm + HeliPort (no AirDrop/Handoff), no fingerprint reader,
no Thunderbolt, DRM playback limited.
