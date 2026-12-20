# Hackintosh Guide — Lenovo IdeaPad Flex 5 14ITL05 / 15ITL05

**English** | [العربية](HACKINTOSH-GUIDE.ar.md) · Touch/pen/trackpad: [EN](TOUCH-PEN-TRACKPAD-GUIDE.md) · [AR](TOUCH-PEN-TRACKPAD-GUIDE.ar.md)

**Platform:** Intel Tiger Lake, Core i5-1135G7 (4C/8T), Intel Xe iGPU, 8 GB RAM
**Bootloader:** OpenCore (this EFI)
**macOS:** 26.x (Tahoe family) — tested build 26.7.4 (25G429)
**SMBIOS model used:** `MacBookPro16,2`

This guide explains how to install macOS on this laptop using the sanitized EFI in this folder, and how to generate your **own** serial numbers (this copy has none).

---

## 1. What is in this package

```
EFI/
├── BOOT/
│   └── BOOTx64.efi              # fallback boot entry
└── OC/
    ├── OpenCore.efi             # bootloader
    ├── config.plist             # main config (GPU acceleration enabled)
    ├── config-daily.plist       # variant: SIP partially enabled (csr 0x03080000)
    ├── config-fallback.plist    # variant: no GPU acceleration (-wex-noaccel)
    ├── ACPI/                    # 15 SSDTs (see table below)
    ├── Drivers/                 # apfs_aligned, HfsPlus, OpenCanopy, OpenRuntime, ResetNvramEntry
    ├── Kexts/                   # 27 kexts (see table below)
    └── Resources/               # OpenCanopy theme + fonts
```

### ACPI tables

| SSDT | Purpose |
|---|---|
| `SSDT-PLUG` | XCPM CPU power management (`plugin-type=1`) |
| `SSDT-EC` | Fake embedded controller (battery / `AppleACPIEC`) |
| `SSDT-EC-TPID` | Sets `EC0.TPID = 0x02` so `TPD0._INI` runs on Darwin |
| `SSDT-RTCAWAC` | RTC over AWAC (required on Tiger Lake) |
| `SSDT-PNLF` | Backlight control (`AppleBacklight`) |
| `SSDT-USBX` | USB power properties |
| `SSDT-USB-Reset` | USB reset on wake |
| `SSDT-MCHC` | Memory controller device |
| `SSDT-ALS0` | Fake ambient light sensor (auto-brightness) |
| `SSDT-BUS0` | I2C bus device naming |
| `SSDT-GPI0` | GPIO controller for the I2C touchpad |
| `SSDT-XOSI` | `_OSI` spoof to Windows |
| `SSDT-TPD0` | ELAN06FA touchpad `_STA`/`_CRS` override for Darwin |
| `SSDT-TPL1` | WACF2200 touchscreen `_STA`/`_CRS` override for Darwin |
| `SSDT-TPD0-GPIO`, `SSDT-TPL1-GPIO` | Alternate GPIO-pinned versions (not enabled) |

### Kexts (load order matters)

| Kext | Role |
|---|---|
| Lilu | kext patching framework (must be first) |
| AMFIAnchor, AMFIAnchorInjector | keep AMFI enabled; trust anchor for the graphics stack |
| AutoPkgInstaller | installs packages placed in `AutoPkg` folder |
| AppleALC | audio (layout-id **100** for this codec) |
| BTLEAdvFixup, BlueToolFixup | Bluetooth LE advertising / Broadcom+Intel fixes |
| BrightnessKeys | brightness keys (Fn) |
| ECEnabler | battery reading on multi-byte EC fields |
| ForbiddenItlwm | Intel Wi-Fi driver (itlwm fork — needs **HeliPort** app) |
| IntelBluetoothFirmware | Intel Bluetooth firmware |
| NVMeFix | NVMe power management / quirks |
| RestrictEvents | hides unsupported CPU/board messages, CPU name |
| VirtualSMC + SMCBatteryManager, SMCLightSensor, SMCProcessor, SMCSuperIO | SMC emulation, battery, ALS, CPU sensors, fans |
| SimpleHDA | HDMI/DP audio |
| USBToolBox + UTBMap | USB port map (this machine's ports) |
| VoodooI2C (+Services, GPIO, Input) + VoodooI2CHID | I2C touchpad + touchscreen |
| VoodooPS2Controller (+Keyboard, Mouse, Trackpad) | PS/2 keyboard/trackpad fallback |
| WhateverXe | Intel Xe iGPU support |
| XHCI-unsupported | extra XHCI controller IDs |
| YogaSMC | Lenovo-specific: battery conservation, Fn keys, thermal |

### Drivers

`OpenRuntime.efi` (required), `OpenCanopy.efi` (graphical picker), `HfsPlus.efi` (HFS+ volumes), `apfs_aligned.efi` (APFS driver with alignment fix), `ResetNvramEntry.efi` (NVRAM reset entry in picker).

---

## 2. Before you start

**You need:**
- A USB flash drive, 16 GB or larger (data will be erased)
- A working Mac (real or another Hackintosh) to build the installer — or a Linux/Windows machine plus a macOS recovery image
- Your own SMBIOS values (Section 5) — **never** reuse someone else's
- About 1–2 hours

**Back up anything important.** Installing macOS erases the target disk.

---

## 3. BIOS setup (InsydeH2O)

Enter BIOS with **F2** (or the Novo button → BIOS Setup). Some options are hidden until you set a supervisor password.

| Setting | Value |
|---|---|
| Security → Secure Boot | **Disabled** |
| Boot → Boot Mode | **UEFI** (no CSM/Legacy) |
| Boot → Fast Boot | **Disabled** |
| Boot → USB Boot | **Enabled** |
| Configuration → SATA Controller Mode | **AHCI** (if the option exists) |
| Configuration → Wireless LAN | **Enabled** |
| Configuration → DVMT Pre-Allocated | **64 MB** (if available) |
| Intel VT-d | may stay **Enabled** — config already sets `DisableIoMapper` |
| Intel SGX / TXT / PTT | optional: **Disabled** (reduces surprises) |
| CFG Lock | may stay **Locked** — config already sets `AppleXcpmCfgLock` |

Save and exit (F10).

---

## 4. Build the installer USB

### 4.1 Download macOS

On a working Mac, get the full installer from the App Store (search for the macOS version you want). Or use `macrecovery` from OpenCore's Utilities to download the recovery image.

### 4.2 Write the USB

```bash
diskutil list                       # find your USB, e.g. disk5
diskutil eraseDisk APFS USB /dev/disk5

sudo /Applications/Install\ macOS\ Tahoe.app/Contents/Resources/createinstallmedia \
     --volume /Volumes/USB
```

(Replace the app name with whatever installer you downloaded.)

### 4.3 Copy this EFI to the USB's EFI partition

```bash
diskutil list                       # USB is now "Install macOS ...", note its diskN
sudo diskutil mount diskNs1         # mounts at /Volumes/EFI

# copy the EFI folder (the one containing BOOT and OC)
cp -R /path/to/opencore-flex5/EFI /Volumes/EFI/

sudo diskutil unmount /Volumes/EFI
```

Result on the stick: `EFI/BOOT/BOOTx64.efi` and `EFI/OC/...`.

---

## 5. Generate your own SMBIOS (required)

This shared EFI contains **placeholder** values:

```
SystemSerialNumber = XXXXXXXXXXXX
MLB                = XXXXXXXXXXXXXXXXX
SystemUUID         = 00000000-0000-0000-0000-000000000000
ROM                = 00:00:00:00:00:00
```

macOS will boot with these, but iMessage, FaceTime, the App Store and iCloud will not work reliably — and you must not use anyone else's serial.

### 5.1 Get a serial

Use **GenSMBIOS** (already in `~/GenSMBIOS` on the source machine):

```bash
cd ~/GenSMBIOS
./GenSMBIOS.command
# 1 → Install/Update macserial
# 3 → Generate SMBIOS
# Model: MacBookPro16,2
# Generate 5–10 candidates and keep the output
```

### 5.2 Check the serial is unused

Open <https://checkcoverage.apple.com> and enter a serial. You want **"invalid serial"** — that means nobody owns it. If it shows a real Mac with warranty, pick another.

### 5.3 Set the ROM value

`ROM` should be the MAC address of your Ethernet/Wi-Fi adapter as 6 bytes, e.g. `A4:BB:6D:11:22:33` → `A4BB6D112233`.

Find yours (on macOS): `ifconfig en0 | grep ether`

### 5.4 Put the values into the config

Edit `EFI/OC/config.plist` with **ProperTree** or **OCAT**, section `PlatformInfo → Generic`:

| Key | Value |
|---|---|
| `SystemProductName` | `MacBookPro16,2` (keep) |
| `SystemSerialNumber` | your generated serial |
| `MLB` | your generated MLB |
| `SystemUUID` | your generated UUID |
| `ROM` | your MAC as 6 bytes (data type) |

Do this for whichever config you boot with (`config.plist`, or the daily/fallback variants).

---

## 6. Validate and boot

### 6.1 Validate the config

```bash
# ocvalidate ships with OpenCore (Utilities/ocvalidate)
./ocvalidate /Volumes/EFI/EFI/OC/config.plist
```

It must print `No issues found`. OCAT (OpenCore Auxiliary Tools) does the same with a GUI and can also check kext/driver versions.

### 6.2 Boot from USB

1. Plug the USB in, power on, press **F12** for the boot menu (or Novo button → Boot Menu).
2. Choose **EFI USB Device** / `OpenCore`.
3. Pick **Install macOS …** in the OpenCore picker.
4. Boot arguments are verbose (`-v`) on purpose — you'll see text scrolling. That's normal.

### 6.3 Install

1. In macOS Recovery, open **Disk Utility**.
2. Show all devices (⌘2), select the **internal SSD**, click **Erase**:
   - Name: `Macintosh HD`
   - Format: **APFS**
   - Scheme: **GUID Partition Map**
3. Close Disk Utility → **Install macOS** → choose the disk.
4. The machine reboots several times. Each time, boot from the USB again and pick the entry that appears:
   - `macOS Installer` (during installation)
   - `Macintosh HD` (after installation finishes)

Installation typically takes 30–60 minutes.

---

## 7. Post-install

### 7.1 Move the EFI to the internal disk

Copy the working `EFI` folder somewhere first (e.g. `~/Desktop/EFI-backup`), then:

```bash
diskutil list                       # find the internal disk's EFI, usually disk0s1
sudo diskutil mount disk0s1         # mounts at /Volumes/EFI

sudo rm -rf /Volumes/EFI/EFI                        # clear old bootloader
sudo cp -R ~/Desktop/EFI-backup/EFI /Volumes/EFI/   # copy your working EFI
sudo diskutil unmount /Volumes/EFI
```

Keep the copy in `~/Desktop/EFI-backup` — it is your recovery if the internal EFI ever breaks.

Now the laptop boots without the USB stick.

### 7.2 Optional: make OpenCore survive NVRAM resets

In `Misc → Boot`: set `LauncherOption = Full`, then boot once and run `bless` (or use the picker's "Reset NVRAM" entry once). This re-adds the boot entry if firmware clears it.

### 7.3 Enable graphics / check acceleration

The main `config.plist` boots with GPU acceleration. Verify:

```bash
system_profiler SPDisplaysDataType | head -20    # should show the iGPU with Metal support
```

If you get a black screen or a hang during boot, use `config-fallback.plist` (boots with `-wex-noaccel`), then work on the GPU settings.

### 7.4 Wi-Fi

`ForbiddenItlwm` is an **itlwm**-family driver: install the **HeliPort** app to join networks (there is no native Wi-Fi menu). Bluetooth is handled by `IntelBluetoothFirmware` + `BlueToolFixup`.

### 7.5 Sign in to Apple services

Only after Section 5 is done and the serial checks out:
1. Sign in to iCloud → check iMessage/FaceTime.
2. If activation fails, reset NVRAM once (picker → Reset NVRAM) and try again.

### 7.6 Clean up the boot experience

- Remove `-v` from `NVRAM → Add → 7C436110-… → boot-args` (and the `boot-args` entry) to hide the verbose text.
- `Misc → Debug → Target = 3` in this copy means OpenCore no longer writes `opencore-*.txt` logs to the ESP. Raise it to `67` temporarily if you need to debug.
- Keep `SecureBootModel = Disabled` unless you know you need Apple Secure Boot.

---

## 8. Config variants

| File | Use |
|---|---|
| `config.plist` | normal boot, full acceleration |
| `config-daily.plist` | SIP partially enabled (`csr-active-config 0x03080000`) |
| `config-fallback.plist` | no GPU acceleration (`-wex-noaccel`), for troubleshooting |

To switch: rename the chosen file to `config.plist` (keep a backup of the original).

---

## 9. Troubleshooting

| Symptom | Fix |
|---|---|
| Stuck at `EXITBS:START` | Check `Booter → Quirks`: `DevirtualiseMmio`, `EnableWriteUnprotector`, `SetupVirtualMap` |
| Stuck at `[EB|#LOG:EXITBS:START]` with USB errors | Different USB port (USB 2.0 port if available), re-check `UTBMap` |
| Kernel panic in WhateverXe | Boot `config-fallback.plist`; check `framebuffer-stolenmem` and DVMT setting in BIOS |
| No backlight / black screen after boot | Verify `SSDT-PNLF` is enabled and `-igfxdvmt` stays in boot-args |
| No touchpad | Ensure `SSDT-GPI0`, `SSDT-TPD0`, `SSDT-EC-TPID` are enabled; check `VoodooI2C` GPIO pinning |
| Touchscreen dead | `SSDT-TPL1` + `VoodooI2CHID`; try the `-GPIO` variants |
| No audio | `layout-id 100` in `DeviceProperties`; try other layouts with AppleALC |
| No battery percentage | `SMCBatteryManager` + `ECEnabler` + `SSDT-EC` |
| Bluetooth missing | `IntelBluetoothFirmware` + `BlueToolFixup`; needs a correct USB map |
| Sleep wakes instantly | Disable wake-on-LAN/USB in BIOS, check `SSDT-USB-Reset` |
| Apple services refuse login | Regenerate serial/MLB/UUID, make sure `ROM` = real MAC, reset NVRAM |

Keep a **working USB** until the internal EFI is proven.

---

## 10. Known limitations on this hardware

- **Intel Wi-Fi**: works through `itlwm`/HeliPort only — no AirDrop, Handoff, Continuity, or native Wi-Fi menu.
- **DRM**: Netflix/Apple TV+ in Safari may not play (hardware DRM not available).
- **Fingerprint reader**: not supported by macOS.
- **Thunderbolt/USB4**: not supported.
- **SD card reader**: may not work depending on the controller.
- **Touchscreen**: basic multi-touch via VoodooI2CHID, no Apple Pencil-style features.
- **Sleep/hibernate**: usually needs tuning; hibernate is disabled (`HibernateMode = None`).

---

## 11. Legal / sharing notes

- This package contains **no Apple software** (no macOS installer, no Apple kexts).
- It contains **no serial numbers, MLB, UUID or MAC address** — all replaced with placeholders (see `SANITIZATION-REPORT.md`).
- Do not redistribute someone else's SMBIOS values. Every user generates their own.
- Installing macOS on non-Apple hardware violates Apple's EULA in some jurisdictions; you are responsible for how you use this.

---

## 12. Verify the sanitization yourself

```bash
cd opencore-flex5
grep -ra -E "C02[A-Z0-9]{9}|[0-9A-F]{17}" EFI/OC/config*.plist   # should be empty
plutil -p EFI/OC/config.plist | grep -E "SystemSerialNumber|MLB|SystemUUID|ROM"
```

Expected output: `XXXXXXXXXXXX`, `XXXXXXXXXXXXXXXXX`, all-zero UUID, six zero bytes.
