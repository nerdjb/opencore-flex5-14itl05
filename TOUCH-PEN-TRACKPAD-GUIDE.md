# Touchscreen, Pen & Trackpad — Lenovo IdeaPad Flex 5 14ITL05 / 15ITL05

[English](TOUCH-PEN-TRACKPAD-GUIDE.md) | [العربية](TOUCH-PEN-TRACKPAD-GUIDE.ar.md)

How to get (and keep) the touchscreen, the pen/stylus and the trackpad working on this laptop with the OpenCore EFI in this repo.

---

## 1. What this machine has

| Device | ACPI node | I2C controller | HID ID | Driver in this EFI | Status |
|---|---|---|---|---|---|
| Trackpad | `TPD0` | `I2C0` (PCI 0x15.0) | `ELAN06FA` | VoodooI2C + VoodooI2CHID Precision Touchpad | ✅ working (multitouch + gestures) |
| Touchscreen | `TPL1` | `I2C1` (PCI 0x15.1) | `WACF2200` | VoodooI2C + VoodooI2CHID Touchscreen | ✅ working (10-point touch) |
| Pen / stylus | (inside `TPL1`) | same | `WACF2200` (Wacom AES digitizer) | — none — | ❌ not supported by macOS |
| Keyboard | `PS2K` | PS/2 | — | VoodooPS2Controller | ✅ working |

---

## 2. Current status of this build (verified live)

The exact registry chain on a working install looks like this:

```
TPD0 (IOName "ELAN06FA")
 └─ VoodooI2CHIDDevice
     └─ VoodooI2CPrecisionTouchpadHIDEventDriver   ← trackpad
         └─ VoodooInput (simulator device)

TPL1 (IOName "WACF2200")
 └─ VoodooI2CHIDDevice
     └─ VoodooI2CTouchscreenHIDEventDriver        ← touchscreen
         └─ VoodooInput (simulator device)
```

The WACF2200 panel also reports pen/digitizer usages (HID usage page 13), but no stylus
event driver attaches to it, so **pen input is the one thing that does not work** (see §6).

---

## 3. Check on your own install

```bash
# see the two I2C HID devices and which drivers matched
ioreg -r -l -w0 | grep -E "ELAN06FA|WACF2200|VoodooI2C.*HIDEventDriver" 

# see the VoodooInput nodes (registered = sending events)
ioreg -rc VoodooInput

# make sure the I2C controllers are up
ioreg -rc VoodooI2CController | grep -E "I2C[01]@|class"
```

GUI checks:
- **System Settings → Trackpad**: trackpad gestures, tap-to-click, natural scrolling.
- **System Settings → Displays**: touchscreen works in any app (drag windows, tap).
- **System Information (About This Mac → More Info → System Report)**: not needed for I2C devices; the registry output above is the truth.

---

## 4. What makes it work (files + settings)

These must be **enabled** in `EFI/OC/config.plist`:

**ACPI → Add**
- `SSDT-GPI0.aml` — GPIO controller used by the I2C touchpad/touchscreen.
- `SSDT-EC-TPID.aml` — sets `EC0.TPID = 0x02` so `TPD0._INI` runs on Darwin.
- `SSDT-TPD0.aml` — `_STA`/`_CRS` override so Darwin binds `ELAN06FA` (touchpad).
- `SSDT-TPL1.aml` — same override for `WACF2200` (touchscreen).
- `SSDT-BUS0.aml`, `SSDT-USBX.aml` — I2C bus naming / power (support).

**Kernel → Add (in order)**
```
VoodooI2C.kext/Contents/PlugIns/VoodooI2CServices.kext
VoodooI2C.kext/Contents/PlugIns/VoodooGPIO.kext
VoodooI2C.kext/Contents/PlugIns/VoodooInput.kext
VoodooI2C.kext
VoodooI2CHID.kext
VoodooPS2Controller.kext            (keyboard fallback + trackpad if I2C fails)
```

**NVRAM → Add → boot-args** must include:
```
-vi2c-force-polling                 # needed when the I2C controllers have no IRQ
```
(This EFI already includes it in `config.plist`.)

If you copy only `VoodooI2C.kext` but not its PlugIns, nothing will match — keep the whole bundle.

---

## 5. Tuning the trackpad

In **System Settings → Trackpad**:
- **Tap to click**: on.
- **Natural scrolling**: your preference.
- **Three-finger drag**: Accessibility → Pointer Control → Trackpad Options → Enable dragging with three fingers.
- **Two-finger scroll / swipe between pages**: works out of the box.

The I2C trackpad gives real multitouch (no "mouse with scroll" fallback), so these settings behave like a real MacBook trackpad. If the touchpad is used as a plain mouse, the Precision Touchpad driver did not attach — check §4 and reboot.

---

## 6. Pen / stylus — the honest picture

- The Flex 5's `WACF2200` panel is a **Wacom AES** digitizer; the Lenovo Digital Pen / Active Pen that works in Windows is the same hardware.
- macOS has no driver path for it here: VoodooI2CHID parses the panel but **no stylus event driver attaches** (you will not find a `VoodooI2CStylusHIDEventDriver` node in `ioreg`).
- This is a known limitation of VoodooI2CHID, not a config mistake. Changing config.plist will not fix it.
- If the pen is essential, use **Windows or Linux** for drawing/inking apps — it works there natively (Wacom AES).
- Watch for forks of VoodooI2CHID that add stylus support (search GitHub); if one appears, swap the kext and test.

---

## 7. If something is missing — troubleshooting

| Symptom | Fix |
|---|---|
| Trackpad/touchscreen not detected at all | Check the four SSDTs in §4 are enabled; run `ioreg -r -l -w0 \| grep -E "ELAN06FA\|WACF2200"`; reset NVRAM once and reboot |
| `ELAN06FA`/`WACF2200` present, but no HID event driver below it | Re-add the full `VoodooI2C.kext` bundle with all three PlugIns + `VoodooI2CHID.kext` |
| Cursor moves, gestures don't | Precision Touchpad driver didn't attach; reboot with `-vi2c-force-polling` in boot-args |
| Touchscreen inverted / rotated | Boot with rotation neutralized: `NVRAM → Add → 7C436110-… → ForceDisplayRotationInEFI = 0`. Advanced: add `DisplayOrientation` (0–3) as a `DeviceProperties` entry on `PciRoot(0x0)/Pci(0x15,0x1)` and test |
| Pen shows nothing in macOS | Expected (see §6). No config fix exists |
| Trackpad freezes after sleep | Ensure `SSDT-USB-Reset` is enabled; try disabling "Wake on LAN" in BIOS |
| Double-tap acts as right-click | Normal macOS behavior; set three-finger tap / look up as you prefer in Trackpad settings |

---

## 8. Why the `-GPIO` variants exist

`SSDT-TPD0-GPIO.aml` / `SSDT-TPL1-GPIO.aml` are alternate tables where the `_CRS` is
modified to pin the GPIO instead of using the interrupt from the DSDT. Use them only if the
standard overrides give no interrupt at all (touchpad works with polling but is slow). They are
**not enabled** in the default config.

---

## 9. Quick test after any change

```bash
ioreg -rc VoodooI2CHIDDevice | grep -c "VoodooI2C.*HIDEventDriver"   # want ≥ 2
ioreg -rc VoodooInput | grep -c "VoodooInputSimulatorDevice"          # want ≥ 2
```

Two of each = trackpad + touchscreen both live.
