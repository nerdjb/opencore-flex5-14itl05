# Sanitization report

Source: `/Volumes/EFI` (the live ESP of this laptop — **left untouched**)
Copy:   `./EFI`

Only this copy was scrubbed. Your real values still exist on the live partition, so you can
recover them there any time with:

```bash
sudo diskutil mount disk0s1
plutil -p /Volumes/EFI/EFI/OC/config.plist | grep -E "SystemSerialNumber|MLB|SystemUUID|ROM"
```

## Replaced with placeholders

| File | Key | Now contains |
|---|---|---|
| `config.plist` | `SystemSerialNumber` | `XXXXXXXXXXXX` |
| `config.plist` | `MLB` | `XXXXXXXXXXXXXXXXX` |
| `config.plist` | `SystemUUID` | `00000000-0000-0000-0000-000000000000` |
| `config.plist` | `ROM` | `00:00:00:00:00:00` |
| `config-daily.plist` | same four keys | same placeholders |
| `config-fallback.plist` | same four keys | same placeholders |
| all three | `Misc → Debug → Target` | `3` (console only — no `opencore-*.txt` written to the ESP; was `67`) |

The original values are **not** recorded anywhere in this package, by design.

## Excluded from the copy

- `opencore-2026-12-20-*.txt` — 9 boot logs from the ESP root (board IDs, hardware paths, boot history).
- `.Spotlight-V100/` — Spotlight index of the ESP (file names, timestamps).
- `.Trashes/`, `.fseventsd/` — filesystem metadata and change history.
- `.DS_Store` files.

## Checked and found clean

- No username or home-directory path (`/Users/<name>`), no hostname, no hardware UUID.
- No Apple ID, account name, or device-name strings.
- No Wi-Fi SSID or password. The `ssid` strings inside `ForbiddenItlwm` are generic driver
  log format strings, not stored credentials.
- Board IDs inside `OpenCore.efi` are OpenCore's stock table (73 entries), not device data.
- `revcpuname` in NVRAM is the public CPU model string, not an identifier.
- All 27 kexts and 15 SSDTs are unmodified upstream/vendor builds.

## Re-verify

```bash
cd opencore-flex5
plutil -p EFI/OC/config.plist | grep -E "SystemSerialNumber|MLB|SystemUUID|ROM"
grep -ra -E "C02[A-Z0-9]{9}|[0-9A-F]{17}" EFI/OC/config*.plist ; echo "exit=$? (1 = clean)"
```

Expected: `XXXXXXXXXXXX`, `XXXXXXXXXXXXXXXXX`, all-zero UUID, six zero bytes, and no
serial/MLB-shaped strings anywhere.
